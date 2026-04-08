# Heimdall — Spec Document

## 1. Vision

Heimdall is a desktop LLM chat application built with Tauri 2.0 that routes all requests through OpenRouter, giving the user access to any model they have API access to. It provides a conversation-based interface with standard chat, agentic coding sessions with file system access, multi-model/multi-run query dispatch with auto-synthesis, MCP server integration, and semantic search over past conversations — all persisted to Supabase.

Single-user, Windows-only, personal tool. It exists so the user has a single local interface that can talk to any model, compare responses across models, do agentic file work, and remember past conversations — without being locked to one provider's UI.

---

## 2. Users

| User Type | Goals |
|---|---|
| Solo power user (the owner) | Run multi-model conversations, compare and synthesize responses, do agentic coding work against local folders, connect MCP servers for extended tooling, search past conversations semantically, track token spend and cost across time windows |

Single user type. No authentication, no multi-user, no roles.

---

## 3. Capabilities

### Feature Area 1: Application Bootstrap & First-Launch Setup

| # | Capability | Detail |
|---|---|---|
| 1.1 | Load local settings on every launch | Read all settings from `tauri-plugin-store` on startup. |
| 1.2 | Block on missing credentials | If any of `openrouterApiKey`, `openaiApiKey`, `supabaseUrl`, `supabaseAnonKey` are missing or empty, render SetupWizard as a blocking modal. App is unusable until all four are provided. |
| 1.3 | SetupWizard step-by-step flow | One input per step, no skipping. No validation of key correctness — save as-entered. On completion, write all four values to `tauri-plugin-store` and dismiss. |
| 1.4 | Initialize Supabase client | Using stored URL and anon key. If unreachable, degrade to local-only mode. |
| 1.5 | Restore conversation state | Load conversation list from Supabase. Messages load lazily on first conversation focus. |
| 1.6 | Reconnect MCP servers | Connect all globally-enabled MCP servers on launch. Failures do not block startup. |
| 1.7 | Fetch model pricing | `GET /api/v1/models` from OpenRouter on launch. Cache in memory and persist to `tauri-plugin-store`. If fetch fails, use last cached pricing. |

### Feature Area 2: Navigation & Conversation Management

| # | Capability | Detail |
|---|---|---|
| 2.1 | Two application modes | Top nav toggle: **Chat** and **Coding**. One mode active at a time. Mode switch does not destroy the active conversation — it stays in memory. |
| 2.2 | Session History sidebar | Left sidebar lists all past conversations from Supabase, newest first. Clicking a conversation loads it in the main panel. Active conversation visually highlighted. |
| 2.3 | New conversation | "New Chat" or "New Coding Session" action. Coding requires folder picker first; cancel = no session created. |
| 2.4 | Background conversation continuity | If a conversation has an in-flight API call (streaming, agentic loop), switching away does NOT cancel it. It continues in memory. Switching back shows accumulated progress. |
| 2.5 | Conversation title logic | Default: "New Chat" / "New Coding Session". After first user message: first 40 chars, truncated with `…`. User can rename via double-click inline edit in sidebar. |
| 2.6 | Coding mode sidebar | Shows Session History AND a file tree browser for the active coding session's working directory, both visible simultaneously. |
| 2.7 | Settings view | Full-page view from sidebar nav. Contains API keys, model shortlist, default model, synthesis model, global system prompt, coding system prompt. Save/Discard buttons. |
| 2.8 | Token Dashboard view | Full-page view from sidebar nav. Summary cards, traffic chart, model breakdown table with cost. |
| 2.9 | MCP Status view | Full-page view from sidebar nav. Server list, add/remove, status badges. |
| 2.10 | Sidebar nav icons | Tokens, Settings, MCP Status, Help — persistent at bottom of sidebar in both modes. |
| 2.11 | Lazy message loading | Messages fetched from Supabase only when a conversation becomes active. Not preloaded. |
| 2.12 | Rapid switching | Clicking through multiple conversations quickly loads only the final one. In-flight fetches for skipped conversations cancelled or ignored. |

### Feature Area 3: Standard Chat

| # | Capability | Detail |
|---|---|---|
| 3.1 | Message rendering | User messages right-aligned/distinct. Assistant messages left-aligned with Heimdall avatar. Markdown rendering: headers, bold, italic, inline code, fenced code blocks with syntax highlighting + copy button, tables, blockquotes, ordered/unordered lists. |
| 3.2 | Input behavior | Enter sends, Shift+Enter adds newline. |
| 3.3 | Standard send flow | Optimistic append → create conversation in Supabase if first message → save user message → async embed → stream API call → on complete: save assistant message, async embed, write token event, update session store. |
| 3.4 | Context array rules | Include: user messages, standard assistant messages, synthesis messages, tool_use/tool_result. Exclude: messages with `excluded_from_context = true` (raw parallel responses). |
| 3.5 | Streaming | `fetch` with `stream: true`, SSE chunk parsing, tool_use buffering, usage extraction from final chunk. Tokens render incrementally. |
| 3.6 | Global system prompt injection | Prepended to every chat mode API call if non-empty. Empty = no system message. NOT applied to coding mode. |

### Feature Area 4: Multi-Send System

