# Heimdall — LLM Desktop Chat Client
## Design Document for Claude Code

> **Note:** "Heimdall" is a placeholder name. Rename throughout if the user provides a final name.

---

## 1. Project Overview

Heimdall is a desktop LLM chat application built with Tauri 2.0. It provides a Claude.ai-style interface that routes all LLM requests through OpenRouter, enabling access to any open-source or commercial model the user has API access to. The application is for single-user personal use on Windows.

The user interacts through a tabbed interface with two tab types: **Chat tabs** for general conversation and **Coding tabs** for agentic file system work. A dedicated **Token Dashboard** panel tracks API consumption across sessions, hours, days, weeks, and months.

A completed, working version allows the user to:
- Run multiple simultaneous conversations in tabs, all persisted to Supabase
- Send any query to multiple models simultaneously, or to the same model N times, and receive an auto-synthesized summary of all responses
- Open a Coding tab pointed at a local folder and have the model read, write, create, and delete files within that folder under configurable autonomy rules
- Connect MCP servers (both SSE and stdio transport) and have their tools injected into model API calls
- Ask the model to reference past conversations, which triggers a semantic vector search over all stored messages

---

## 2. Tech Stack

| Layer | Choice | Version / Notes |
|---|---|---|
| Desktop shell | Tauri | 2.0 |
| Frontend framework | React | 18, with TypeScript |
| Styling | Tailwind CSS | v3 |
| State management | Zustand | Latest stable |
| Database | Supabase | PostgreSQL + pgvector extension |
| Embeddings | OpenAI Embeddings API | `text-embedding-3-small`, 1536 dimensions |
| MCP client (SSE) | @modelcontextprotocol/sdk | TypeScript, latest stable |
| MCP client (stdio) | tauri-plugin-shell | Rust, spawns and manages stdio processes |
| LLM API | OpenRouter | OpenAI-compatible REST, `https://openrouter.ai/api/v1` |
| Local config storage | tauri-plugin-store | JSON file in Tauri app data directory |
| File system access | Tauri fs plugin | Rust-validated, sandboxed to working directory |

**There is no Python sidecar.** All API calls are made from the TypeScript frontend. All system-level operations (file I/O, process spawning) go through Tauri Rust commands.

---

## 3. Project Structure

```
heimdall/
├── src-tauri/
│   ├── src/
│   │   ├── main.rs                    # Tauri app entry point, plugin registration
│   │   ├── lib.rs                     # Command registration
│   │   └── commands/
│   │       ├── fs.rs                  # File system Tauri commands (read, write, create, delete, list, run_command)
│   │       └── mcp.rs                 # MCP stdio: spawn process, send message, kill process
│   ├── Cargo.toml
│   └── tauri.conf.json                # Permissions: fs, shell, dialog
├── src/
│   ├── main.tsx                       # React entry point
│   ├── App.tsx                        # Root layout: tab bar, active panel, sidebar
│   ├── components/
│   │   ├── layout/
│   │   │   ├── TabBar.tsx             # Tab strip with + button and close buttons
│   │   │   └── Sidebar.tsx            # Settings button, Token Dashboard button, MCP status
│   │   ├── chat/
│   │   │   ├── ChatTab.tsx            # Orchestrates a chat tab: message list + input
│   │   │   ├── MessageList.tsx        # Scrollable list of MessageBubble components
│   │   │   ├── MessageBubble.tsx      # Renders one message: markdown, code blocks, copy button
│   │   │   ├── MessageInput.tsx       # Textarea + send button + multi-send toggles
│   │   │   ├── MultiSendBar.tsx       # Model checkboxes + run count input (shown when multi-send active)
│   │   │   └── SynthesisPanel.tsx     # Synthesis result at top + collapsible raw response panels
│   │   ├── coding/
│   │   │   ├── CodingTab.tsx          # Orchestrates a coding tab
│   │   │   ├── AutonomyModeSelector.tsx  # Dropdown in tab header
│   │   │   ├── PlanApprovalPanel.tsx  # Shows submitted plan, Approve/Reject buttons
│   │   │   ├── ConfirmActionDialog.tsx   # Modal for per-action confirmation
│   │   │   └── ActionLog.tsx          # Collapsible log of tool calls in autonomous/bypass
│   │   ├── tokens/
│   │   │   └── TokenDashboard.tsx     # Full token usage panel
│   │   ├── mcp/
│   │   │   ├── MCPManager.tsx         # Add/remove/toggle MCP servers (Settings section)
│   │   │   └── MCPTabOverride.tsx     # Per-tab MCP toggle popover
│   │   ├── settings/
│   │   │   ├── SettingsPanel.tsx      # Global settings: API keys, system prompt, synthesis model
│   │   │   ├── ModelShortlist.tsx     # Add/remove/reorder shortlist entries
│   │   │   └── SetupWizard.tsx        # First-launch modal for API key entry
│   │   └── shared/
│   │       ├── ConfirmDialog.tsx      # Generic yes/no confirmation modal
│   │       └── MarkdownRenderer.tsx   # Shared markdown + code block renderer
│   ├── store/
│   │   ├── tabStore.ts                # Zustand: all tab state, active tab, in-memory message cache
│   │   ├── settingsStore.ts           # Zustand: mirrors tauri-plugin-store, loaded at startup
│   │   └── sessionStore.ts            # Zustand: in-memory token totals for current session
│   ├── services/
│   │   ├── openrouter.ts              # Streaming API calls, tool-use parsing
│   │   ├── openai.ts                  # Embedding generation only
│   │   ├── supabase.ts                # Supabase client, all DB queries and RPC calls
│   │   └── mcp/
│   │       ├── client.ts              # MCP tool aggregation, tool call routing
│   │       ├── sse.ts                 # SSE transport: connects via @modelcontextprotocol/sdk
│   │       └── stdio.ts               # stdio transport: wraps Tauri IPC calls to mcp.rs
│   ├── hooks/
│   │   ├── useChat.ts                 # Standard send: streaming, saving, embedding
│   │   ├── useMultiSend.ts            # Multi-model + multi-run orchestration and synthesis
│   │   ├── useAgentLoop.ts            # Coding tab agentic tool-use loop
│   │   └── useTokens.ts               # Token event write + session store update
│   └── types/
│       └── index.ts                   # All shared TypeScript interfaces and enums
├── package.json
└── README.md
```

