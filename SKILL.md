---
name: codex-backend
description: Build applications, scripts, services, or automation that depend on the installed Codex CLI as a non-interactive backend. Use when Codex must design or implement a wrapper around `codex exec`, parse Codex JSONL events, continue conversations with `codex exec resume`, run prompt-based jobs from Node.js or another host language, expose Codex through an app backend, or choose safe CLI options for sandboxing, output schemas, session persistence, and error handling.
---

# Codex Backend

## Core Workflow

1. Treat the installed `codex` executable as the backend boundary. Prefer `codex exec` for one-shot non-interactive work and `codex exec resume` for multi-turn conversations.
2. Verify the local CLI surface before hard-coding behavior when the task depends on exact flags: run `codex --help`, `codex exec --help`, and, if resuming, `codex exec resume --help`.
3. Use `--json` for application integrations. Parse stdout as JSONL events and keep stderr for human diagnostics.
4. Capture `thread.started.thread_id` from JSONL when the application needs conversation continuity.
5. Resume with `codex exec --json resume <thread_id> <prompt>` for the next turn.
6. Use `--output-schema <file>` when the application needs machine-readable final answers.
7. Set `--skip-git-repo-check` only when intentionally running outside a Git repository.
8. Set `-C <dir>` to make the working directory explicit for repeatable backend behavior.
9. Keep approval and sandbox choices explicit. Do not use `--dangerously-bypass-approvals-and-sandbox` unless the caller is already inside a separate trusted sandbox.

## Reference Selection

- Read `references/cli-contract.md` when choosing commands, flags, stdin behavior, JSONL events, resume behavior, or output schema behavior.
- Read `references/node-wrapper.md` when implementing a Node.js backend wrapper or test script around `codex exec`.
- Read `references/backend-design.md` when designing a service/API around Codex CLI, including persistence, concurrency, timeouts, and security boundaries.

## Implementation Rules

- Spawn `codex` as a child process; do not shell-concatenate untrusted prompt text. Pass arguments as an array.
- Separate stdout and stderr. In `--json` mode, stdout is protocol data; stderr is progress/log text.
- Parse JSONL incrementally by line. Ignore empty lines, surface malformed lines as integration errors, and preserve raw event logs when debugging.
- Use the final `agent_message` from `item.completed` or the final message surfaced by the CLI as the user-facing answer. Prefer event parsing over scraping human text.
- Persist `{ threadId, cwd, model/profile/options used, createdAt, lastUsedAt }` if the app supports multi-turn sessions.
- Treat thread ids as sensitive session identifiers. Do not expose another user's thread id across tenants.
- Add integration tests that call the installed `codex` with a trivial prompt such as `what is 49+2`, then test resume with two turns.

## Common Command Shapes

```bash
codex exec --json --skip-git-repo-check "what is 49+2"
codex exec --json --skip-git-repo-check resume <thread_id> "continue"
codex exec --json -C <workspace> --output-schema schema.json "return structured data"
```

On Windows/PowerShell from Node.js, call `codex` or `codex.cmd` through `spawn()` with argument arrays. Avoid embedding the prompt into a single command string.