| # | Capability | Detail |
|---|---|---|
| 4.1 | Per-query activation | Two toggle pills in input bar: "Multi-Model" and "Multi-Send". Either or both can be active simultaneously. |
| 4.2 | Multi-Model controls | When active, shows checkboxes for each shortlist model. Current model pre-checked. At least one must be checked. |
| 4.3 | Multi-Run controls | When active, shows "Runs per model" number input. Default 3, minimum 1. |
| 4.4 | Cost warning | If total calls (`selectedModels.length × runCount`) > 5, show confirmation dialog before dispatch. |
| 4.5 | Parallel dispatch | All calls dispatched via `Promise.all`. Each streams independently into its own collapsible panel. |
| 4.6 | Synthesis call | After all runs complete, single non-streaming call to synthesis model using hardcoded synthesis prompt. |
| 4.7 | Display layout | Synthesis panel at top (distinct styling). Collapsible raw response panels below, collapsed by default, labeled `{modelDisplayName} — Run {n}`. |
| 4.8 | Context exclusion | Raw parallel responses saved with `excluded_from_context = true`. Synthesis saved with `excluded_from_context = false`. Only synthesis enters future context. |
| 4.9 | call_type assignment | Multi-model only → `multi_model`. Multi-run only → `multi_run`. Both → `combined`. |

**Synthesis prompt (hardcoded, do not modify):**

```
You are a response synthesizer. Your job is to analyze multiple LLM responses to the same question and produce a single high-quality synthesized answer.

Follow this process:
1. Internal consistency: For any model with multiple runs, assess whether its answers are consistent. Note inconsistencies.
2. Cross-model agreement: Identify claims all models agree on. These are high-confidence.
3. Divergence: Identify claims where models disagree. Flag these as uncertain.
4. Hallucination detection: If one response makes a claim directly contradicted by all others, flag it explicitly as a likely hallucination.
5. Final answer: Write a synthesized response leading with high-confidence information, followed by uncertain areas with appropriate hedging, and explicit hallucination flags if any exist.

Format your response exactly as follows:

## Synthesis
[Your synthesized answer here]

## Confidence Notes
[Uncertainties, disagreements, and any suspected hallucinations. If all responses agreed and were consistent, write "High confidence — all responses consistent."]
```

**Synthesis user message (constructed dynamically):**

```
Original question: "{userMessage}"

Responses:
---
[MODEL: {modelDisplayName}] [RUN {n}]:
{responseContent}
---
[repeat for all responses, in order: model A run 1, model A run 2, model B run 1, etc.]
```

### Feature Area 5: Coding Mode

| # | Capability | Detail |
|---|---|---|
| 5.1 | Working directory selection | Folder picker on session creation. Path shown in header. "Change folder" button to reselect. |
| 5.2 | Coding system prompt | User-editable in Settings. Ships with default template. `{workingDirectory}` replaced at runtime. Global system prompt NOT applied to coding mode. |
| 5.3 | Six file system tools | `read_file`, `write_file`, `create_file`, `delete_file`, `list_directory`, `run_command`. All validated through Rust path checking. |
| 5.4 | Path validation (Rust) | All file operations validated via `canonicalize` + `starts_with`. Paths outside working directory return error string to model. Never throws. |
| 5.5 | Five autonomy modes | `plan`, `confirm_all`, `confirm_destructive`, `autonomous`, `bypass`. |
| 5.6 | Plan mode flow | `submit_plan` tool injected. Model must call it first. Plan shown in approval panel. Approve → mode becomes `confirm_destructive` for remainder of run. Reject → user types feedback, model replans. |
| 5.7 | Confirm dialogs | Show tool name + JSON parameters. Approve or Reject. Rejection returns `"Action rejected by user."` to model. |
| 5.8 | `run_command` execution | Runs via `tauri_plugin_shell` in working directory. Captures stdout, stderr, exit code. Returns formatted string. |
| 5.9 | `run_command` Kill button | No automatic timeout. UI shows Kill button while command is in flight. Killing returns `"Command terminated by user after {N}s"` to model. |
| 5.10 | Agentic loop | Max 50 iterations. Each iteration: API call → if tool_use, execute tools sequentially → append results → repeat. No tool_use = end loop. At 50: warning banner, loop paused. |
| 5.11 | Bypass mode warning | Persistent red banner: `"⚠ BYPASS MODE — All actions execute without confirmation. This cannot be undone."` |
| 5.12 | Action log | Collapsible log of all tool calls in autonomous and bypass modes. |
| 5.13 | File tree browser | Sidebar shows file/folder tree of working directory alongside session history. |

**Default coding system prompt (ships with app, user-editable):**

```
You are a coding agent operating within the directory: {workingDirectory}

You have access to the following tools to read and modify files within this directory:
- read_file: Read the full contents of a file
- write_file: Overwrite a file with new content (creates the file if it does not exist)
- create_file: Create a new file with initial content (fails if file already exists)
- delete_file: Permanently delete a file
- list_directory: List the contents of a directory (files and subdirectories)
- run_command: Execute a shell command within the working directory

Rules you must follow:
- Always read a file before modifying it unless you are creating it from scratch
- Never access or reference paths outside of {workingDirectory}
- In planning mode, you must call submit_plan with your full plan before calling any other tool. Wait for approval.
- State what you are about to do before calling a tool
- If a task is ambiguous, ask for clarification before acting
- After completing a task, summarize what was done and what files were changed
```

**Autonomy mode behavior matrix:**

| Mode | Label | `read_file`, `create_file`, `list_directory` | `write_file` (overwrite), `delete_file` | `run_command` |
|---|---|---|---|---|
| `plan` | Planning | Blocked until plan approved, then silent | Blocked until plan approved, then confirm | Blocked until plan approved, then confirm |
| `confirm_all` | Confirm All | Confirm dialog | Confirm dialog | Confirm dialog |
| `confirm_destructive` | Confirm Destructive | Execute silently | Confirm dialog | Confirm dialog |
| `autonomous` | Autonomous | Execute silently | Execute silently | Confirm dialog |
| `bypass` | Full Bypass | Execute silently | Execute silently | Execute silently |

**File system tool definitions (OpenAI function_calling format):**