---

## 4. Features & Modules

### 4.1 Application Bootstrap and First-Launch Setup

**On every launch:**
1. Load local settings from `tauri-plugin-store`
2. If any of the four required keys are missing or empty (`openrouterApiKey`, `openaiApiKey`, `supabaseUrl`, `supabaseAnonKey`), render `SetupWizard` as a blocking modal. The app cannot be used until all four are provided.
3. Initialize Supabase client with stored URL and anon key
4. Restore tab state from local store (see Section 4.2)
5. Connect all globally-enabled MCP servers (see Section 4.7)

**SetupWizard** is a step-by-step modal with one input per step. It must not allow the user to skip a step. On completion, write all four values to `tauri-plugin-store` and dismiss the modal.

---

### 4.2 Tab System

**Tab types:**
- `chat` — standard LLM conversation
- `coding` — agentic file system mode
- `tokens` — the token dashboard (singleton: only one can exist at a time)

**Tab state (Zustand `tabStore`):**

```typescript
interface Tab {
  id: string;                              // UUID, generated at creation
  type: 'chat' | 'coding' | 'tokens';
  title: string;                           // Editable. See title logic below.
  conversationId: string | null;           // null until first message is sent
  model: string;                           // OpenRouter model ID
  mcpOverrides: Record<string, boolean> | null; // null = use global config. Key = MCP server id, value = enabled
  autonomyMode?: AutonomyMode;             // coding tabs only
  workingDirectory?: string;               // coding tabs only, absolute path
  messages: UIMessage[];                   // in-memory cache, loaded from Supabase on first focus
  isLoading: boolean;                      // true while any API call is in flight for this tab
  multiSendActive: boolean;                // is multi-send bar visible
  selectedModels: string[];                // model IDs checked in multi-send bar
  runCount: number;                        // same-model run count (default 3)
}
```

**Tab title logic:**
- Default: "New Chat" or "New Coding Session"
- After the first user message is sent: update title to the first 40 characters of that message, truncated with `…` if longer
- User can rename any tab by double-clicking the title in the tab bar — renders an inline `<input>`, saved on blur or Enter

**Tab bar behavior:**
- `+` button opens a modal with two options: "Chat" and "Coding"
- Selecting Coding immediately opens a folder picker dialog (Tauri `open` dialog, `directory: true`)
- If the user cancels the folder picker, do not open the tab
- Closing a tab (× button) removes it from the tab bar. It does **not** delete the conversation from Supabase.
- The Token Dashboard is opened via a dedicated button in the sidebar, not the `+` menu. If the tokens tab already exists, activate it rather than creating a duplicate.
- Tabs are reorderable by drag-and-drop (use `@hello-pangea/dnd` or equivalent)

