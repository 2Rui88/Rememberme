# Rememberme

Rememberme 是一个面向 Agent 的记忆服务，使用 Java 17 和 Spring Boot 实现。**短期记忆**帮助 Agent 在同一会话里接着做事，保留近期原始消息，并在历史超出预算时补充会话摘要。**长期记忆**从对话中提取值得复用的事实、偏好和工作流程，按当前问题召回，供新会话或同一用户的其他 Agent 使用。

## 整体链路

在一次 Agent 调用中，**读取记忆发生在推理前，写回消息发生在推理后，摘要和长期记忆提取由后台处理**。因此，当前回复可以使用已经可查的记忆，本轮新提取的长期记忆则在后台写入完成后供后续请求召回。

```mermaid
sequenceDiagram
    participant A as Agent 运行时
    participant R as Rememberme
    participant C as 会话存储
    participant P as 长期记忆 Provider
    participant W as 后台任务

    A->>R: POST /context，传入当前问题和会话标识
    par 读取同一会话
        R->>C: 加载近期消息，超预算时读取摘要
        C-->>R: 短期上下文
    and 按当前问题召回
        R->>P: 检索用户记忆和当前 Agent 记忆
        P-->>R: 相关记忆
    end
    R-->>A: shortTerm 和 longTerm
    A->>A: 组装上下文，调用模型并执行所需工具
    A->>R: POST /messages，写回本轮消息
    R->>C: MySQL 提交后更新 Redis 缓存
    R-->>A: 返回已保存消息及序号
    W->>C: 轮询达到条件的会话任务
    opt 摘要任务就绪
        W->>C: 读取上一版摘要和新增消息，更新摘要
    end
    opt 启用长期记忆且写入任务就绪
        W->>C: 按处理进度读取会话消息
        W->>W: 从新增消息提取并筛选候选记忆
        W->>P: 按作用域写入长期记忆
    end
```

| 记忆 | 作用域 | 放进上下文的内容 |
| --- | --- | --- |
| 短期记忆 | `tenant / user / agent / session` | 当前会话的近期消息及按需加载的摘要 |
| 用户长期记忆（`USER`） | `tenant / user` | 相关的用户事实和偏好，在该租户内跨 Agent、跨会话共享 |
| Agent 长期记忆（`AGENT`） | `tenant / user / agent` | 相关的工作流程、约定和任务事实，供同一用户的同一 Agent 跨会话使用 |

## 短期记忆如何保留会话进度

1. **先持久化，再更新缓存。** 会话消息按递增的 `sequence` 追加到 MySQL。Redis 缓存最近最多 200 条消息，有效期为 7 天。缓存缺失、读取失败或序号不连续时，服务从 MySQL 读取近期消息并尝试重建缓存。
2. **在 token 预算内保留最近的原文。** 会话历史预算默认是 64,000 tokens。窗口超预算时，从最新消息往前保留连续消息，并为已有摘要预留 2,000 tokens。窗口会检查工具调用与结果的配对，避免把孤立的工具结果或缺少结果的工具调用传给模型。
3. **后台滚动更新摘要。** 配置模型后，当累计至少 20 条尚未被摘要覆盖的消息时，后台任务把上一版摘要和新增消息交给模型，提炼已确认的事实、决定、待办和必要引用，并记录覆盖到的消息序号。读取历史时按需使用已有摘要，原始消息继续存放在 MySQL。

相关实现见 [ShortMemory](src/memory/conversation/ShortMemory.java)、[ConversationStore](src/memory/conversation/ConversationStore.java) 和 [ConversationSummarizer](src/memory/conversation/ConversationSummarizer.java)。

## 长期记忆如何形成并被召回

### 从对话提取与写入

1. **触发后台任务。** 启用长期记忆后，调用 `/end`、自上次处理后累计完成 10 轮，或会话空闲 10 分钟且没有内置 `/turn` 正在运行，都可触发长期记忆处理。`/end` 登记当前消息序号并返回 `202 Accepted`，由后台任务继续处理。
2. **从增量消息筛选候选记忆。** 后台根据 MySQL 中的处理进度读取新增消息，必要时用旧对话解析指代。提取提示词要求保留可复用的事实、偏好、纠正、任务和流程，排除临时信息、猜测和机密。模型不可用或返回异常时，规则仍能识别部分明确表达的偏好、约定和纠正。候选文本还会经过敏感模式过滤。
3. **在对应作用域去重和写入。** `MYSQL` 和 `MEM0` 会查询同一作用域的既有记忆，判断保留、跳过或替换。确认写入新条目后才删除被取代的旧条目。`MEMOS` 按作用域分批新增，显式纠正通过 feedback 处理，并在 MySQL 中记录写入计划及已确认的步骤，供重试时跳过这些步骤。后台完成一批处理后推进持久化进度。