```json
[
  {
    "name": "read_file",
    "description": "Read the full contents of a file within the working directory.",
    "parameters": {
      "type": "object",
      "properties": {
        "path": { "type": "string", "description": "Relative path from the working directory root." }
      },
      "required": ["path"]
    }
  },
  {
    "name": "write_file",
    "description": "Write content to a file, overwriting it if it exists or creating it if it does not.",
    "parameters": {
      "type": "object",
      "properties": {
        "path": { "type": "string" },
        "content": { "type": "string" }
      },
      "required": ["path", "content"]
    }
  },
  {
    "name": "create_file",
    "description": "Create a new file. Fails if the file already exists.",
    "parameters": {
      "type": "object",
      "properties": {
        "path": { "type": "string" },
        "content": { "type": "string" }
      },
      "required": ["path", "content"]
    }
  },
  {
    "name": "delete_file",
    "description": "Permanently delete a file within the working directory.",
    "parameters": {
      "type": "object",
      "properties": {
        "path": { "type": "string" }
      },
      "required": ["path"]
    }
  },
  {
    "name": "list_directory",
    "description": "List the contents of a directory within the working directory.",
    "parameters": {
      "type": "object",
      "properties": {
        "path": { "type": "string", "description": "Relative path. Use '.' for the root working directory." }
      },
      "required": ["path"]
    }
  },
  {
    "name": "run_command",
    "description": "Execute a shell command within the working directory. Use for running build tools, tests, git commands, etc.",
    "parameters": {
      "type": "object",
      "properties": {
        "command": { "type": "string", "description": "The full shell command to execute." }
      },
      "required": ["command"]
    }
  }
]
```

**`submit_plan` tool definition (injected only in `plan` mode):**

```json
{
  "name": "submit_plan",
  "description": "Submit your plan before taking any actions. You must call this first and wait for approval before calling any other tool.",
  "parameters": {
    "type": "object",
    "properties": {
      "steps": {
        "type": "array",
        "items": { "type": "string" },
        "description": "Ordered list of planned actions in plain English. Be specific about which files will be modified."
      },
      "summary": {
        "type": "string",
        "description": "One-sentence description of what this plan accomplishes."
      }
    },
    "required": ["steps", "summary"]
  }
}
```

**Rust path validation:**

```rust
fn validate_path(working_dir: &str, relative_path: &str) -> Result<PathBuf, String> {
    let base = PathBuf::from(working_dir)
        .canonicalize()
        .map_err(|e| e.to_string())?;
    let target = base.join(relative_path)
        .canonicalize()
        .unwrap_or_else(|_| base.join(relative_path));
    if target.starts_with(&base) {
        Ok(target)
    } else {
        Err(format!("Path '{}' is outside the working directory. Access denied.", relative_path))
    }
}
```

**`run_command` output format:**

```
Exit code: {code}
stdout:
{stdout}
stderr:
{stderr}
```

### Feature Area 6: Token Tracking & Cost

| # | Capability | Detail |
|---|---|---|
| 6.1 | Token event logging | Write to Supabase after every API call: conversation_id, model, input_tokens, output_tokens, call_type, run_group_id. |
| 6.2 | Session store | In-memory Zustand store, reset on launch. Source of truth for "Current Session" metric. |
| 6.3 | Dashboard summary cards | Current Session, Last Hour, Today, This Week, This Month — each showing input/output/total tokens. |
| 6.4 | Per-model breakdown table | Model name, input tokens, output tokens, total tokens, estimated cost. |
| 6.5 | Cost calculation | Fetch pricing from OpenRouter `GET /api/v1/models`. Cost = `pricing.prompt × input_tokens + pricing.completion × output_tokens`. |
| 6.6 | Traffic chart | Bar chart of token usage distribution over time. |
| 6.7 | Dashboard refresh | Queries refresh on open and every 60 seconds while active. |

### Feature Area 7: MCP Integration

| # | Capability | Detail |
|---|---|---|
| 7.1 | Two transport types | SSE (TypeScript, `@modelcontextprotocol/sdk`) and stdio (Rust, `tauri-plugin-shell`). |
| 7.2 | MCP Manager UI | In MCP Status view. Server list with name, transport, status badge (Connected/Disconnected/Error), enabled toggle, delete. Add Server form. |
| 7.3 | Tool injection | Before each API call, query all connected+enabled MCP servers for tool lists. Merge with native tools. Pass as `tools` to OpenRouter. |
| 7.4 | Tool call routing | MCP tool calls in model responses identified by name and routed to correct MCP client. |
| 7.5 | Per-conversation overrides | MCP icon in conversation header opens popover. Toggle servers per-conversation. `null` = use global config. |
| 7.6 | Error handling | Server crash or tool timeout: return error string to model as tool_result (`"MCP server '{name}' is unreachable. Tool call failed."`). Update badge to Error. Show toast to user. |
| 7.7 | Auto-connect on launch | All globally-enabled servers connect on startup. Failures set badge to Error, do not block launch. |

**MCP server config structure:**

```typescript
interface MCPServerConfig {
  id: string;
  name: string;
  transport: 'sse' | 'stdio';
  url?: string;            // SSE only
  command?: string;        // stdio only
  args?: string[];         // stdio only
  env?: Record<string, string>;  // stdio only
  enabled: boolean;
}
```

**Effective server list for a conversation:**

```typescript
function getEffectiveServers(globalServers: MCPServerConfig[], overrides: Record<string, boolean> | null): MCPServerConfig[] {
  return globalServers.filter(server => {
    if (!server.enabled) return false;
    if (overrides === null) return true;
    if (server.id in overrides) return overrides[server.id];
    return true;
  });
}
```