**Tab persistence across launches:**
- On any tab change (add, remove, reorder, model change, title change), write the serialized tab list to `tauri-plugin-store` (key: `tabs`). Do not write `messages` — those are in Supabase.
- On launch, restore tabs from the store. Set `messages: []` and `isLoading: false` for all restored tabs.
- Load messages for the **active tab only** on launch. Load messages for other tabs lazily on first focus.
- Message loading: fetch all messages for a `conversationId` from Supabase, ordered by `created_at` ascending. Load only messages where `excluded_from_context = false OR role = 'synthesis'` for display — see Section 4.5 for context inclusion logic.

---

### 4.3 Standard Chat Interface

**Layout:** Full-height panel. Message list fills available space with overflow scroll. Input bar is pinned to the bottom.

**Message rendering (`MessageBubble`):**
- User messages: right-aligned or distinctly styled
- Assistant messages: left-aligned, rendered as Markdown
- Markdown must support: headers, bold, italic, inline code, fenced code blocks with syntax highlighting, tables, blockquotes, ordered and unordered lists
- Fenced code blocks: show language label and a Copy button. Copy button copies raw code to clipboard.
- `MarkdownRenderer` is a shared component used in both chat and coding tabs

**Standard send flow:**

1. User types message, presses Send (or Shift+Enter for newline, Enter to send — make this consistent with Claude.ai behavior: Enter sends, Shift+Enter adds newline)
2. Append user message to `tab.messages` in Zustand immediately (optimistic)
3. If `tab.conversationId` is null: create a new `conversations` row in Supabase, set `tab.conversationId`
4. Save user message to Supabase `messages` table (see Section 5)
5. Asynchronously generate embedding for user message via OpenAI API, update the row's `embedding` column. Do not block on this.
6. Set `tab.isLoading = true`
7. Build the context array (see Context Array Rules below)
8. Get active MCP tools for this tab (see Section 4.7)
9. Add `search_past_conversations` tool to tool list for chat tabs (see Section 4.8)
10. Call OpenRouter API with streaming enabled
11. Render tokens as they arrive, appending to a streaming message bubble
12. On stream complete:
    - Save assistant message to Supabase
    - Asynchronously generate and store embedding
    - Write token event to Supabase and update `sessionStore`
    - Set `tab.isLoading = false`
13. If the model returns a `tool_use` block in its response: handle tool call (see Section 4.7 for MCP tools, Section 4.8 for `search_past_conversations`)

**Context Array Rules:**
When building the messages array for an OpenRouter API call, include messages from `tab.messages` where:
- `role` is `user` — always include
- `role` is `assistant` AND `call_type` is `standard` — include
- `role` is `synthesis` — include (synthesis is the canonical assistant response for multi-send turns)
- `role` is `assistant` AND `call_type` is `multi_model`, `multi_run`, or `combined` — **exclude** (these are raw parallel responses, context would be bloated)
- `role` is `tool_use` or `tool_result` — include (necessary for agentic loop continuity)

Synthesis messages are included in context as the assistant's canonical response. Raw parallel responses are stored in Supabase for display but are never fed back into the context window.

**Streaming implementation (`openrouter.ts`):**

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

- Use `fetch` with `stream: true` and `stream_options: { include_usage: true }`
- Parse SSE chunks: split on `\n\n`, parse `data:` lines as JSON
- `data: [DONE]` signals end of stream
- The final chunk before `[DONE]` contains `usage` — extract `prompt_tokens` (input) and `completion_tokens` (output)
- If the stream emits a chunk with `choices[0].delta.tool_calls`, buffer the tool call until the stream ends, then call `onToolUse`
- If any chunk results in a JSON parse error or HTTP error status, call `onError` and do not save the incomplete message

**Error handling:**
- Network error or OpenRouter error: show an error message bubble in the chat ("API error: {message}"). Do not save to Supabase.
- Embedding API error: log to console. Save message without embedding. Do not surface error to user.

---

### 4.4 Multi-Send System

Multi-send is activated per-query via controls in `MultiSendBar`. Both modes (multi-model and same-model multi-run) can be active simultaneously and their runs are combined into a single dispatch.

