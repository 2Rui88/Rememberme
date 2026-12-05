<h1 align="center">Rememberme</h1>

<p align="center">
  <a href="README.en.md"><img src="docs/badges/readme-en.svg" alt="English (current language)"></a>
  <a href="README.md"><img src="docs/badges/readme-zh-cn.svg" alt="简体中文"></a>
</p>

Rememberme gives agents two layers of memory. Short-term memory keeps the current conversation on track. Long-term memory carries user preferences, facts, and workflows into later sessions.

[Short-term memory](#short-term-memory) · [Long-term memory](#long-term-memory) · [Memory flow and agent integration](#memory-flow-and-agent-integration) · [Quick start](#quick-start)

## Short-term memory

**Pick up where the conversation left off.** If a user says, “Evaluate the second one using the same criteria,” the agent needs the earlier context to identify the proposal and the criteria. Rememberme scopes conversation history by `tenant / user / agent / session` and returns `shortTerm.messages` and `shortTerm.summary`.

```mermaid
---
config:
  htmlLabels: false
  flowchart: { htmlLabels: false, nodeSpacing: 24, rankSpacing: 26, padding: 14, wrappingWidth: 176 }
---
flowchart TB
    accTitle: Short-term memory writes, reads, and rolling summaries
    Write["Messages from this turn"] --> Records[("MySQL messages<br/>and sequence numbers")]
    Records -->|After commit| Cache[("Redis message window<br/>Up to 200 messages")]
    Records -. When summary is due .-> Summary["Update summary in background<br/>Save its sequence boundary"]
    Read["Read the same session<br/>on the next turn"] --> Recent["Read recent messages<br/>Redis first, MySQL fallback"]
    Cache --> Recent
    Recent --> Window["Match tool calls to results<br/>Apply the token budget"]
    Window --> Context["shortTerm<br/>Messages and any summary"]
    Summary -->|If history exceeds budget| Context

    classDef data fill:#e7f4ed,stroke:#52816b,color:#193b2c
    classDef short fill:#e8f1ff,stroke:#537aaa,color:#193959
    class Records,Cache data
    class Summary,Window,Context short
```

### How messages are stored

In a single MySQL transaction, Rememberme locks the conversation, assigns each new message an increasing `sequence` number, and stores its role, text, tool calls, and tool results. The transaction also updates the latest sequence number, last write time, and count of completed turns. A user message opens a turn. A subsequent assistant message without tool calls completes it.

After the transaction commits, Rememberme updates the Redis list. The list holds up to **200 messages** and expires after **7 days**. The update checks sequence numbers and cache revisions so that late writes cannot overwrite newer entries. For example, if the cache ends at #40 and receives an update starting at #43, Rememberme clears the incomplete cache. If a read encounters a missing, invalid, or discontinuous list, it loads recent messages from MySQL and tries to rebuild the cache. [Message storage](src/memory/conversation/ConversationStore.java) · [Cache updates and fallback](src/memory/conversation/ShortMemory.java)

### What goes into the model context

1. **Order the recent messages.** Rememberme orders messages from oldest to newest and matches each assistant call’s `toolCalls[].id` to the corresponding result’s `toolCallId`. It drops unmatched tool messages and can still keep the assistant’s text.
2. **Apply the token budget.** The default history budget is **64,000 tokens**, counting message text and tool fields. If the window fits, Rememberme returns it with an empty `summary`. Otherwise, it reserves **2,000 tokens** for the summary, selects a contiguous window starting from the newest message, and checks tool call and result pairs again.
3. **Include the existing summary when needed.** When the history exceeds budget, Rememberme reads the summary from Redis or MySQL. If the summary is still pending, the agent can use the trimmed messages. The current question and any long-term matches are added when the prompt is assembled. [Window selection and token budget](src/memory/conversation/ShortMemory.java)

### How rolling summaries are updated

When a model is configured and at least **20 new messages** fall outside the current summary, the background worker can claim a summarization job. It combines the previous summary and subsequent messages within a **12,000-token** input budget. The summary captures facts, decisions, open tasks, and necessary references in at most **2,000 tokens**.

Suppose the previous summary covers through #40 and the session has reached #64. If the input budget only fits messages through #58, Rememberme sets `summary_through` to 58 and starts from #59 next time. The MySQL update checks the previous boundary to prevent an older job from overwriting a newer summary. Redis caches the updated summary for **1 hour**. MySQL retains the original messages. The number of new messages determines when to generate a summary, while the history token budget determines when to include it in model context. [Rolling summaries](src/memory/conversation/ConversationSummarizer.java)

## Long-term memory

**Carry useful information into the next relevant conversation.** A background worker extracts individual memories from the original conversation. At inference time, Rememberme retrieves entries relevant to the current question. Each candidate belongs to one memory scope.

```mermaid
---
config:
  htmlLabels: false
  flowchart: { htmlLabels: false, nodeSpacing: 24, rankSpacing: 26, padding: 14, wrappingWidth: 176 }
---
flowchart TB
    accTitle: Long-term memory extraction, storage, and retrieval before inference
    Trigger["Background triggers<br/>Session end, turns, or idle time"] --> Delta["Read unprocessed messages"]
    Delta --> Extract["Extract using a model or rules<br/>Deduplicate and correct by scope"]
    Extract --> Store[("Long-term memory provider<br/>USER and AGENT")]
    Store -->|Batch succeeds| Progress["Advance processing cursor<br/>memory_through"]
    Query["Send the current question<br/>before inference"] --> Search["Search both scopes"]
    Store --> Search
    Search --> Limit["Filter and rank by relevance<br/>Allocate 4,000 tokens"]
    Limit --> Context["longTerm<br/>userProfile<br/>agentMemory"]

    classDef data fill:#e7f4ed,stroke:#52816b,color:#193b2c
    classDef long fill:#f1eaff,stroke:#8463aa,color:#402658
    class Store data
    class Extract,Limit,Context long
```

| Scope | Shared across | Example |
| --- | --- | --- |
| `USER` | Sessions and agents for the same user and tenant | “I prefer Markdown tables when comparing proposals.” |
| `AGENT` | Sessions for the same tenant, user, and agent | “This assistant should list constraints before making a recommendation.” |

The long-term memory toggle and provider are configured per `tenant / agent`. To share user memory across agents, enable long-term memory and select the same provider for each agent. [Memory scopes](src/memory/longterm/MemoryProvider.java) · [Agent settings](src/memory/longterm/AgentMemorySettings.java)

### When extraction runs and what it retains

When long-term memory is enabled and a session has unprocessed messages, any of three conditions can trigger the background worker. `POST /end` records the current message sequence, schedules background processing, and returns `202 Accepted`. Processing also runs after **10 completed turns** since the previous batch, or after **10 minutes of inactivity** with no built-in `/turn` request in progress.

When the worker claims a job, it sets the upper sequence boundary for the batch and uses `memory_through` as the previous checkpoint. If the previous batch ended at #40 and the current boundary is #64, messages #41–#64 supply the candidates and earlier messages provide context. Redis helps detect repeated role and text pairs. MySQL stores the processing checkpoint. Summarization and long-term extraction each track their own progress, so their sequence numbers can differ. [Background triggers](src/memory/conversation/ConversationJobs.java) · [Incremental processing](src/memory/conversation/SessionEndMemory.java)

The extractor looks for reusable **facts, preferences, corrections, tasks, and workflows**. Each candidate includes a scope, category, importance, and source sequence number. Rememberme filters candidate text that matches sensitive-content patterns. If the model is unavailable or extraction fails, rules can recognize explicit statements such as “I prefer…” or “This assistant…”. A batch with no candidates can still advance the checkpoint. [Candidate extraction](src/memory/longterm/MemoryJudge.java)

### How writes, corrections, and retries work

- **MySQL and Mem0.** Rememberme deduplicates similar candidates within each scope and searches existing memories in that scope. It skips identical normalized text. When a model is available, it can also recognize equivalent meanings and explicit replacements. If a user changes their preference from tables to bullet points, Rememberme saves the new memory before attempting to delete the entry marked for replacement. MySQL stores and searches text by tenant, user, and scope. Mem0 uses a scoped user identifier.
- **MemOS.** User and agent memories use separate memory cubes. Rememberme batches ordinary additions and submits explicit corrections through feedback. It stores a write plan in MySQL with the upper sequence boundary and confirmation status of each step. If a user preference is saved but an agent workflow correction fails, a retry can resume the same plan and skip the confirmed preference write.
- **Retry checkpoints.** Rememberme advances `memory_through` and the processed turn count after the batch succeeds. A write or cleanup failure leaves the checkpoint in place. The worker can claim the job again after a default **30-second** delay. MemOS retries use the local confirmation record and may resend unconfirmed steps. [Provider writes and corrections](src/memory/longterm/LongMemory.java) · [MemOS write plan](resources/db/migration/V4__memos_write_plan.sql)

### How memories are recalled

Before inference, Rememberme queries the agent’s configured provider with the **current user question** and retrieves results from both the `USER` and `AGENT` scopes. It discards empty text and scored results below **0.3**, applies the sensitive-content filter when enabled, and assembles entries by relevance. It considers up to **20 results per scope** and keeps up to **1,000 characters per entry**.

Both scopes share a **4,000-token** budget. User memories go into `longTerm.userProfile` first, with a **2,400-token** cap. `longTerm.agentMemory` uses the remaining space. For example, if user memories take 1,800 tokens, 2,200 remain for agent memories. If long-term memory is disabled or the provider query fails, the long-term fields are empty and the agent can still use its short-term context. [Retrieval and token budgets](src/memory/longterm/LongMemory.java)

## Memory flow and agent integration

An agent with its own model and tools can fetch context before inference and write the resulting messages back in order. Rememberme loads short-term and long-term memory in parallel. The agent then includes them as background in its prompt while preserving the priority of system instructions and the current user request.

```mermaid
---
config:
  htmlLabels: false
  flowchart: { htmlLabels: false, nodeSpacing: 24, rankSpacing: 26, padding: 14, wrappingWidth: 176 }
---
flowchart TB
    accTitle: The complete short-term and long-term memory flow for an agent request
    Input["Current user question"] --> Read["POST /context<br/>Load both memory layers"]
    Read --> Short["Short-term memory<br/>Session messages and summary"]
    Read --> Long["Long-term memory<br/>User and agent memories"]
    Short --> Run["Assemble the prompt<br/>Run the model and tools"]
    Long --> Run
    Run --> Write["POST /messages<br/>Write this turn back"]
    Write --> Records[("MySQL conversation history")]
    Records --> Cache["Update Redis window"]
    Records -. Background .-> Summary["Update rolling summary"]
    Records -. Background .-> Store["Extract and store<br/>long-term memories"]
    Cache --> Next["Next turn in the same session"]
    Summary --> Next
    Store --> Recall["Future relevant requests"]

    classDef data fill:#e7f4ed,stroke:#52816b,color:#193b2c
    classDef short fill:#e8f1ff,stroke:#537aaa,color:#193959
    classDef long fill:#f1eaff,stroke:#8463aa,color:#402658
    class Records data
    class Short,Cache,Summary,Next short
    class Long,Store,Recall long
```

Solid arrows show reads, writes, and memory use. Dashed arrows mark background processing.

| POST path | Request and result |
| --- | --- |
| `/context` | Send `{"message":"Current question"}` to receive `shortTerm` and `longTerm`. |
| `/messages` | Send `{"messages":[...]}` to append user messages, assistant messages, and tool records in execution order. |
| `/end` | Optionally request background processing at session end. `throughSequence` is the latest sequence number observed when the request was registered. |

These paths are relative to `/api/v1/tenants/{tenant}/users/{user}/agents/{agent}/sessions/{session}`. Reuse the same `session` for an ongoing conversation and choose a new one for a new conversation. For example, a proposal review agent can find the proposal discussed earlier in `review-1`. After background processing completes, the agent can recall relevant table preferences and review conventions in `review-2`.

With a model configured, you can also call `POST /turn`. Rememberme assembles the prompt from system instructions, the session summary, user memories, agent memories, recent messages, and the current question, in that order. It generates a reply, saves the user and assistant messages, and returns the `answer` and the last message’s `sequence`. [HTTP endpoints](src/memory/api/MemoryController.java) · [Built-in turn execution](src/memory/conversation/AgentExecutor.java)

## Quick start

Start the app, MySQL, and Redis from the repository root. The app is available at `http://127.0.0.1:8080` by default, and Flyway applies the database migrations on startup.

```sh
docker compose --profile app up -d --build --wait
```

<details>
<summary>Try same-session history and cross-session recall</summary>

This example uses MySQL as the long-term memory provider and extracts the preference using rules. Settings apply to the selected agent in the current tenant. Path identifiers accept 1 to 64 ASCII letters, digits, underscores, or hyphens.

```sh
api=http://127.0.0.1:8080/api/v1/tenants/demo/users/alice/agents/reviewer

curl -fsS -X PUT "$api/settings" -H 'Content-Type: application/json' \
  -d '{"enabled":true,"provider":"MYSQL","contextRounds":20,"filterSensitive":true}'

curl -fsS -X POST "$api/sessions/review-1/messages" -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{
  "messages": [
    {"role": "user", "content": "I prefer Markdown tables when comparing proposals."},
    {"role": "assistant", "content": "I will use tables to compare proposals in future reviews."}
  ]
}
JSON

curl -fsS -X POST "$api/sessions/review-1/context" -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{"message": "What format did we agree on?"}
JSON

curl -fsS -X POST "$api/sessions/review-1/end"

curl -fsS -X POST "$api/sessions/review-2/context" -H 'Content-Type: application/json' --data-binary @- <<'JSON'
{"message": "Markdown tables"}
JSON
```

`review-1/context` returns the messages you just wrote in `shortTerm.messages`. Once the background worker finishes, `review-2/context` returns the table preference in `longTerm.userProfile`. The new session’s `shortTerm.messages` is empty. If the worker is still processing, retry the last request after a moment.

</details>

<details>
<summary>Local development and configuration</summary>

With JDK 17 and Maven installed, you can start the dependencies with Compose and run the app locally.

```sh
docker compose up -d --wait mysql redis
mvn spring-boot:run
```

- **Model.** Set `MEMORY_LLM_MODEL`, `MEMORY_LLM_BASE_URL`, and `MEMORY_LLM_API_KEY` to configure an OpenAI Chat Completions-compatible endpoint for `/turn`, summaries, and model-based extraction.
- **Long-term memory.** `MEMORY_LONG_ENABLED` defaults to off and `MEMORY_LONG_PROVIDER` defaults to `MEMOS`. Use `PUT /settings` to update an agent’s settings and `GET /settings` to read them. For MemOS or Mem0, supply the relevant endpoint, account, or API key as documented in the Compose configuration.
- **Ports and authentication.** Use `APP_HOST_PORT` to change the published port. A locally run app connects to MySQL on port `13306` and Redis on port `16379` by default. If you set `MEMORY_API_TOKEN`, send `Authorization: Bearer <token>` with each request.

Docker Compose reads environment variables and the repository’s `.env` file. Set variables in your shell when running Maven directly. Run `mvn clean verify` to run the tests. [Compose configuration](compose.yml) · [Application configuration](resources/application.yml)

</details>