**Rust stdio bridge commands:**

```rust
#[tauri::command]
async fn spawn_mcp_server(id: String, command: String, args: Vec<String>, env: HashMap<String, String>) -> Result<(), String>

#[tauri::command]
async fn send_mcp_message(id: String, message: String) -> Result<(), String>

#[tauri::command]
async fn stop_mcp_server(id: String) -> Result<(), String>
```

Rust emits Tauri event `mcp-message-{id}` on stdout lines. TypeScript `stdio.ts` listens to receive responses.

### Feature Area 8: Vector Search

| # | Capability | Detail |
|---|---|---|
| 8.1 | Model-triggered only | `search_past_conversations` tool injected in chat mode only. No automatic retrieval, no heuristics, no keyword detection. |
| 8.2 | Search flow | Model calls tool → frontend embeds query via OpenAI → Supabase RPC `search_messages` → top N results by cosine similarity → formatted as tool_result. |
| 8.3 | Configurable result count | Tool accepts optional `count` parameter (default 5). Model can request more results. |
| 8.4 | Iterative search | Model can call the tool multiple times with different queries or higher counts. Each call executes independently. |
| 8.5 | Embedding scope | Async, non-blocking. Applied to user messages and standard/synthesis assistant messages only. Not tool messages, not raw parallel responses. |

**Tool definition:**

```json
{
  "name": "search_past_conversations",
  "description": "Semantically search past conversations. Call this when the user references a previous discussion, project, or topic they want to revisit. Do not call this for every message — only when the user is clearly referencing past context.",
  "parameters": {
    "type": "object",
    "properties": {
      "query": {
        "type": "string",
        "description": "A natural language description of what to search for in past conversations."
      },
      "count": {
        "type": "integer",
        "description": "Number of results to return. Default 5.",
        "default": 5
      }
    },
    "required": ["query"]
  }
}
```

**Tool result format:**

```
Found {n} relevant past messages:

[1] Conversation: "{conversationTitle}" ({date})
Similarity: {similarity * 100}%
Role: {role}
Content: {content}

[2] ...
```

### Feature Area 9: Model Selection & Settings

| # | Capability | Detail |
|---|---|---|
| 9.1 | Model shortlist | User-managed ordered list. Add via Display Name + Model ID (manual entry). Drag to reorder. Delete. |
| 9.2 | Default model | User-configurable in Settings. Ships with `deepseek/deepseek-r1`. New conversations use this model. |
| 9.3 | Per-conversation model selector | Dropdown in conversation header, populated from shortlist. |
| 9.4 | Synthesis model | User-configurable in Settings. Ships with `deepseek/deepseek-r1`. |
| 9.5 | Global system prompt | Textarea in Settings. Applied to chat mode API calls if non-empty. Not applied to coding mode. |
| 9.6 | Coding system prompt | Separate textarea in Settings. Ships with default template. `{workingDirectory}` injected at runtime. |
| 9.7 | API key management | All four keys editable in Settings at any time. Stored in `tauri-plugin-store` only, never in Supabase. |

---

## 4. Technical Design

### Tech Stack

| Layer | Choice | Notes |
|---|---|---|
| Desktop shell | Tauri 2.0 | Windows-only target |
| Frontend | React 18 + TypeScript | |
| Styling | Tailwind CSS v3 | Bifrost Aurora design system |
| Font | Space Grotesk | Google Fonts |
| State management | Zustand | Latest stable |
| Database | Supabase | PostgreSQL + pgvector extension |
| Embeddings | OpenAI `text-embedding-3-small` | 1536 dimensions |
| MCP client (SSE) | `@modelcontextprotocol/sdk` | TypeScript |
| MCP client (stdio) | `tauri-plugin-shell` | Rust |
| LLM API | OpenRouter | `https://openrouter.ai/api/v1` |
| Model pricing | OpenRouter `GET /api/v1/models` | Fetched on launch, cached |
| Local config | `tauri-plugin-store` | JSON in Tauri app data dir |
| File system | Tauri fs plugin | Rust-validated sandbox |

No Python sidecar. All API calls from TypeScript. System operations through Tauri Rust commands.

### Data Model — Supabase

```sql
CREATE EXTENSION IF NOT EXISTS vector;

CREATE TABLE conversations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL DEFAULT 'New Conversation',
  mode TEXT NOT NULL CHECK (mode IN ('chat', 'coding')),
  model TEXT NOT NULL,
  working_directory TEXT,
  autonomy_mode TEXT CHECK (autonomy_mode IN ('plan', 'confirm_all', 'confirm_destructive', 'autonomous', 'bypass')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK (role IN ('user', 'assistant', 'tool_use', 'tool_result', 'synthesis')),
  content TEXT NOT NULL,
  model TEXT,
  embedding VECTOR(1536),
  run_group_id UUID,
  run_index INTEGER,
  call_type TEXT CHECK (call_type IN ('standard', 'multi_model', 'multi_run', 'combined', 'synthesis')),
  excluded_from_context BOOLEAN NOT NULL DEFAULT FALSE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX ON messages USING hnsw (embedding vector_cosine_ops);

CREATE TABLE token_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  conversation_id UUID REFERENCES conversations(id) ON DELETE CASCADE,
  model TEXT NOT NULL,
  input_tokens INTEGER NOT NULL,
  output_tokens INTEGER NOT NULL,
  call_type TEXT NOT NULL,
  run_group_id UUID,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX idx_token_events_created_at ON token_events (created_at);

CREATE OR REPLACE FUNCTION search_messages(
  query_embedding VECTOR(1536),
  match_count INT DEFAULT 5
)
RETURNS TABLE (
  id UUID,
  conversation_id UUID,
  content TEXT,
  role TEXT,
  created_at TIMESTAMPTZ,
  similarity FLOAT
)
LANGUAGE SQL STABLE AS $$
  SELECT
    m.id,
    m.conversation_id,
    m.content,
    m.role,
    m.created_at,
    1 - (m.embedding <=> query_embedding) AS similarity
  FROM messages m
  WHERE m.embedding IS NOT NULL
    AND m.excluded_from_context = FALSE
  ORDER BY m.embedding <=> query_embedding
  LIMIT match_count;
$$;
```