**UI controls in MessageInput:**
- Two toggle buttons: "Multi-Model" and "Multi-Run"
- Activating either shows `MultiSendBar` above the input
- `MultiSendBar` shows:
  - When Multi-Model active: checkboxes for each model in the user's shortlist. At least one must be checked. The current tab model is pre-checked.
  - When Multi-Run active: a number input labeled "Runs per model" with default 3, minimum 1, no maximum (user-defined)
  - Both can be active simultaneously

**Cost warning:**
Before dispatching any multi-send where `(selectedModels.length × runCount) > 5`:
- Show a `ConfirmDialog` with the message: `"This will make {N} API calls. Continue?"`
- Only proceed if confirmed

**Dispatch logic (`useMultiSend.ts`):**

1. Generate a UUID `runGroupId`
2. Save the user message to Supabase once (not per-run), with `run_group_id = runGroupId`
3. Build a list of all calls: `selectedModels × runCount`. Example: 3 models × 5 runs = 15 call descriptors `[{model: A, runIndex: 1}, {model: A, runIndex: 2}, ..., {model: C, runIndex: 5}]`
4. Dispatch all calls in parallel using `Promise.all`. Each call:
   - Streams independently
   - Renders into its own collapsible response panel (collapsed by default, labeled: `{modelDisplayName} — Run {n}`)
   - On complete: save message to Supabase with `call_type = combined | multi_model | multi_run` (use `combined` if both modes active, `multi_model` if only multi-model, `multi_run` if only same-model), `run_group_id`, `run_index`, `excluded_from_context = true`
5. After `Promise.all` resolves (all runs complete):
   - Call synthesis (see below)
6. Write one token event per API call to Supabase. Write one additional token event for the synthesis call with `call_type = 'synthesis'`

**Which `call_type` to use:**
- Only multi-model active (1+ different models, runCount = 1): `multi_model`
- Only multi-run active (1 model, runCount > 1): `multi_run`
- Both active (multiple models AND runCount > 1): `combined`

**Synthesis call:**

After all parallel runs complete, make a single non-streaming API call to the synthesis model (from settings, default `deepseek/deepseek-r1`).

Synthesis system prompt (do not modify this in implementation):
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

Synthesis user message (constructed dynamically):
```
Original question: "{userMessage}"

Responses:
---
[MODEL: {modelDisplayName}] [RUN {n}]:
{responseContent}
---
[repeat for all responses, in order: model A run 1, model A run 2, model B run 1, etc.]
```

Synthesis response is saved to Supabase with `role = 'synthesis'`, `run_group_id = runGroupId`, `excluded_from_context = false`.

**Display layout for multi-send results:**
- Synthesis panel at the top, always visible, styled with a distinct background (use a muted accent color that differs from both user and standard assistant message backgrounds)
- Below it: a row of collapsible panels, one per run, labeled `{modelDisplayName} — Run {n}`, collapsed by default
- User expands any raw response to read it in full

---

### 4.5 Coding Tab

The coding tab is a chat interface with three additions:
1. A hardcoded code agent system prompt
2. File system tools available to the model
3. An autonomy mode selector

**Setup:** On tab creation, a folder picker dialog is shown. The selected path is stored as `tab.workingDirectory`. This path is shown in the tab header. A "Change folder" button in the tab header allows changing it (opens the same dialog).

**Code agent system prompt (hardcoded, not user-editable, not overridden by global system prompt):**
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

Replace `{workingDirectory}` with the actual absolute path at runtime.

**Autonomy modes:**

```typescript
type AutonomyMode = 'plan' | 'confirm_all' | 'confirm_destructive' | 'autonomous' | 'bypass';
```

| Mode | Label in UI | Behavior |
|---|---|---|
| `plan` | Planning | `submit_plan` tool injected. Model must call it before any other tool. Plan shown in `PlanApprovalPanel`. No tools execute until approved. After approval, mode behaves as `confirm_destructive` for the rest of that agentic run. |
| `confirm_all` | Confirm All | Every tool call shows `ConfirmActionDialog` with tool name + parameters. User approves or rejects. |
| `confirm_destructive` | Confirm Destructive | `delete_file`, `write_file` (when overwriting existing file), and `run_command` show confirmation dialog. `read_file`, `create_file`, `list_directory` execute silently. |
| `autonomous` | Autonomous | All tools execute without confirmation, **except `run_command` which always requires confirmation**. All tool calls logged in `ActionLog`. |
| `bypass` | Full Bypass | All tools including `run_command` execute without confirmation. A persistent red warning banner shown at the top of the tab: `"⚠ BYPASS MODE — All actions execute without confirmation. This cannot be undone."` All tool calls logged in `ActionLog`. |

