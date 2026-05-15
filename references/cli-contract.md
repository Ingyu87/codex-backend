# Codex CLI Backend Contract

Use this reference when implementing against the installed Codex CLI.

## Primary Interface

Use `codex exec` for non-interactive backend calls. It runs one prompt, waits for the turn to finish, prints the result, and exits.

Command shapes:

```bash
codex exec [OPTIONS] [PROMPT]
codex exec [OPTIONS] resume [SESSION_ID] [PROMPT]
codex exec [OPTIONS] review [OPTIONS] [PROMPT]
```

Prefer:

```bash
codex exec --json -C <workspace> --skip-git-repo-check "prompt"
```

Only include `--skip-git-repo-check` when the chosen working directory is intentionally not a Git repository.

## Important Options

| Option | Backend use |
|---|---|
| `--json` | Emit JSONL events on stdout. Best for apps. |
| `-C, --cd <DIR>` | Set working directory explicitly. |
| `--skip-git-repo-check` | Allow running outside Git repositories. |
| `--output-schema <FILE>` | Force final response to match a JSON Schema. |
| `-o, --output-last-message <FILE>` | Store final assistant message in a file. |
| `--ephemeral` | Avoid persisting session files. Do not use if resume is needed. |
| `--ignore-user-config` | Avoid local config influence when the app supplies all config. |
| `-m, --model <MODEL>` | Select model explicitly. |
| `-p, --profile <PROFILE>` | Use a named Codex config profile. |
| `-s, --sandbox <MODE>` | Select sandbox: `read-only`, `workspace-write`, `danger-full-access`. |

Avoid `--dangerously-bypass-approvals-and-sandbox` unless the app is already running Codex inside a separate trusted sandbox.

## Prompt Input

Use positional prompt arguments for simple calls:

```bash
codex exec --json "summarize this project"
```

Use stdin for large prompts or documents:

```bash
codex exec --json - < prompt.txt
```

If both a prompt argument and stdin are supplied, Codex appends stdin inside a `<stdin>...</stdin>` block after the prompt. This can be useful for “instruction + large data” patterns.

## JSONL Events

With `--json`, stdout is newline-delimited JSON. Parse one line at a time.

Important event types:

| Event | Meaning |
|---|---|
| `thread.started` | New or resumed thread metadata. Capture `thread_id`. |
| `turn.started` | A turn began. |
| `item.started` | A work item began. |
| `item.updated` | A work item streamed an update. |
| `item.completed` | A work item completed. |
| `turn.completed` | The turn finished successfully. |
| `turn.failed` | The turn failed. Treat as application error. |
| `error` | CLI or backend error. Treat as application error. |

Common item types include `agent_message`, `reasoning`, `command_execution`, `file_change`, `mcp_tool_call`, `collab_tool_call`, `web_search`, `todo_list`, and `error`.

For the final answer, collect completed `agent_message` items and use the last one. Also keep the full JSONL event log for debugging.

## Conversation Continuity

First turn:

```bash
codex exec --json --skip-git-repo-check "내이름은 백인규야"
```

Capture the `thread_id` from `thread.started`.

Second turn:

```bash
codex exec --json --skip-git-repo-check resume <thread_id> "내이름이 뭐라고?"
```

Do not use `--ephemeral` when the app needs resume.

## Structured Output

Use `--output-schema <FILE>` for app-facing responses that must be JSON. The schema is passed as a strict JSON Schema format to the model.

Example schema:

```json
{
  "type": "object",
  "properties": {
    "answer": { "type": "string" }
  },
  "required": ["answer"],
  "additionalProperties": false
}
```

Then call:

```bash
codex exec --json --output-schema answer.schema.json "what is 49+2"
```

## Exit Codes

Treat non-zero exit codes as failures. Also treat JSONL `turn.failed` and `error` events as failures even if the process exits normally.

## Internal Tools Context

The model may use internal Codex tools during a turn, such as command execution, file edits, MCP calls, web search, image generation, or plan updates. A backend app should not assume every prompt is pure text generation. Choose sandbox and working directory settings accordingly.