### Data Model — Local Settings (`tauri-plugin-store`)

**Key: `settings`**

```typescript
interface AppSettings {
  openrouterApiKey: string;
  openaiApiKey: string;
  supabaseUrl: string;
  supabaseAnonKey: string;
  defaultModel: string;          // default: "deepseek/deepseek-r1"
  synthesisModel: string;        // default: "deepseek/deepseek-r1"
  globalSystemPrompt: string;    // default: ""
  codingSystemPrompt: string;    // default: see Feature Area 5
  modelShortlist: ModelEntry[];
}

interface ModelEntry {
  id: string;          // OpenRouter model ID
  displayName: string;
}
```

**Key: `mcpServers`** — `MCPServerConfig[]`

**Key: `cachedPricing`** — `Record<string, { prompt: string; completion: string }>` (last successful fetch)

### Zustand Stores

- **`conversationStore`** — active conversation, in-memory message cache, isLoading, multi-send state
- **`sessionStore`** — in-memory token totals (reset on launch)
- **`settingsStore`** — mirrors `tauri-plugin-store` for fast reads; writes go to both
- **`pricingStore`** — model pricing from OpenRouter, loaded on launch

### Streaming Implementation

```typescript
async function streamCompletion(params: {
  model: string;
  messages: APIMessage[];
  tools?: Tool[];
  onToken: (token: string) => void;
  onToolUse: (toolCall: ToolUse) => void;
  onComplete: (usage: { input_tokens: number; output_tokens: number }) => void;
  onError: (error: Error) => void;
}): Promise<void>
```

- `fetch` with `stream: true` and `stream_options: { include_usage: true }`
- Parse SSE: split on `\n\n`, parse `data:` lines as JSON
- `data: [DONE]` = end of stream
- Final chunk before `[DONE]` contains `usage` with `prompt_tokens` and `completion_tokens`
- Tool calls buffered until stream ends, then `onToolUse` called
- JSON parse or HTTP errors call `onError`, incomplete message not saved

### Project Structure

```
heimdall/
├── src-tauri/
│   ├── src/
│   │   ├── main.rs
│   │   ├── lib.rs
│   │   └── commands/
│   │       ├── fs.rs           # File system commands
│   │       └── mcp.rs          # MCP stdio bridge
│   ├── Cargo.toml
│   └── tauri.conf.json
├── src/
│   ├── main.tsx
│   ├── App.tsx
│   ├── components/
│   │   ├── layout/
│   │   │   ├── TopNav.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   └── SessionHistory.tsx
│   │   ├── chat/
│   │   │   ├── ChatView.tsx
│   │   │   ├── MessageList.tsx
│   │   │   ├── MessageBubble.tsx
│   │   │   ├── MessageInput.tsx
│   │   │   ├── MultiSendBar.tsx
│   │   │   └── SynthesisPanel.tsx
│   │   ├── coding/
│   │   │   ├── CodingView.tsx
│   │   │   ├── FileTree.tsx
│   │   │   ├── AutonomyModeSelector.tsx
│   │   │   ├── PlanApprovalPanel.tsx
│   │   │   ├── ConfirmActionDialog.tsx
│   │   │   └── ActionLog.tsx
│   │   ├── tokens/
│   │   │   └── TokenDashboard.tsx
│   │   ├── mcp/
│   │   │   ├── MCPManager.tsx
│   │   │   └── MCPOverridePopover.tsx
│   │   ├── settings/
│   │   │   ├── SettingsView.tsx
│   │   │   ├── ModelShortlist.tsx
│   │   │   └── SetupWizard.tsx
│   │   └── shared/
│   │       ├── ConfirmDialog.tsx
│   │       └── MarkdownRenderer.tsx
│   ├── store/
│   │   ├── conversationStore.ts
│   │   ├── settingsStore.ts
│   │   ├── sessionStore.ts
│   │   └── pricingStore.ts
│   ├── services/
│   │   ├── openrouter.ts
│   │   ├── openai.ts
│   │   ├── supabase.ts
│   │   └── mcp/
│   │       ├── client.ts
│   │       ├── sse.ts
│   │       └── stdio.ts
│   ├── hooks/
│   │   ├── useChat.ts
│   │   ├── useMultiSend.ts
│   │   ├── useAgentLoop.ts
│   │   └── useTokens.ts
│   └── types/
│       └── index.ts
├── stitch/                      # Visual reference mockups (DO NOT modify)
├── package.json
└── README.md
```

---

## 5. Interface

The Stitch mockups (`stitch/` folder) are the **primary visual reference** for all UI implementation. The Bifrost Aurora DESIGN.md provides design tokens and rules. When in doubt, match the Stitch mockups.

### Global Layout

- **Top nav bar**: Heimdall branding (left), CHAT / CODING mode toggle (center), user icon (right)
- **Left sidebar**: Session History + bottom nav icons (Tokens, Settings, MCP Status, Help). In coding mode, file tree appears alongside session history.
- **Main panel**: Active view — conversation, settings, token dashboard, or MCP status

### Chat Mode