**`ConfirmActionDialog` content:**
```
Tool: {toolName}
Parameters:
{JSON.stringify(toolParameters, null, 2)}

Execute this action?
[Approve] [Reject]
```

If the user rejects a tool call, return an error as the tool result: `"Action rejected by user."` The model will receive this and can decide how to proceed (usually asking the user what to do instead).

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

When model calls `submit_plan`: halt the agentic loop, render `PlanApprovalPanel` showing `summary` and numbered `steps`. Show Approve and Reject buttons.
- Approve: return `"Plan approved. Proceed."` as tool result, continue agentic loop with mode now behaving as `confirm_destructive`
- Reject: show a text input for the user to type feedback. Return `"Plan rejected. User feedback: {feedback}"` as tool result. Model replans.

**If model calls any tool other than `submit_plan` while in `plan` mode and no plan has been approved yet:**
Return an error as the tool result: `"You must call submit_plan and receive approval before calling any other tool."` Do not execute the tool. Do not show a confirmation dialog.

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

**File system tool execution (Tauri Rust commands in `fs.rs`):**

All file operations validate paths before execution:
```rust
fn validate_path(working_dir: &str, relative_path: &str) -> Result<PathBuf, String> {
    let base = PathBuf::from(working_dir)
        .canonicalize()
        .map_err(|e| e.to_string())?;
    let target = base.join(relative_path)
        .canonicalize()
        .unwrap_or_else(|_| base.join(relative_path)); // allow non-existent for create
    if target.starts_with(&base) {
        Ok(target)
    } else {
        Err(format!("Path '{}' is outside the working directory. Access denied.", relative_path))
    }
}
```

If validation fails, return the error string as the tool result. Do not throw. The model receives the error and can respond.

`run_command` execution: use `tauri_plugin_shell` to run the command with the working directory set to `workingDirectory`. Capture stdout, stderr, and exit code. Return all three as a formatted string:
```
Exit code: {code}
stdout:
{stdout}
stderr:
{stderr}
```

**Agentic loop (`useAgentLoop.ts`):**

```
max_iterations = 50

loop:
  1. Make API call (streaming) with current conversation history + all tools
  2. If response contains no tool_use blocks: render response, end loop
  3. If response contains tool_use blocks:
     a. Save assistant message (with tool_use content) to Supabase
     b. For each tool_use block:
        - Apply autonomy mode logic (confirm / reject / auto-execute)
        - If approved: invoke Tauri command, get result
        - If rejected: result = "Action rejected by user."
        - Append tool_result to conversation
     c. Append tool_results to Supabase
     d. Increment iteration count
     e. If iteration count >= 50: show warning banner "Agent reached maximum iteration limit (50). The task has been paused." Stop loop.
     f. Otherwise: go to step 1

On loop end: set tab.isLoading = false
```

Multiple tool_use blocks in a single response must all be handled before the next API call. Process them sequentially.

---

### 4.6 Token Tracking

**Token events** are written to Supabase after every API call (standard, multi-send, synthesis) completes.

**Token event write:**
```typescript
await supabase.from('token_events').insert({
  conversation_id: tab.conversationId,
  model: modelId,
  input_tokens: usage.input_tokens,
  output_tokens: usage.output_tokens,
  call_type: callType,        // 'standard' | 'multi_model' | 'multi_run' | 'combined' | 'synthesis'
  run_group_id: runGroupId ?? null,
  created_at: new Date().toISOString()
});
```

**Session store (`sessionStore.ts`):** In-memory Zustand store.
```typescript
interface SessionState {
  inputTokens: number;
  outputTokens: number;
  addTokens: (input: number, output: number) => void;
  reset: () => void;
}
```
Reset on app launch. Updated immediately after every API call, before the Supabase write. This is the source of truth for the "Current Session" metric — no DB query needed.

**Token Dashboard queries (all run against `token_events` table):**

| Metric | Query filter |
|---|---|
| Current session | Zustand `sessionStore` (in-memory, no query) |
| Last 1 hour | `created_at > now() - interval '1 hour'` |
| Today | `created_at::date = current_date` |
| This week | `date_trunc('week', created_at) = date_trunc('week', now())` |
| This month | `date_trunc('month', created_at) = date_trunc('month', now())` |

Each metric displays: total input tokens, total output tokens, total tokens combined, and a per-model breakdown table (model name, input, output, total).

