# Backend Design Guidance

Use this reference when building a service or application that uses Codex CLI as its backend.

## Recommended Architecture

Expose your application API over Codex sessions rather than raw child processes.

Suggested server-side objects:

```text
CodexSession {
  id: app session id
  threadId: Codex thread id
  cwd: workspace path
  model/profile/options
  createdAt
  lastUsedAt
  ownerUserId
}

CodexRun {
  id: app run id
  sessionId
  prompt
  status: queued | running | completed | failed | cancelled
  startedAt
  completedAt
  exitCode
  finalAnswer
  jsonlLogPath
  stderrLogPath
}
```

## Request Flow

1. Validate user input and workspace access.
2. Create or load a `CodexSession`.
3. Build an argument array for `codex exec --json`.
4. Spawn the process with explicit `cwd`.
5. Stream JSONL events into logs and optional client progress updates.
6. Capture `thread.started.thread_id` for new sessions.
7. Mark success only after `turn.completed` and exit code 0.
8. Store the final assistant message.

## Multi-Turn Flow

Use `codex exec resume <thread_id> <prompt>` for follow-up turns. Ensure the same user owns the session and that the workspace still exists.

Avoid `--ephemeral` for multi-turn sessions.

## Concurrency

Codex CLI runs are stateful and can execute tools. Keep concurrency conservative:

- One active turn per Codex thread.
- Queue additional prompts for the same thread.
- Run different threads concurrently only if workspaces and account limits allow it.
- Use process-level timeouts and cancellation.

## Workspace and Sandbox

Always choose a workspace intentionally:

```bash
codex exec --json -C <workspace> ...
```

For user-submitted projects, prefer `workspace-write` or `read-only` sandbox modes. Use `danger-full-access` only for trusted local automation.

Do not pass `--dangerously-bypass-approvals-and-sandbox` from a web-facing application unless another sandbox layer already isolates the process.

## Output Handling

For human-facing apps, display the final agent message and optionally progress events.

For machine-facing apps, use `--output-schema` and validate the returned JSON again in your application. Model-constrained output is helpful but should not replace server-side validation.

## Error Handling

Treat these as failures:

- Child process spawn error.
- Non-zero exit code.
- JSONL parse error.
- JSONL event `error`.
- JSONL event `turn.failed`.
- Timeout or manual cancellation.

Preserve stderr and raw JSONL logs. They are the best source for diagnosing prompt, auth, sandbox, or workspace failures.

## Security Checklist

- Keep thread ids private to the owner.
- Do not let users choose arbitrary `cwd` paths.
- Sanitize uploaded files and place them under controlled workspaces.
- Avoid shell command string construction in wrapper code.
- Bound prompt size, output size, runtime, and concurrency.
- Audit any use of `--add-dir`, `danger-full-access`, or bypass flags.
- Separate tenants by workspace and session metadata.

## When to Use Other Codex Interfaces

- Use `codex mcp-server` if another MCP client should call Codex as a tool.
- Use `codex app-server` or `remote-control` only when intentionally integrating with Codex app protocols.
- Use `codex review` or `codex exec review` for code review products.
- Use interactive `codex [PROMPT]` only for human TUI usage, not backend automation.