- Session History in sidebar, newest first. Click to load. Active highlighted.
- Message area: scrollable thread. Assistant left-aligned with avatar. User right-aligned.
- Input bar: pinned bottom. "Message Heimdall" placeholder. Multi-Model and Multi-Send toggle pills. Send button.

### Coding Mode

- Session History + file tree in sidebar.
- Project header with folder name, path, "Change folder" button.
- Autonomy mode selector in conversation header.
- Plan approval panel inline. Action log collapsible. Kill button for run_command.
- Bypass warning banner when active.

### Settings View ("Protocol Configuration")

- API keys with masked fields and reveal toggle.
- Model Shortlist with toggle chips. Add/reorder/delete.
- Default model and synthesis model selectors.
- Global system prompt textarea with token counter.
- Coding system prompt textarea.
- Save / Discard buttons.

### Token Dashboard ("Token Diagnostics")

- Summary cards: Current Session, Daily, Weekly, Monthly.
- Bar chart: traffic distribution over time.
- Model breakdown table: model, input, output, total, cost.
- Auto-refresh every 60s.

### MCP Status View

- Server list with status badges, toggles, delete.
- Add Server form (SSE or stdio).
- Per-conversation override popover via conversation header icon.

### Setup Wizard

- Blocking modal on first launch. One input per step. No validation. Dismisses on completion.

---

## 6. Constraints