Dashboard refreshes its Supabase queries when opened and every 60 seconds while open.

---

### 4.7 MCP Integration

**Server types:**
- SSE: HTTP-based. Client connects from TypeScript using `@modelcontextprotocol/sdk`. Frontend-only, no Rust involvement.
- stdio: Local process. Rust spawns and manages the process. Messages bridge to frontend via Tauri events.

**MCP server config (stored in `tauri-plugin-store`, key: `mcpServers`):**
```typescript
interface MCPServerConfig {
  id: string;             // UUID
  name: string;           // Display name
  transport: 'sse' | 'stdio';
  url?: string;           // SSE only
  command?: string;       // stdio only (e.g. "npx", "python")
  args?: string[];        // stdio only
  env?: Record<string, string>;  // stdio only, merged with process env
  enabled: boolean;       // global enabled/disabled
}
```

**MCP Manager UI (in Settings):**
- List of configured servers, each showing: name, transport type, status badge (Connected / Disconnected / Error), enabled toggle, delete button
- "Add Server" form: Name (text), Transport (SSE/stdio radio), URL or Command+Args fields (shown based on transport), Environment Variables (key-value list)
- Toggling enabled/disabled triggers immediate connect/disconnect

**stdio bridge (`mcp.rs` Rust commands):**
```rust
// Spawn a stdio MCP server process
#[tauri::command]
async fn spawn_mcp_server(id: String, command: String, args: Vec<String>, env: HashMap<String, String>) -> Result<(), String>

// Send a JSON-RPC message to a running stdio server
#[tauri::command]
async fn send_mcp_message(id: String, message: String) -> Result<(), String>

// Kill a running stdio server process
#[tauri::command]
async fn stop_mcp_server(id: String) -> Result<(), String>
```

Rust emits a Tauri event `mcp-message-{id}` when a line is received on the process stdout. The TypeScript `stdio.ts` listens for this event to receive responses.

**Tool injection:**
Before each API call, `client.ts` queries all connected, enabled MCP servers for their tool lists, merges them with any native tools (file system tools for coding tabs, `search_past_conversations` for chat tabs), and passes the combined array as the `tools` parameter to OpenRouter.

MCP tool calls in model responses are identified by tool name and routed to the appropriate MCP client. The client sends the tool call to the server, awaits the result, and returns it as a `tool_result` message.

**Per-tab overrides:**
`tab.mcpOverrides` is a `Record<string, boolean>` mapping server ID to enabled/disabled for that tab. `null` means use global config. The override popover (accessible via an MCP icon in the tab header) shows all global servers with toggles — toggling one writes an entry to `tab.mcpOverrides`.

**Effective server list for a tab:**
```typescript
function getEffectiveServers(globalServers: MCPServerConfig[], overrides: Record<string, boolean> | null): MCPServerConfig[] {
  return globalServers.filter(server => {
    if (!server.enabled) return false;           // globally disabled = always off
    if (overrides === null) return true;          // no overrides = use global
    if (id in overrides) return overrides[id];   // override exists = use it
    return true;                                  // no override for this server = use global (enabled)
  });
}
```

---

### 4.8 Vector Search — Past Conversation Retrieval

**When it activates:** Only when the model decides to call the `search_past_conversations` tool. The model is responsible for detecting when the user is referencing past conversations. There is no automatic retrieval or injection. There are no heuristics or keyword triggers in the application code — the model's judgment is the sole trigger.

**Tool definition (injected in all chat tabs, not in coding tabs):**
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
      }
    },
    "required": ["query"]
  }
}
```

**Tool execution flow:**
1. Frontend receives `tool_use` block with `name: 'search_past_conversations'`
2. Frontend calls OpenAI embedding API: embed `toolCall.input.query` using `text-embedding-3-small`
3. Frontend calls Supabase RPC `search_messages(embedding, 5)` — returns top 5 results by cosine similarity
4. Each result includes: `id`, `conversation_id`, `content`, `role`, `created_at`, `similarity` (float 0-1)
5. For each result, fetch its conversation title from `conversations` table (can batch as a single `in` query)
6. Format results as tool result:
```
Found {n} relevant past messages:

[1] Conversation: "{conversationTitle}" ({date})
Similarity: {similarity * 100}%
Role: {role}
Content: {content}

