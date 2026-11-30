# Rememberme

Rememberme 是一个面向 Agent 的记忆服务，基于 Java 17、Spring Boot、MySQL 和 Redis。**短期记忆延续当前会话**，为 Agent 提供近期原始消息和按需加载的滚动摘要。**长期记忆延续跨会话经验**，将对话中的稳定偏好、事实和流程写入记忆库，并按下一次请求的内容召回。

[整体架构](#整体架构) · [短期记忆链路](#短期记忆链路) · [长期记忆链路](#长期记忆链路) · [实际 Agent 接入](#实际-agent-接入) · [快速使用](#快速使用) · [启动与部署](#启动与部署)

## 整体架构

一轮对话里，Agent **先读记忆，再推理，最后写回消息**。短期窗口和长期召回并行读取。写回完成后，同一会话的下一轮可以读取已保存的消息。后台从持久化的对话生成两种产物，会话摘要服务于原会话，长期条目服务于之后的相关请求。

```mermaid
---
config:
  htmlLabels: false
  flowchart: { htmlLabels: false, nodeSpacing: 28, rankSpacing: 24, padding: 16 }
---
flowchart TB
    accTitle: 两层记忆在一轮 Agent 调用中的位置
    A["Agent 推理前请求上下文"] --> C["Rememberme 并行读取"]
    C --> S["短期窗口<br/>本会话的原文与摘要"]
    C --> L["长期召回<br/>相关用户记忆与 Agent 记忆"]
    S --> M["Agent 组装上下文并调用模型"]
    L --> M
    M --> W["推理完成后写回消息"]
    W --> DB[("MySQL 会话原始记录")]
    DB --> D["后台更新会话摘要"]
    DB --> P["后台提取并写入长期记忆"]

    classDef short fill:#e8f2ff,stroke:#527ba9,color:#163452
    classDef long fill:#f0eaff,stroke:#8564b0,color:#372054
    classDef store fill:#e8f5ed,stroke:#487d61,color:#183d2c
    class S,D short
    class L,P long
    class DB store
```

| 数据 | 作用域 | 示例 | 返回给 Agent 的字段 |
| --- | --- | --- | --- |
| 会话消息和摘要 | `tenant / user / agent / session` | 本次评审讨论过两份方案，第二份尚未评估 | `shortTerm.messages`、`shortTerm.summary` |
| 用户长期记忆 `USER` | `tenant / user` | Alice 偏好用 Markdown 表格对比候选方案 | `longTerm.userProfile` |
| Agent 长期记忆 `AGENT` | `tenant / user / agent` | Alice 的评审 Agent 先列约束，再给推荐 | `longTerm.agentMemory` |

同一租户下，Alice 的其他 Agent 选用同一 Provider 并启用长期记忆后，可以召回她的表格偏好。评审流程只在 Alice 的评审 Agent 中召回。Agent 的长期记忆开关和 Provider 选择按 `tenant / agent` 保存，适用于该租户下使用该 Agent 的用户。 [作用域定义](src/memory/longterm/MemoryProvider.java) · [Agent 设置](src/memory/longterm/AgentMemorySettings.java)

后台维护两条独立进度。`summary_through` 表示摘要覆盖到哪条消息，`memory_through` 表示长期记忆已处理到哪条消息。同一会话的摘要可以覆盖到 #58，同时长期记忆已处理到 #64。前台并行读上下文使用读取线程池，摘要和长期写入由后台写入线程池执行。 [任务进度字段](resources/db/migration/V3__conversation_maintenance.sql) · [线程池](src/memory/conversation/MemoryExecutors.java)

## 短期记忆链路

### 1. 写入消息并维护 Redis 窗口

```mermaid
---
config:
  sequence: { actorMargin: 28, width: 120, messageMargin: 28, mirrorActors: false }
---
sequenceDiagram
    accTitle: 先持久化，再维护 Redis 消息窗口
    participant A as Agent
    participant S as ShortMemory
    participant M as MySQL
    participant R as Redis

    A->>S: /messages 写入有序消息
    S->>M: 锁定会话，分配递增序号
    S->>M: 写入原文，更新会话进度
    M-->>S: 提交事务
    S->>R: Lua 校验修订号，追加近期消息
    alt 序号可连续追加
        R-->>S: 保留最近 200 条，续期 7 天
    else 缓存存在缺口
        R-->>S: 清除旧列表，等待读取时回源
    else 更新已过时
        R-->>S: 跳过写入，保留较新的修订
    else 缓存更新异常
        S->>R: 尝试删除列表
    end
    S-->>A: 返回已持久化消息及序号
```

MySQL 用 `(session_key, sequence_no)` 保存带角色、文本和工具字段的原始消息。写入时锁定会话记录，在同一事务内分配序号、追加消息并更新 `last_sequence`、轮数和最后写入时间。用户消息开启一轮，随后一条无工具调用的助手消息完成该轮。这样后台可以按完整轮次触发长期记忆处理。

Redis 维护最近最多 **200 条原文**，同会话相邻的更新才能直接追加。Lua 脚本比较缓存头部序号和已知修订号，保护更新后的缓存免受较慢的旧请求覆盖。例如缓存停在 #40，却先收到以 #42 为前序的更新，则删除不连续的列表，让下一次读取从 MySQL 重建。缓存维护异常时，已提交的原始消息仍在 MySQL。 [消息事务](src/memory/conversation/ConversationStore.java) · [Redis 更新脚本](src/memory/conversation/ShortMemory.java)

### 2. 读取窗口并按 token 预算裁剪

```mermaid
---
config:
  htmlLabels: false
  flowchart: { htmlLabels: false, nodeSpacing: 28, rankSpacing: 24, padding: 16 }
---
flowchart TB
    accTitle: 短期窗口读取、回源与 token 裁剪
    A["按会话读取 Redis"] --> B{"缓存有效？"}
    B -->|是| E["按序号排列消息<br/>校验工具配对<br/>估算 token 数"]
    B -->|缺失或异常| D["从 MySQL 读最近 200 条<br/>尝试回填 Redis"]
    D --> E
    E --> F{"超过历史预算？"}
    F -->|否| G["返回可用消息<br/>summary 为空"]
    F -->|是| H["给摘要预留 2,000 tokens<br/>从最新向前选连续消息"]
    H --> I["再次校验工具配对<br/>从 Redis 或 MySQL 读摘要"]
    I --> J["返回近期原文与可用摘要"]

    classDef output fill:#e8f2ff,stroke:#527ba9,color:#163452
    classDef store fill:#e8f5ed,stroke:#487d61,color:#183d2c
    class G,J output
    class D store
```

| 窗口规则 | 对 Agent 的影响 |
| --- | --- |
| 缓存失效 | Redis 读取失败、列表解码失败、序号不连续或条数与预期不符，都会回源同一会话的 MySQL 记录。空会话返回空消息数组。 |
| 工具调用和结果通过 ID 配对 | 例如助手调用 `fetch-bid`，结果消息携带同一 `toolCallId`。缺失结果的调用组会被裁掉，助手消息可用的普通文本仍可保留。预算裁剪后再检查一次配对。 |
| 默认 64,000 tokens 是历史窗口预算 | 估算历史文本和工具字段的开销。超预算后，默认最多 62,000 tokens 给近期原文，最多 2,000 给摘要。当前用户输入和长期召回在模型组装阶段另外加入。 |
| 摘要缺失或模型尚未配置 | 超预算时仍可返回裁剪后的近期消息，摘要为空。 |

窗口裁剪以消息条数和 token 预算为依据。设置 API 中的 `contextRounds` 当前保留用于读写设置。 [窗口裁剪与工具配对](src/memory/conversation/ShortMemory.java) · [token 计算](src/memory/llm/TextTokens.java)

### 3. 后台滚动生成同会话摘要

```mermaid
---
config:
  htmlLabels: false
  flowchart: { htmlLabels: false, nodeSpacing: 28, rankSpacing: 24, padding: 16 }
---
flowchart TB
    accTitle: 同会话摘要的后台滚动更新
    Q["已配置模型<br/>未覆盖消息达 20 条"] --> S["领取摘要任务<br/>记录消息序号上界"]
    S --> M["读取上一版摘要<br/>读取上次覆盖后的消息"]
    M --> L["输入最多 12,000 tokens<br/>输出最多 2,000 tokens"]
    L --> DB[("MySQL 条件更新<br/>保存摘要与实际覆盖序号")]
    DB --> R[("Redis 缓存摘要 1 小时")]

    classDef store fill:#e8f5ed,stroke:#487d61,color:#183d2c
    class DB,R store
```

例如 `summary_through = 40`、`last_sequence = 64`。后台以 #64 为上界，用上一版摘要加上 #41 开始的消息，让模型提炼事实、决定、待办和必要引用。如果输入预算只容纳到 #58，新摘要就记录覆盖到 #58。更新时比对旧的覆盖序号，避免较慢任务覆盖已经推进的摘要。模型调用失败时，已保存的摘要和覆盖进度可以继续用于读取，任务稍后重试。

摘要和原始消息分别保存。前台窗口超预算时才查摘要，因此触发摘要生成的 **20 条新增消息阈值**和前台使用摘要的 **64,000 tokens 阈值**各自独立。读出的摘要和近期原文可能覆盖部分相同的对话。 [摘要生成](src/memory/conversation/ConversationSummarizer.java) · [任务调度](src/memory/conversation/SessionEndMemory.java)

## 长期记忆链路

### 1. 触发增量处理并提取候选

```mermaid
---
config:
  htmlLabels: false
  flowchart: { htmlLabels: false, nodeSpacing: 28, rankSpacing: 24, padding: 16 }
---
flowchart TB
    accTitle: 长期记忆从触发、提取到提交进度
    E["显式调用 /end"] --> Q["登记或发现后台任务"]
    B["累计 10 个新完成轮次"] --> Q
    I["空闲 10 分钟<br/>且无活跃的 /turn"] --> Q
    Q --> C["已启用且有增量<br/>从 MySQL 领取会话任务"]
    C -->|无写入计划| S["读取会话快照<br/>确定本次增量"]
    C -->|恢复 MemOS 计划| P
    S --> J["模型或规则提取长期信息"]
    J --> F["检查候选文本<br/>按 USER 或 AGENT 分组"]
    F --> P["Provider 写入或处理纠正"]
    P --> K{"本批处理有失败？"}
    K -->|无失败| A["推进会话已处理序号和轮数"]
    K -->|有失败| R["保留原进度<br/>延迟后重新领取"]

    classDef long fill:#f0eaff,stroke:#8564b0,color:#372054
    classDef retry fill:#fff0d9,stroke:#a47429,color:#55370e
    class P,A long
    class R retry
```

| 触发方式 | 如何确定可以开始 |
| --- | --- |
| `POST /end` | 读取会话最新序号，登记 `memory_requested_through`，返回 `202 Accepted` 和 `throughSequence`。后台实际领取时可以看到更新的消息。 |
| 达到批处理轮数 | 当前已完成轮数减去上次处理时的轮数，默认至少 **10 轮**。 |
| 会话空闲 | 距离最近一次消息写入默认至少 **10 分钟**。内置 `/turn` 的有效运行记录会挡住空闲触发。 |
| 未完成的 MemOS 写入计划 | 重新领取后恢复已保存的任务快照和写入步骤。 |

领取任务时通过 MySQL 的认领字段和到期时间协调后台 worker。假设 `memory_through = 40`，本批快照上界是 #64，服务从会话前缀中读取原文作为上下文，将 #41–#64 作为本次候选来源。Redis 可以辅助跳过已经见过的相同角色与文本，缓存读取失败时仍能依靠 MySQL 的序号处理增量。任务如果无候选或无失败地处理完，会更新持久化进度。 [任务领取](src/memory/conversation/ConversationJobs.java) · [增量处理](src/memory/conversation/SessionEndMemory.java)

`MemoryJudge` 要求模型从新增对话提取稳定事实、偏好、纠正、任务和工作流程，旧消息可用于消解指代。候选带有 `scope`、`category`、`importance` 和 `sourceSequence`，敏感模式匹配到的候选文本会被过滤。模型未配置或提取失败时，规则可以识别部分明确表述，例如「我偏好……」「这个助手……」「从现在起改用……」。 [候选提取与规则降级](src/memory/longterm/MemoryJudge.java)

### 2. 去重、替换和失败重试

```mermaid
---
config:
  htmlLabels: false
  flowchart: { htmlLabels: false, nodeSpacing: 28, rankSpacing: 24, padding: 16 }
---
flowchart TB
    accTitle: Provider 的去重、替换和确认策略
    A["按作用域归组的候选"] --> B{"当前 Provider"}
    B -->|MYSQL 或 MEM0| C["批内去重<br/>检索同作用域已有记忆"]
    C --> D{"与现有内容的关系"}
    D -->|相同或判定跳过| E["跳过候选"]
    D -->|新增或替换| F["先新增并确认"]
    F --> G["替换时再删除旧条目"]
    B -->|MEMOS| H["生成并持久化写入计划"]
    H --> I["按 Cube 分批新增<br/>显式纠正走 feedback"]
    I --> J["收到确认，标记步骤完成"]
    J --> K["重试时恢复同一计划<br/>跳过已确认步骤"]

    classDef long fill:#f0eaff,stroke:#8564b0,color:#372054
    classDef store fill:#e8f5ed,stroke:#487d61,color:#183d2c
    class C,I long
    class H,J store
```

- **MySQL / Mem0。** 同作用域的相似候选先做批内去重，再检索已有记忆。文本归一后完全相同就跳过。有可用模型时，还可判断语义等价或明确替换。比如从「以后用 Markdown 表格」改成「以后改用项目符号」时，判定替换只会引用同作用域检索出的已知条目 ID，新条目成功后才尝试删除旧条目。
- **MemOS。** 普通候选按 Cube 分批写入，显式纠正单独调用 feedback。写入计划记录会话上界、轮数和每个步骤。例如用户偏好的写入已确认，但当前 Agent 的流程纠正失败，后续会从原计划重试未确认的步骤，已确认的偏好批次会被跳过。同一作用域内的后续步骤会等待失败步骤重试，其他作用域仍可以处理。
- **进度。** 发生 Provider 写入或清理失败时，`memory_through` 不推进，任务按默认 30 秒的延迟等待重试。MemOS 的确认记录以本地计划中成功落下的标记为准，响应丢失等未确认步骤可能再次发送。 [Provider 编排](src/memory/longterm/LongMemory.java) · [MemOS 写入计划迁移](resources/db/migration/V4__memos_write_plan.sql)

| Provider | 作用域如何映射 | 如何检索 |
| --- | --- | --- |
| `MYSQL` | `owner_id` 对应租户和用户，`scope_key` 区分用户画像和 Agent | 在各作用域最近的候选记录中计算文本相关度 |
| `MEMOS` | 用户画像和每个 Agent 使用独立 Cube | 调用 MemOS 检索接口，按返回 Cube 识别作用域 |
| `MEM0` | 将租户、用户和记忆作用域编码为传给 Mem0 的用户标识 | 分别带对应用户标识过滤条件查询两个作用域 |

Provider 适配器位于 [longterm/](src/memory/longterm/)。

### 3. 推理前按问题召回

```mermaid
---
config:
  htmlLabels: false
  flowchart: { htmlLabels: false, nodeSpacing: 28, rankSpacing: 24, padding: 16 }
---
flowchart TB
    accTitle: 长期记忆的双作用域召回与预算分配
    A["当前输入与租户、用户、Agent"] --> B{"启用且有查询？"}
    B -->|否| X["返回空的长期记忆"]
    B -->|是| P["选择 Agent 配置的 Provider<br/>检索 USER 和 AGENT"]
    P -->|检索异常| X
    P -->|召回成功| F["过滤空文本和低分结果<br/>按设置过滤敏感文本<br/>按相关度排序"]
    F --> U["先组装 userProfile<br/>最多 2,400 tokens"]
    U --> V["组装 agentMemory<br/>使用总预算剩余空间"]
    V --> R["返回两个独立字段<br/>合计最多 4,000 tokens"]

    classDef long fill:#f0eaff,stroke:#8564b0,color:#372054
    classDef retry fill:#fff0d9,stroke:#a47429,color:#55370e
    class U,V,R long
    class X retry
```

服务排除有评分且低于 **0.3** 的结果，未带评分的条目排在有评分条目之后。每个作用域最多考察前 **20** 条，每条文本最多保留 **1,000** 个字符。用户画像先用预算，若它实际占用 1,800 tokens，Agent 记忆可用空间为 2,200 tokens。长期召回异常时返回空字段，短期窗口仍可用于本次推理。 [召回过滤与预算](src/memory/longterm/LongMemory.java)

## 实际 Agent 接入

Alice 给方案评审 Agent 启用了长期记忆。她在 `review-1` 讨论方案 A 和 B，补充「我偏好用 Markdown 表格对比候选方案」，并约定「这个助手对比候选方案时先列约束，再给推荐」。之后她说「第二份也按刚才的标准评估」，Agent 需要从同一会话找到方案 B 和先前的标准。后台完成写入后，Alice 在 `review-2` 提交两份新的候选方案，Agent 可以延续她的输出偏好和评审约定。

```mermaid
---
config:
  sequence: { actorMargin: 28, width: 120, messageMargin: 28, mirrorActors: false }
---
sequenceDiagram
    accTitle: 评审 Agent 的同会话延续与跨会话召回
    participant U as Alice
    participant A as 评审 Agent
    participant R as Rememberme
    participant M as 模型与工具

    Note over U,R: review-1 延续同一会话
    U->>A: 第二份也按刚才的标准评估
    A->>R: /context，携带当前问题
    R-->>A: 近期消息含方案 B 和评审标准
    A->>M: 传入上下文，调用模型与工具
    M-->>A: 工具结果与最终回复
    A->>R: /messages，按执行顺序回写
    A-->>U: 给出方案 B 的评审
    A->>R: /end，登记后台整理
    R-->>A: 202 Accepted
    Note over A,R: 后台提炼表格偏好和评审约定

    Note over U,R: review-2 开启新会话
    U->>A: 对比这两份候选方案
    A->>R: /context，使用新 session
    R-->>A: 空的短期窗口，召回相关长期记忆
    A->>M: 使用当前输入、偏好和评审约定
    M-->>A: 约束、对比表格与推荐
    A->>R: /messages，写入新会话
    A-->>U: 返回评审结果
```

| 接入节点 | Agent 传入 | Agent 如何使用结果 |
| --- | --- | --- |
| 推理前 `POST /context` | 当前问题 `message` 和路径里的会话标识 | 把摘要、用户画像和 Agent 记忆当作背景资料，保留系统指令和本轮请求的优先级。将 `shortTerm.messages` 中的 `message` 按序加入对话，最后附上本轮用户输入。 |
| 本轮完成后 `POST /messages` | 用户输入、助手工具调用、工具结果和最终回复，按实际顺序发送 | 同一会话继续沿用同一标识；下一轮可以取到这些消息。 |
| 会话收尾 `POST /end` | 路径里的当前会话标识 | 请求尽快整理长期记忆，后续请求在后台写入完成后才可能召回新条目。 |

工具场景的消息顺序示例。助手调用和工具结果通过同一个 ID 关联，最终回复放在这组消息之后。

```json
{
  "messages": [
    {"role": "user", "content": "第二份也按刚才的标准评估"},
    {"role": "assistant", "content": "", "toolCalls": [
      {"id": "call_bid_b", "name": "fetch_bid", "arguments": "{\"id\":\"B\"}"}
    ]},
    {"role": "tool", "toolCallId": "call_bid_b", "content": "方案 B：预算 80 万，工期 6 个月"},
    {"role": "assistant", "content": "方案 B 满足工期约束，预算需要进一步核对。"}
  ]
}
```

如果使用内置 `POST /turn`，服务负责并行取上下文、按「系统指令 → 摘要 → 用户长期记忆 → Agent 长期记忆 → 近期原文 → 当前问题」组织提示词、调用配置的模型、写回用户与助手消息，再返回 `answer` 和 `sequence`。需要模型工具循环的业务 Agent 可以用上面的 `/context` 和 `/messages` 接入自己的执行流程。 [内置单轮实现](src/memory/conversation/AgentExecutor.java) · [HTTP 接口](src/memory/api/MemoryController.java)

## 快速使用

启动服务后，可用下面的命令验证一次写入和跨会话召回。示例使用 MySQL 长期记忆和规则提取，不需要配置模型。路径中的标识支持 1 至 64 个 ASCII 字母、数字、下划线或连字符。

```sh
api=http://127.0.0.1:8080/api/v1/tenants/demo/users/alice/agents/reviewer

curl -fsS -X PUT "$api/settings" -H 'Content-Type: application/json' \
  -d '{"enabled":true,"provider":"MYSQL","contextRounds":20,"filterSensitive":true}'

curl -fsS -X POST "$api/sessions/review-1/messages" -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{
  "messages": [
    {"role": "user", "content": "我偏好用 Markdown 表格对比候选方案。"},
    {"role": "assistant", "content": "好的，后续我会用表格呈现方案对比。"}
  ]
}
JSON

curl -fsS -X POST "$api/sessions/review-1/context" -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{"message": "刚才约定用什么格式？"}
JSON

curl -fsS -X POST "$api/sessions/review-1/end"

curl -fsS -X POST "$api/sessions/review-2/context" -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{"message": "对比候选方案"}
JSON
```

| 查询 | 预期结果 |
| --- | --- |
| `review-1/context` | `shortTerm.messages` 中包含刚刚写入的两条原始消息。 |
| `review-2/context` | 新会话的 `shortTerm.messages` 为空。后台写入完成后，`longTerm.userProfile` 会包含表格偏好。若首次查询较早，稍后重试这一条请求即可。 |

以下路径均以 `/api/v1/tenants/{tenant}/users/{user}/agents/{agent}` 为前缀。

| 方法和相对路径 | 用途 |
| --- | --- |
| `GET /settings`、`PUT /settings` | 读取或更新租户内该 Agent 的设置。 |
| `POST /sessions/{session}/context` | 用 `{"message":"当前问题"}` 加载短期和长期上下文。 |
| `POST /sessions/{session}/messages` | 用 `{"messages":[...]}` 追加消息。 |
| `POST /sessions/{session}/turn` | 用与 `/context` 相同的请求体完成内置单轮生成和写回，需要配置模型。 |
| `POST /sessions/{session}/end` | 登记后台处理，返回当前的 `throughSequence`。 |

## 启动与部署

用 Compose 启动应用、MySQL 和 Redis。

```sh
docker compose --profile app up -d --build --wait
```

也可以在安装 JDK 17 和 Maven 后，只用 Compose 启动依赖，再在本机运行应用。

```sh
docker compose up -d --wait mysql redis
mvn spring-boot:run
```

应用默认监听 `127.0.0.1:8080`。本机应用默认连接 MySQL 的 `13306` 端口和 Redis 的 `16379` 端口。Flyway 在应用启动时执行[数据库迁移](resources/db/migration/)。

| 配置用途 | 环境变量 |
| --- | --- |
| 模型 | `MEMORY_LLM_MODEL`、`MEMORY_LLM_BASE_URL`、`MEMORY_LLM_API_KEY`，使用兼容 OpenAI Chat Completions 的接口。配置模型后可使用 `/turn`、会话摘要和模型提取。 |
| 长期记忆 | `MEMORY_LONG_ENABLED` 默认关闭，`MEMORY_LONG_PROVIDER` 默认 `MEMOS`，也可通过 `PUT /settings` 为指定 Agent 启用并选择 Provider。后台阈值用 `MEMORY_LONG_BATCH_TURNS` 和 `MEMORY_LONG_IDLE_TIME` 调整。 |
| MemOS | `MEMORY_MEMOS_BASE_URL`、`MEMORY_MEMOS_OWNER_ID`、`MEMORY_MEMOS_AUTHORIZATION`。提供已注册的 owner ID 及服务要求的完整授权头值。 |
| Mem0 | `MEMORY_MEM0_API_KEY`。 |
| HTTP 鉴权 | 设置 `MEMORY_API_TOKEN` 后，`/api/v1/` 请求需带 `Authorization: Bearer <token>`。 |

Docker Compose 从终端环境变量和仓库根目录的 `.env` 读取配置，端口可通过 `APP_HOST_PORT` 调整。直接运行 Maven 时在启动终端设置变量。可在本机使用 `mvn clean verify` 运行测试。更多参数见 [compose.yml](compose.yml) 和 [application.yml](resources/application.yml)。
