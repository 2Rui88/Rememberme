<h1 align="center">Rememberme</h1>

<p align="center">
  <a href="README.en.md"><img src="docs/badges/readme-en.svg" alt="English"></a>
  <a href="README.md"><img src="docs/badges/readme-zh-cn.svg" alt="简体中文（当前语言）"></a>
</p>

Rememberme 为 Agent 提供两层记忆。短期记忆保留当前会话的对话进度，长期记忆让用户偏好、事实和工作流程在后续会话中继续发挥作用。

[短期记忆](#短期记忆) · [长期记忆](#长期记忆) · [整体链路与 Agent 接入](#整体链路与-agent-接入) · [快速开始](#快速开始)

## 短期记忆

**目标是接着当前对话做事。** 当用户说「第二份也按刚才的标准评估」，Agent 需要知道「第二份」指哪份方案、先前定了哪些标准。Rememberme 用 `tenant / user / agent / session` 隔离会话，返回 `shortTerm.messages` 和 `shortTerm.summary`。

```mermaid
---
config:
  htmlLabels: false
  flowchart: { htmlLabels: false, nodeSpacing: 24, rankSpacing: 26, padding: 14, wrappingWidth: 176 }
---
flowchart TB
    accTitle: 短期记忆的写入、读取与滚动摘要
    Write["本轮对话消息"] --> Records[("MySQL 原文与序号")]
    Records -->|提交后更新| Cache[("Redis 近期窗口<br/>最多 200 条")]
    Records -. 达到摘要条件 .-> Summary["后台滚动摘要<br/>保存摘要和覆盖序号"]
    Read["下轮读取同一会话"] --> Recent["获取近期原文<br/>Redis 优先，MySQL 回源"]
    Cache --> Recent
    Recent --> Window["对齐工具消息<br/>按 token 预算选取原文"]
    Window --> Context["shortTerm<br/>近期原文与可用摘要"]
    Summary -->|超预算时加入| Context

    classDef data fill:#e7f4ed,stroke:#52816b,color:#193b2c
    classDef short fill:#e8f1ff,stroke:#537aaa,color:#193959
    class Records,Cache data
    class Summary,Window,Context short
```

### 原文怎么保存

写入时，Rememberme 在一个 MySQL 事务中锁定会话、为新消息分配递增的 `sequence`，并保存消息的角色、文本、工具调用和工具结果。事务同时更新会话最新序号、最后写入时间和已完成轮数。用户消息开启一轮，随后一条不带工具调用的助手消息结束该轮。

事务提交后，服务才更新 Redis 的近期消息列表。列表最多保留 **200 条**，有效期 **7 天**。更新会比较消息序号和缓存修订号，避免迟到的更新覆盖较新的内容。若缓存停在 #40，却收到从 #43 开始的更新，服务会清除有缺口的缓存。读取发现缓存缺失、异常或不连续时，从 MySQL 读取近期消息并尝试重建缓存。 [消息事务](src/memory/conversation/ConversationStore.java) · [缓存更新与回源](src/memory/conversation/ShortMemory.java)

### 哪些内容进入模型上下文

1. **先整理近期原文。** 消息按序号从旧到新排列。助手消息的 `toolCalls[].id` 与结果消息的 `toolCallId` 配对。调用或结果不完整时，窗口丢弃失去配对的工具消息，助手文本仍可保留。
2. **再应用 token 预算。** 默认历史预算为 **64,000 tokens**，估算范围包含消息文本和工具字段。近期原文在预算内时，直接返回该窗口，`summary` 为空。超出预算时，为摘要预留 **2,000 tokens**，用剩余空间从最新消息向前选取连续原文，并重新检查工具配对。
3. **需要时带上已有摘要。** 超预算时从 Redis 或 MySQL 读取摘要。如果摘要尚未生成，本轮仍可使用裁剪后的原文。当前问题与长期召回结果在组装提示词时另外加入。 [窗口选择与 token 预算](src/memory/conversation/ShortMemory.java)

### 摘要如何滚动更新

配置模型后，会话有 **20 条**新增消息尚未被摘要覆盖时，后台可以领取摘要任务。任务读取上一版摘要和之后的原文，按 **12,000 tokens** 的输入预算组装材料，提炼事实、决定、待办和必要引用，摘要输出最多 **2,000 tokens**。

例如，上次摘要覆盖到 #40，本次任务领取时消息已到 #64。如果输入预算只容纳到 #58，后台保存新摘要时就将 `summary_through` 更新为 58，下次再从 #59 继续。MySQL 通过比对旧的覆盖序号防止较旧任务覆盖新摘要，更新后会在 Redis 缓存摘要 **1 小时**。原始消息继续保存在 MySQL。摘要的生成由新增消息条数触发，前台是否使用摘要则由历史窗口的 token 预算决定。 [滚动摘要](src/memory/conversation/ConversationSummarizer.java)

## 长期记忆

**目标是让值得复用的信息进入下一次相关对话。** 后台从会话原文提取单独的记忆条目，并随当前问题按相关度召回。每条候选都归入一个作用域。

```mermaid
---
config:
  htmlLabels: false
  flowchart: { htmlLabels: false, nodeSpacing: 24, rankSpacing: 26, padding: 14, wrappingWidth: 176 }
---
flowchart TB
    accTitle: 长期记忆的异步提取、持久化与推理前召回
    Trigger["后台触发<br/>会话结束、轮数或空闲"] --> Delta["读取待处理的会话消息"]
    Delta --> Extract["模型或规则提取候选<br/>按作用域去重与纠正"]
    Extract --> Store[("长期记忆 Provider<br/>USER 和 AGENT")]
    Store -->|批次成功| Progress["推进处理进度<br/>memory_through"]
    Query["推理前传入当前问题"] --> Search["按两个作用域检索"]
    Store --> Search
    Search --> Limit["筛选并按相关度排序<br/>分配 4,000 tokens"]
    Limit --> Context["longTerm<br/>userProfile<br/>agentMemory"]

    classDef data fill:#e7f4ed,stroke:#52816b,color:#193b2c
    classDef long fill:#f1eaff,stroke:#8463aa,color:#402658
    class Store data
    class Extract,Limit,Context long
```

| 作用域 | 共享范围 | 记忆示例 |
| --- | --- | --- |
| `USER` | 同一租户和用户，可以跨会话、跨 Agent 召回 | 「我偏好用 Markdown 表格对比候选方案」 |
| `AGENT` | 同一租户、用户和 Agent，可以跨会话召回 | 「这个助手评审时先列约束，再给推荐」 |

长期记忆开关和 Provider 按 `tenant / agent` 配置。不同 Agent 共享用户记忆时，各自需要启用长期记忆并使用同一 Provider。 [作用域](src/memory/longterm/MemoryProvider.java) · [设置](src/memory/longterm/AgentMemorySettings.java)

### 何时提取，提取什么

长期记忆启用且会话有待处理消息时，后台可由三种情况触发。调用 `POST /end` 会登记当前消息序号并返回 `202 Accepted`，随后异步处理。系统也会在自上次处理后累计 **10 个完整轮次**，或会话空闲 **10 分钟**且没有活跃的内置 `/turn` 时自动处理。

后台领取任务时确定本批处理的消息上界，并以 `memory_through` 作为上次处理进度。例如上次处理到 #40、本批上界是 #64，服务会从 #41–#64 提取候选，较早的原文用于理解上下文。Redis 可辅助识别重复的角色和文本，处理进度由 MySQL 保存。摘要和长期提取各自维护进度，所以两者可以推进到不同的消息序号。 [后台触发](src/memory/conversation/ConversationJobs.java) · [增量处理](src/memory/conversation/SessionEndMemory.java)

提取器关注可复用的**事实、偏好、纠正、任务和工作流程**。候选记录包含作用域、类别、重要性与来源消息序号，匹配敏感模式的候选文本会被过滤。没有配置模型或提取失败时，规则可以识别「我偏好……」「这个助手……」等明确表述。一次处理如果没有产生候选，也可以推进进度。 [候选提取](src/memory/longterm/MemoryJudge.java)

### 记忆怎么写入、纠正和重试

- **MySQL 和 Mem0。** 先对同作用域的相似候选做批内去重，再检索对应作用域已有的记忆。归一后文本相同就跳过。有可用模型时，还会判断语义等价或明确替换。比如用户把「用表格」纠正为「改用项目符号」，系统先保存新记忆，再尝试删除本次判定要替换的旧条目。MySQL 使用租户、用户和作用域存储并做文本检索，Mem0 使用带作用域的用户标识。
- **MemOS。** 用户记忆和 Agent 记忆对应独立的 Cube。普通候选分批新增，显式纠正走 feedback。服务在 MySQL 保存写入计划，记录本次会话上界和各步骤的确认状态。若用户偏好已经写入、Agent 流程纠正失败，下次可以恢复同一计划并跳过已确认的用户偏好批次。
- **失败时保留处理进度。** 批次成功后才推进 `memory_through` 和已处理轮数。写入或清理失败时默认延迟 **30 秒**再由后台重新领取。MemOS 以本地确认记录为准，未确认的步骤可能再次发送。 [Provider 写入与纠正](src/memory/longterm/LongMemory.java) · [MemOS 写入计划](resources/db/migration/V4__memos_write_plan.sql)

### 下一轮怎么召回

推理前，Rememberme 用**当前用户问题**查询该 Agent 配置的 Provider，从 `USER` 和 `AGENT` 两个作用域获取结果。服务去掉空文本和低于 **0.3** 的有评分结果，按设置过滤敏感文本，并按相关度优先组装。每个作用域最多考察前 **20 条**，单条最多保留 **1,000 个字符**。

两类结果合计最多 **4,000 tokens**。用户记忆先组装为 `longTerm.userProfile`，上限 **2,400 tokens**，Agent 记忆 `longTerm.agentMemory` 使用剩余空间。例如用户记忆占 1,800 tokens，Agent 记忆可用 2,200。长期记忆关闭或 Provider 查询异常时，长期字段为空，本轮仍可使用短期窗口。 [召回与预算](src/memory/longterm/LongMemory.java)

## 整体链路与 Agent 接入

已有模型和工具链的 Agent，可以在推理前读取上下文，在推理后按顺序写回消息。读取侧并行获取短期和长期记忆，再由 Agent 把它们作为背景资料放进提示词，保留系统指令与当前用户请求的优先级。

```mermaid
---
config:
  htmlLabels: false
  flowchart: { htmlLabels: false, nodeSpacing: 24, rankSpacing: 26, padding: 14, wrappingWidth: 176 }
---
flowchart TB
    accTitle: 短期与长期记忆在 Agent 请求中的完整链路
    Input["当前用户问题"] --> Read["POST /context<br/>并行读取两种记忆"]
    Read --> Short["短期记忆<br/>同会话原文与摘要"]
    Read --> Long["长期记忆<br/>用户与 Agent 记忆"]
    Short --> Run["Agent 组装提示词<br/>调用模型和工具"]
    Long --> Run
    Run --> Write["POST /messages<br/>写回本轮消息"]
    Write --> Records[("MySQL 会话原文")]
    Records --> Cache["更新 Redis 窗口"]
    Records -. 后台 .-> Summary["滚动更新会话摘要"]
    Records -. 后台 .-> Store["提取并写入长期条目"]
    Cache --> Next["供同会话下一轮读取"]
    Summary --> Next
    Store --> Recall["供后续相关请求召回"]

    classDef data fill:#e7f4ed,stroke:#52816b,color:#193b2c
    classDef short fill:#e8f1ff,stroke:#537aaa,color:#193959
    classDef long fill:#f1eaff,stroke:#8463aa,color:#402658
    class Records data
    class Short,Cache,Summary,Next short
    class Long,Store,Recall long
```

图中实线表示请求内读写和记忆的使用方向，虚线标出后台处理。

| POST 路径 | 请求与结果 |
| --- | --- |
| `/context` | 发送 `{"message":"当前问题"}`，获取 `shortTerm` 和 `longTerm`。 |
| `/messages` | 发送 `{"messages":[...]}`，按执行顺序追加用户消息、助手消息和工具记录。 |
| `/end` | 可选。会话收尾时请求后台整理，响应中的 `throughSequence` 是登记时读到的最新序号。 |

以上接口位于 `/api/v1/tenants/{tenant}/users/{user}/agents/{agent}/sessions/{session}` 下。同一会话复用 `session`，新会话更换它。例如，方案评审 Agent 可以在 `review-1` 读取先前提到的方案 B，待后台写入后，在 `review-2` 召回相关的表格偏好和评审约定。

也可以配置模型后调用 `POST /turn`。服务按「系统指令 → 会话摘要 → 用户记忆 → Agent 记忆 → 近期原文 → 当前问题」组装提示词，生成回复、保存本轮用户与助手消息，返回 `answer` 和最后一条消息的 `sequence`。 [HTTP 接口](src/memory/api/MemoryController.java) · [内置单轮实现](src/memory/conversation/AgentExecutor.java)

## 快速开始

在仓库根目录启动应用、MySQL 和 Redis。应用默认发布到 `http://127.0.0.1:8080`，Flyway 在启动时应用数据库迁移。

```sh
docker compose --profile app up -d --build --wait
```

<details>
<summary>体验同会话读取与跨会话召回</summary>

示例使用 MySQL 作为长期记忆 Provider，使用规则提取偏好。设置保存到当前租户的 Agent，路径中的标识支持 1 至 64 个 ASCII 字母、数字、下划线或连字符。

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

`review-1/context` 的 `shortTerm.messages` 会包含刚写入的消息。后台写入完成后，`review-2/context` 的 `longTerm.userProfile` 会包含表格偏好，新会话的 `shortTerm.messages` 为空。首次查询时若后台仍在处理，稍后重试最后一条请求。

</details>

<details>
<summary>本机启动与配置</summary>

安装 JDK 17 和 Maven 后，可以只用 Compose 启动依赖，再运行应用。

```sh
docker compose up -d --wait mysql redis
mvn spring-boot:run
```

- **模型。** 使用 `MEMORY_LLM_MODEL`、`MEMORY_LLM_BASE_URL` 和 `MEMORY_LLM_API_KEY` 配置兼容 OpenAI Chat Completions 的端点，用于 `/turn`、摘要和模型提取。
- **长期记忆。** 环境变量 `MEMORY_LONG_ENABLED` 默认关闭，`MEMORY_LONG_PROVIDER` 默认 `MEMOS`。也可通过 `PUT /settings` 为指定 Agent 更新设置，通过 `GET /settings` 查询。选用 MemOS 或 Mem0 时，按 Compose 配置提供对应的地址、账号或 API 密钥。
- **端口和鉴权。** Compose 的应用发布端口可用 `APP_HOST_PORT` 调整。本机应用默认连接 MySQL 的 `13306` 和 Redis 的 `16379`。设置 `MEMORY_API_TOKEN` 后，请求发送 `Authorization: Bearer <token>`。

Docker Compose 读取终端环境变量和仓库根目录的 `.env`，直接运行 Maven 时在启动终端设置变量。用 `mvn clean verify` 运行测试。 [Compose 配置](compose.yml) · [应用配置](resources/application.yml)

</details>