[2] ...
```
7. Return formatted string as `tool_result` content
8. Model receives results and synthesizes with current conversation context

**Embedding generation (called from `openai.ts`):**
```typescript
async function generateEmbedding(text: string): Promise<number[]> {
  const response = await fetch('https://api.openai.com/v1/embeddings', {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${settings.openaiApiKey}`,
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      model: 'text-embedding-3-small',
      input: text
    })
  });
  const data = await response.json();
  return data.data[0].embedding;
}
```

**Which messages get embedded:** User messages and assistant messages with `call_type = 'standard'` or `role = 'synthesis'`. Not embedded: tool_use messages, tool_result messages, raw parallel responses (call_type = multi_model/multi_run/combined). Embedding happens asynchronously after save — do not block the conversation on it.

---

### 4.9 Model Selection and Shortlist

**Default model:** `deepseek/deepseek-r1` — applied to all new tabs.

**Model shortlist** is a user-managed ordered list stored in local settings:
```typescript
interface ModelEntry {
  id: string;           // OpenRouter model ID, e.g. "deepseek/deepseek-r1"
  displayName: string;  // e.g. "DeepSeek R1"
}
```

Default shortlist (pre-populated on first launch):
```json
[
  { "id": "deepseek/deepseek-r1", "displayName": "DeepSeek R1" }
]
```

**Model shortlist management UI (Settings → Models):**
- Ordered list of current shortlist entries (drag to reorder)
- Each entry: display name, model ID, delete button
- "Add Model" form: Display Name (text), Model ID (text — user types the OpenRouter model ID manually)
- No live OpenRouter API fetch for the model list. The user is responsible for knowing valid model IDs.

**Per-tab model selector:**
- Dropdown in the tab header populated from the shortlist
- Changing selection updates `tab.model` immediately
- Does not affect conversation history

**Synthesis model:** Separately configurable in Settings (same shortlist as source). Defaults to `deepseek/deepseek-r1`.

---

### 4.10 Global System Prompt

A single global system prompt is configured in Settings and prepended to every API call for chat tabs.

- Default value: empty string (if empty, do not include a system message in the API call)
- Coding tabs use the hardcoded code agent system prompt instead — the global system prompt is not applied to coding tabs
- Edited in Settings via a textarea

---

## 5. Data Models

### Supabase Schema

Run these migrations in order to set up the Supabase database:

```sql
-- Enable pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

-- Conversations table
CREATE TABLE conversations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL DEFAULT 'New Conversation',
  tab_type TEXT NOT NULL CHECK (tab_type IN ('chat', 'coding')),
  model TEXT NOT NULL,
  working_directory TEXT,                    -- coding tabs only
  autonomy_mode TEXT CHECK (autonomy_mode IN ('plan', 'confirm_all', 'confirm_destructive', 'autonomous', 'bypass')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Messages table
CREATE TABLE messages (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  conversation_id UUID NOT NULL REFERENCES conversations(id) ON DELETE CASCADE,
  role TEXT NOT NULL CHECK (role IN ('user', 'assistant', 'tool_use', 'tool_result', 'synthesis')),
  content TEXT NOT NULL,
  model TEXT,                                -- which model produced this message (null for user messages)
  embedding VECTOR(1536),                   -- OpenAI text-embedding-3-small, null until generated
  run_group_id UUID,                        -- links parallel runs and their synthesis together
  run_index INTEGER,                        -- which run number (1-based) within the run group
  call_type TEXT CHECK (call_type IN ('standard', 'multi_model', 'multi_run', 'combined', 'synthesis')),
  excluded_from_context BOOLEAN NOT NULL DEFAULT FALSE,  -- true for raw parallel responses
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Index for vector similarity search
CREATE INDEX ON messages USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);

-- Token events table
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

-- Index for time-range dashboard queries
CREATE INDEX idx_token_events_created_at ON token_events (created_at);

-- Vector similarity search RPC function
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

### Local Settings (tauri-plugin-store)

**Key: `settings`**
```typescript
interface AppSettings {
  openrouterApiKey: string;       // Required for all LLM calls
  openaiApiKey: string;           // Required for embeddings
  supabaseUrl: string;            // e.g. "https://xxxx.supabase.co"
  supabaseAnonKey: string;        // Supabase anon/public key
  defaultModel: string;           // OpenRouter model ID, default: "deepseek/deepseek-r1"
  synthesisModel: string;         // OpenRouter model ID, default: "deepseek/deepseek-r1"
  globalSystemPrompt: string;     // Applied to all chat tab API calls, default: ""
  modelShortlist: ModelEntry[];   // User's curated model list
}

interface ModelEntry {
  id: string;
  displayName: string;
}
```

**Key: `mcpServers`**
```typescript
MCPServerConfig[]   // See Section 4.7 for type definition
```

**Key: `tabs`**
```typescript
// Persisted tab state (excludes messages, isLoading, and other ephemeral fields)
interface PersistedTab {
  id: string;
  type: 'chat' | 'coding' | 'tokens';
  title: string;
  conversationId: string | null;
  model: string;
  mcpOverrides: Record<string, boolean> | null;
  autonomyMode?: AutonomyMode;
  workingDirectory?: string;
}
```

### Zustand Stores

**`tabStore.ts`**
```typescript
interface TabState {
  tabs: Tab[];
  activeTabId: string | null;
  addTab: (type: 'chat' | 'coding', workingDirectory?: string) => string; // returns new tab id
  closeTab: (id: string) => void;
  setActiveTab: (id: string) => void;
  updateTab: (id: string, updates: Partial<Tab>) => void;
  appendMessage: (tabId: string, message: UIMessage) => void;
  setMessages: (tabId: string, messages: UIMessage[]) => void;
}
```

**`sessionStore.ts`**
```typescript
interface SessionState {
  inputTokens: number;
  outputTokens: number;
  addTokens: (input: number, output: number) => void;
}
```

**`settingsStore.ts`**
```typescript
// Mirrors tauri-plugin-store settings in memory for fast reads
// Initialized on app launch by reading from tauri-plugin-store
// All writes go to both this store and tauri-plugin-store simultaneously
interface SettingsState {
  settings: AppSettings;
  mcpServers: MCPServerConfig[];
  updateSettings: (updates: Partial<AppSettings>) => Promise<void>;
  updateMcpServers: (servers: MCPServerConfig[]) => Promise<void>;
}
```

---

## 6. Guard Rails for Claude Code

### Must Not Do

- **Do not implement automatic vector search injection.** Past conversations are retrieved only when the model explicitly calls `search_past_conversations`. No heuristics, no keyword detection, no automatic injection into system prompts.
- **Do not embed every message type.** Only user messages and non-parallel assistant messages (`call_type = 'standard'` or `role = 'synthesis'`) get embeddings. Tool messages do not.
- **Do not include raw parallel responses in the context array.** Messages with `excluded_from_context = true` are displayed in the UI but never sent to the API in future turns.
- **Do not apply the global system prompt to coding tabs.** Coding tabs use the hardcoded code agent system prompt exclusively.
- **Do not allow `run_command` to execute without confirmation in `autonomous` mode.** In autonomous mode, `run_command` still shows a confirmation dialog. Only `bypass` mode skips confirmation for `run_command`.
- **Do not let file operations proceed if path validation fails.** Always return the error to the model as a tool result. Never throw or crash.
- **Do not fetch the OpenRouter model list.** The model shortlist is entirely user-managed. There is no live API call to populate it.
- **Do not store API keys in Supabase.** All credentials (OpenRouter key, OpenAI key, Supabase URL and anon key) live in `tauri-plugin-store` only.
- **Do not block on embedding generation.** Embeddings are fire-and-forget after message save. They must not delay the conversation flow.
- **Do not allow the coding tab to access files outside `workingDirectory`.** Rust path validation is the hard boundary. Do not add a second JavaScript-layer check and rely on it — the Rust check is authoritative.
- **Do not create duplicate Tokens tabs.** If a Tokens tab already exists, activate it. Do not create a second one.

### Out of Scope for This Build

- User authentication (this is a single-user local app — no login, no multi-user, no RLS on Supabase)
- Mobile or web versions
- Local model support (no Ollama, no llama.cpp — OpenRouter only)
- Automatic model usage detection or recommendation
- Any analytics, telemetry, or usage reporting
- Exporting conversations to PDF, Markdown, or any other format
- Plugin system beyond MCP
- Voice input or output
- Image generation or vision inputs

### Existing Codebase

This is a **greenfield project.** There is no existing codebase. Start from scratch using `create-tauri-app` with the React + TypeScript template.

---

## 7. Open Questions

There are no unresolved design questions. All decisions have been made by the user prior to this document. Claude Code must not make independent design decisions on any of the following — if any ambiguity arises during implementation, flag it and stop rather than resolving it independently:

- Any change to the synthesis prompt wording
- Any change to the autonomy mode behavior matrix
- Any change to which messages are embedded or included in context
- Whether to add any automatic behavior not explicitly specified here
- The embedding model or embedding API endpoint