### 按当前问题召回

用当前用户输入检索 `USER` 和 `AGENT` 两个作用域。服务过滤低分结果，并按配置筛除匹配敏感模式的文本，按相关度排序后整理为 `userProfile` 和 `agentMemory`。两类记忆共用 4,000 tokens 的预算，其中用户记忆最多使用 2,400 tokens。Provider 检索异常时返回空的长期上下文，Agent 仍可使用短期记忆继续处理请求。

| Provider | 实现 |
| --- | --- |
| `MYSQL` | 使用项目已有的 MySQL 按作用域保存记忆，在近期条目中做文本相关度检索，适合本地验证。 |
| `MEMOS` | 通过独立的 Cube 划分用户记忆和 Agent 记忆，调用 MemOS 的检索、写入和反馈接口。 |
| `MEM0` | 通过带作用域的用户标识调用 Mem0 的记忆检索和写入接口。 |

相关实现见 [ConversationJobs](src/memory/conversation/ConversationJobs.java)、[SessionEndMemory](src/memory/conversation/SessionEndMemory.java)、[MemoryJudge](src/memory/longterm/MemoryJudge.java) 和 [LongMemory](src/memory/longterm/LongMemory.java)。

## 接入实际 Agent

以方案评审 Agent 为例。用户在当前会话里给出两份方案，接着说「第二份也按刚才的标准评估」。短期窗口里的原始消息或摘要帮助 Agent 找到「第二份」和「刚才的标准」。同一次会话中，用户说「我偏好用 Markdown 表格对比候选方案」，可以沉淀为用户长期记忆。用户约定「这个助手评审时先列约束，再给推荐」，可以沉淀为 Agent 长期记忆。新开会话后，Agent 可以按新问题召回这两条相关约定，同一用户的其他 Agent 也可以召回表格偏好。

**已有 Agent 运行时**可以保留自己的模型、提示词和工具调用流程，接入三个节点。

1. **模型调用前**，用当前输入调用 `POST /context`。将 `shortTerm.summary`、按序排列的 `shortTerm.messages`，以及 `longTerm.userProfile` 和 `longTerm.agentMemory` 放入模型上下文。把召回的记忆作为背景资料，保留系统指令和当前用户请求的优先级。
2. **本轮任务完成后**，用 `POST /messages` 按实际顺序写回用户消息、助手消息和需要保留的工具调用与结果。助手消息用 `toolCalls` 记录调用，工具结果用对应的 `toolCallId` 关联。同一会话持续复用相同的四级标识，新会话更换 `session` 即可。
3. **会话收尾时**，可以调用 `POST /end` 提前登记长期记忆处理。常规运行也可依靠后台的轮数和空闲触发。

**内置单轮生成**通过 `POST /turn` 完成并行读取、上下文组装、模型生成和消息写回，返回 `answer` 和最后一条消息的 `sequence`。配置模型后即可用它体验完整的一轮对话。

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

curl -fsS -X POST "$api/sessions/review-1/end"

curl -fsS -X POST "$api/sessions/review-2/context" -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{"message": "对比候选方案"}
JSON
```

后台写入完成后，最后一个请求的 `longTerm.userProfile` 会包含表格偏好，`shortTerm.messages` 对于这个新会话为空。首次查询若赶在后台写入前，稍后重试最后一个请求即可。

以下路径均以 `/api/v1/tenants/{tenant}/users/{user}/agents/{agent}` 为前缀。

| 方法和相对路径 | 用途 |
| --- | --- |
| `GET /settings`、`PUT /settings` | 读取或更新租户内该 Agent 的设置。 |
| `POST /sessions/{session}/context` | 用 `{"message":"当前问题"}` 加载短期和长期上下文。 |
| `POST /sessions/{session}/messages` | 用 `{"messages":[...]}` 追加消息。 |
| `POST /sessions/{session}/turn` | 用与 `/context` 相同的请求体完成内置单轮生成和写回，需要配置模型。 |
| `POST /sessions/{session}/end` | 登记后台处理，返回当前的 `throughSequence`。 |

`contextRounds` 是当前设置 API 保留的字段，实际短期窗口由近期消息条数和 token 预算决定。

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