| Constraint | Detail |
|---|---|
| Platform | Windows only. Single-user local desktop app. |
| Runtime | Tauri 2.0. No Electron, no Python sidecar. |
| API routing | All LLM calls through OpenRouter. No direct provider APIs, no local models. |
| Credential storage | `tauri-plugin-store` only. Never in Supabase. |
| File system sandboxing | Rust path validation is the authoritative boundary. No JS-layer checks relied upon. |
| Embedding model | `text-embedding-3-small`, 1536 dimensions, OpenAI API. No substitution. |
| Non-blocking embeddings | Never block conversation flow. Fire-and-forget after save. |
| Design system | Bifrost Aurora. Stitch mockups are primary visual reference. Space Grotesk, dark theme (#0a0e14 base), no 1px borders, glassmorphism for floating elements. |
| No authentication | No login, no multi-user, no Supabase RLS. |

---

## 7. Edge Cases and Error Handling

### API Calls (OpenRouter)

| Scenario | Behavior |
|---|---|
| Network or HTTP error | Error bubble in chat. Incomplete message not saved. `isLoading` false. |
| Stream interruption | Discard partial message. Error bubble. Not saved. |
| JSON parse error on SSE chunk | Treat as stream error. Discard, error bubble. |
| Rate limit (429) | Error bubble with message. No auto-retry. |

### Embedding (OpenAI)

| Scenario | Behavior |
|---|---|
| API error or invalid key | Log to console. Save message without embedding. No user-facing error. |

### MCP Servers

| Scenario | Behavior |
|---|---|
| Server crash mid-conversation | Error string to model as tool_result. Badge → Error. Toast to user. |
| Tool call timeout | Same — error to model, badge update, toast. |
| Connection failure on launch | Badge → Error. No startup block. |
| SSE disconnect | Badge → Disconnected. In-flight tool call returns error to model. |

### Coding Mode — File System

| Scenario | Behavior |
|---|---|
| Path outside working directory | Error string to model. Never throws. |
| File not found | Error string to model. |
| `create_file` on existing file | Error string to model. |
| Permission denied | OS error string to model. |
| `run_command` hangs | Kill button visible. Kill returns `"Command terminated by user after {N}s"`. |
| 50 iteration limit | Warning banner. Loop paused. |
| Tool before plan approved | `"You must call submit_plan and receive approval before calling any other tool."` Not executed. |
| Malformed tool call | Error string to model (`"Unknown tool"` or `"Invalid parameters"`). Loop continues. |
| Working directory deleted while active | File ops return OS errors to model. Toast to user. |

### Multi-Send

| Scenario | Behavior |
|---|---|
| Partial failure | Surviving calls continue. Synthesis runs on successes. Failed calls show error in their panel. |
| All calls fail | No synthesis. Error displayed. |
| Synthesis call fails | Error in synthesis area. Raw responses still viewable. |
| Combined responses exceed synthesis model context | Truncate each response to fit, oldest runs first. |

### Supabase

| Scenario | Behavior |
|---|---|
| Unreachable on launch | Degrade to local-only mode. Toast: database unreachable. Conversations work in memory. |
| Write fails mid-conversation | Log error. Toast: "Failed to save message." Conversation continues. |
| Conversation messages missing | Show empty conversation with title. No error. |

### Local Storage

| Scenario | Behavior |
|---|---|
| `tauri-plugin-store` write fails | Toast: "Failed to save settings locally." No crash. |

### Pricing

| Scenario | Behavior |
|---|---|
| OpenRouter unreachable on launch | Use cached pricing. No cache = cost shows "N/A". |

### General

| Scenario | Behavior |
|---|---|
| Rapid conversation switching | Only final conversation loads. In-flight fetches for skipped ones cancelled/ignored. |
| Two coding sessions on same directory | Both operate. No locking. User responsible for conflicts. |

---

## 8. Out of Scope

- User authentication (no login, no multi-user, no RLS)
- Conversation deletion or history clearing
- Mobile or web versions
- Local model support (no Ollama, no llama.cpp)
- Model list fetching for shortlist (OpenRouter models endpoint is pricing-only)
- Automatic model recommendation
- Analytics or telemetry beyond token dashboard
- Conversation export (PDF, Markdown, etc.)
- Plugin system beyond MCP
- Voice input/output
- Image generation or vision inputs
- In-app file editing (file tree is read-only navigation; model edits via tools)
- Supabase RLS or security policies
- Light mode

---

## 9. Acceptance Criteria

### 1. Application Bootstrap & First-Launch Setup

| # | Criterion | Pass |
|---|---|---|
| 1.1 | App reads settings from `tauri-plugin-store` on launch without error | Settings loaded and available in Zustand |
| 1.2 | Missing keys trigger SetupWizard | If any of 4 keys missing/empty, blocking modal renders. App not interactive behind it. |
| 1.3 | SetupWizard completes | One input per step, no skip. On completion, all 4 values persisted and modal dismisses. |
| 1.4 | No key validation | Keys saved as-entered. No test API calls. |
| 1.5 | Supabase degraded mode | If Supabase unreachable, app works in local-only mode with toast warning. |
| 1.6 | MCP auto-connect | Enabled servers attempt connection. Failures set Error badge without blocking. |
| 1.7 | Pricing fetch | Model pricing fetched and cached. Failure uses last cache or shows "N/A". |

### 2. Navigation & Conversation Management

| # | Criterion | Pass |
|---|---|---|
| 2.1 | Mode toggle works | CHAT/CODING switch changes mode. Active conversation stays in memory. |
| 2.2 | Session History loads | Sidebar shows conversations newest first. Click loads in main panel. Active highlighted. |
| 2.3 | New Chat | Creates blank conversation, makes it active. |
| 2.4 | New Coding Session | Opens folder picker. Folder selected → session created. Cancel → nothing created. |
| 2.5 | Background continuity | Switching away from in-flight conversation doesn't cancel it. Switching back shows progress. |
| 2.6 | Default title | "New Chat" or "New Coding Session" before first message. |
| 2.7 | Auto title | After first message, title = first 40 chars + `…` if truncated. |
| 2.8 | Rename | Double-click in sidebar → inline input. Saved on blur/Enter. |
| 2.9 | Coding sidebar | Both session history and file tree visible simultaneously. |
| 2.10 | Settings view | Full-page. All fields editable. Save persists. Discard reverts. |
| 2.11 | Token Dashboard | Full-page view renders from sidebar nav. |
| 2.12 | MCP Status | Full-page view renders from sidebar nav. |
| 2.13 | Lazy loading | Messages fetched only when conversation becomes active. |
| 2.14 | Rapid switching | Only final conversation fully loads. Skipped fetches ignored. |

### 3. Standard Chat

| # | Criterion | Pass |
|---|---|---|
| 3.1 | User messages styled | Right-aligned or distinct per Stitch mockup. |
| 3.2 | Assistant messages styled | Left-aligned with avatar. Full Markdown rendered. |
| 3.3 | Code block copy | Copy button copies raw code to clipboard. |
| 3.4 | Input keys | Enter sends. Shift+Enter newline. |
| 3.5 | Optimistic append | User message appears immediately before API response. |
| 3.6 | Conversation creation | First message creates `conversations` row in Supabase. |
| 3.7 | Message persistence | User and assistant messages saved to Supabase. |
| 3.8 | Async embedding | Embedding fires after save. Does not block conversation. |
| 3.9 | Streaming display | Tokens render incrementally in assistant bubble. |
| 3.10 | Token event | Token event row written with correct fields. Session store updated. |
| 3.11 | Context inclusion | User, standard assistant, synthesis, tool_use/tool_result included. |
| 3.12 | Context exclusion | `excluded_from_context = true` messages not sent to API. |
| 3.13 | System prompt | Non-empty → prepended to chat calls. Empty → omitted. Not applied to coding. |
| 3.14 | API error | Error bubble shown. Incomplete message not saved. isLoading false. |
| 3.15 | Embedding error | Logged. Message saved without embedding. No user error. |

### 4. Multi-Send System

| # | Criterion | Pass |
|---|---|---|
| 4.1 | Toggle pills | Multi-Model and Multi-Send toggle independently. Both can be active. |
| 4.2 | Model checkboxes | Shows shortlist models. Current pre-checked. At least one required. |
| 4.3 | Run count | Default 3, minimum 1. |
| 4.4 | Cost warning | Shown when total calls > 5. Cancel aborts send. |
| 4.5 | Parallel dispatch | All calls launch simultaneously. Each streams to own panel. |
| 4.6 | Collapsible panels | Labeled `{model} — Run {n}`. Collapsed by default. Expandable. |
| 4.7 | call_type | `multi_model`, `multi_run`, or `combined` assigned correctly. |
| 4.8 | Synthesis triggers | Fires after all parallel calls complete. Uses synthesis model + hardcoded prompt. |
| 4.9 | Synthesis display | At top with distinct styling per mockup. |
| 4.10 | Synthesis persistence | Saved with `role = 'synthesis'`, `excluded_from_context = false`. |
| 4.11 | Raw exclusion | Parallel responses saved with `excluded_from_context = true`. |
| 4.12 | Partial failure | Synthesis runs on successes. Failed calls show error in panel. |
| 4.13 | Total failure | No synthesis. Error displayed. |
| 4.14 | Token events | One per API call + one for synthesis. |

### 5. Coding Mode

| # | Criterion | Pass |
|---|---|---|
| 5.1 | Folder picker | Opens on new session. Path stored. Shown in header. |
| 5.2 | Change folder | Button opens picker. Updates working directory. |
| 5.3 | Coding system prompt | User-editable. Default template shipped. `{workingDirectory}` replaced at runtime. Global prompt not applied. |
| 5.4 | Tools available | Model receives all 6 file tools. |
| 5.5 | Path validation | Rust canonicalize + starts_with. Outside paths return error. No throw. |
| 5.6 | read_file | Returns contents. Error if not found. |
| 5.7 | write_file | Overwrites or creates. Success confirmation. |
| 5.8 | create_file | Creates. Error if exists. |
| 5.9 | delete_file | Deletes. Error if not found. |
| 5.10 | list_directory | Returns contents. `"."` = root. |
| 5.11 | run_command | Executes. Returns stdout/stderr/exit code formatted. |
| 5.12 | Kill button | Visible during run_command. Kill returns termination message to model. |
| 5.13 | Plan — submit_plan | Injected in plan mode. Required first. Renders approval panel. |
| 5.14 | Plan — approve | Returns approval message. Mode becomes confirm_destructive. |
| 5.15 | Plan — reject | Text input for feedback. Returns rejection + feedback to model. |
| 5.16 | Plan — premature tool | Error returned. Tool not executed. |
| 5.17 | Confirm All | Every tool shows dialog. |
| 5.18 | Confirm Destructive | Only destructive ops + run_command show dialog. |
| 5.19 | Autonomous | All silent except run_command. All logged. |
| 5.20 | Bypass | All silent. Red banner. All logged. |
| 5.21 | Agentic loop | Runs until no tool_use. |
| 5.22 | Iteration limit | Warning at 50. Loop paused. |
| 5.23 | Sequential tools | Multiple tool_use blocks in one response processed sequentially. |
| 5.24 | File tree | Shows working directory. Visible with session history. |
| 5.25 | Malformed tool | Error to model. Loop continues. |

### 6. Token Tracking & Cost

| # | Criterion | Pass |
|---|---|---|
| 6.1 | Token events | Written after every API call with correct fields. |
| 6.2 | Session store | In-memory totals increment. Reset on launch. |
| 6.3 | Summary cards | 5 time windows displayed with input/output/total. |
| 6.4 | Model breakdown | Per-model table with tokens and cost. |
| 6.5 | Cost calculation | Uses OpenRouter pricing data. Formula correct. |
| 6.6 | Cost fallback | "N/A" when pricing unavailable. |
| 6.7 | Traffic chart | Bar chart renders. |
| 6.8 | Auto-refresh | Refreshes on open + every 60s. |

### 7. MCP Integration

| # | Criterion | Pass |
|---|---|---|
| 7.1 | SSE connects | SSE server connects via SDK. |
| 7.2 | stdio connects | stdio server spawned via Rust. Messages bridge to frontend. |
| 7.3 | Manager UI | List, add, toggle, delete all work. |
| 7.4 | Status badges | Real-time Connected/Disconnected/Error display. |
| 7.5 | Tool injection | MCP tools merged with native tools before API call. |
| 7.6 | Tool routing | MCP tool calls routed to correct server. Result returned. |
| 7.7 | Per-conversation overrides | Popover toggles work. Overrides respected in tool injection. |
| 7.8 | Error — crash | Error to model. Badge → Error. Toast to user. |
| 7.9 | Error — launch | Badge → Error. Startup not blocked. |
| 7.10 | Enable/disable | Toggle triggers immediate connect/disconnect. |

### 8. Vector Search

| # | Criterion | Pass |
|---|---|---|
| 8.1 | Tool available | `search_past_conversations` in chat mode only. |
| 8.2 | No auto-trigger | Only fires on explicit model tool call. |
| 8.3 | Search executes | Embed → RPC → formatted results returned to model. |
| 8.4 | Count parameter | Optional count parameter works. Default 5. |
| 8.5 | Iterative search | Model can call multiple times with different queries. |
| 8.6 | Embedding scope | Only user + standard/synthesis assistant messages embedded. |
| 8.7 | Non-blocking | Embedding doesn't block conversation. |

### 9. Model Selection & Settings

| # | Criterion | Pass |
|---|---|---|
| 9.1 | Shortlist management | Add, reorder, delete models in Settings. |
| 9.2 | No list fetch | Shortlist is manual. Models endpoint for pricing only. |
| 9.3 | Default model | User-configurable. New conversations use it. |
| 9.4 | Synthesis model | User-configurable. Used for synthesis calls. |
| 9.5 | Conversation model selector | Dropdown from shortlist. Changes immediately. |
| 9.6 | Global system prompt | Editable. Applied to chat. Not to coding. |
| 9.7 | Coding system prompt | Editable. `{workingDirectory}` injected. Default shipped. |
| 9.8 | API keys | All 4 editable anytime. Stored locally only. |

### 10. Design & Visual Fidelity

| # | Criterion | Pass |
|---|---|---|
| 10.1 | Stitch fidelity | UI matches Stitch mockups — layout, spacing, color, typography. |
| 10.2 | Bifrost Aurora | Design tokens from DESIGN.md applied. No 1px borders. Glassmorphism. Tonal layering. |
| 10.3 | Dark theme only | Entire app dark. No light mode. |

---

## 10. Guard Rails

### Must Not Do

- **Do not implement automatic vector search injection.** Only when model calls `search_past_conversations`.
- **Do not embed every message type.** Only user + standard/synthesis assistant messages.
- **Do not include raw parallel responses in context.** `excluded_from_context = true` = display only.
- **Do not apply global system prompt to coding mode.** Coding uses its own prompt.
- **Do not allow `run_command` without confirmation in autonomous mode.** Only bypass skips confirmation for run_command.
- **Do not let file ops proceed if path validation fails.** Return error to model. Never throw.
- **Do not fetch OpenRouter model list for shortlist.** Pricing fetch only.
- **Do not store API keys in Supabase.** `tauri-plugin-store` only.
- **Do not block on embedding generation.** Fire-and-forget.
- **Do not allow coding mode file access outside working directory.** Rust validation is authoritative.
- **Do not modify the synthesis prompt.** Hardcoded as specified.
- **Do not add automatic behaviors not specified here.** If ambiguous, flag and stop.
