# Node.js Wrapper Patterns

Use this reference when implementing a Node.js application that calls Codex CLI.

## Minimal One-Shot Call

```js
import { spawn } from "node:child_process";

export function runCodex(prompt, options = {}) {
  const args = [
    "exec",
    "--json",
    "--skip-git-repo-check",
    ...(options.cwd ? ["-C", options.cwd] : []),
    prompt,
  ];

  return new Promise((resolve, reject) => {
    const child = spawn("codex", args, {
      cwd: options.cwd || process.cwd(),
      windowsHide: true,
      stdio: ["ignore", "pipe", "pipe"],
    });

    let stdout = "";
    let stderr = "";
    child.stdout.setEncoding("utf8");
    child.stderr.setEncoding("utf8");
    child.stdout.on("data", chunk => { stdout += chunk; });
    child.stderr.on("data", chunk => { stderr += chunk; });
    child.on("error", reject);
    child.on("close", code => {
      const events = parseJsonl(stdout);
      const errorEvent = events.find(e => e.type === "error" || e.type === "turn.failed");
      if (code !== 0 || errorEvent) {
        reject(new Error(`codex failed with code ${code}: ${stderr || JSON.stringify(errorEvent)}`));
        return;
      }
      resolve({
        threadId: findThreadId(events),
        answer: findLastAgentMessage(events),
        events,
        stderr,
      });
    });
  });
}

function parseJsonl(text) {
  return text
    .split(/\r?\n/)
    .filter(Boolean)
    .map(line => JSON.parse(line));
}

function findThreadId(events) {
  const event = events.find(e => e.type === "thread.started");
  return event?.thread_id || event?.threadId || event?.thread?.id || null;
}

function findLastAgentMessage(events) {
  const messages = [];
  for (const event of events) {
    if (event.type !== "item.completed") continue;
    const item = event.item || event;
    if (item.type === "agent_message" && typeof item.text === "string") {
      messages.push(item.text);
    }
    if (item.item_type === "agent_message" && typeof item.text === "string") {
      messages.push(item.text);
    }
  }
  return messages.at(-1) || "";
}
```

## Resume Call

```js
export function resumeCodex(threadId, prompt, options = {}) {
  const args = [
    "exec",
    "--json",
    "--skip-git-repo-check",
    ...(options.cwd ? ["-C", options.cwd] : []),
    "resume",
    threadId,
    prompt,
  ];
  // Spawn and parse using the same process handling as runCodex().
}
```

## Streaming Parser

Use a streaming parser for servers so callers can receive progress.

```js
function attachJsonlParser(stream, onEvent) {
  let buffer = "";
  stream.setEncoding("utf8");
  stream.on("data", chunk => {
    buffer += chunk;
    let index;
    while ((index = buffer.indexOf("\n")) >= 0) {
      const line = buffer.slice(0, index).trim();
      buffer = buffer.slice(index + 1);
      if (line) onEvent(JSON.parse(line));
    }
  });
  stream.on("end", () => {
    const line = buffer.trim();
    if (line) onEvent(JSON.parse(line));
  });
}
```

## Practical Test Cases

Test one-shot arithmetic:

```js
const result = await runCodex("what is 49+2");
if (!result.answer.includes("51")) throw new Error("unexpected answer");
```

Test conversation memory:

```js
const first = await runCodex("내이름은 백인규야");
const second = await resumeCodex(first.threadId, "내이름이 뭐라고?");
if (!second.answer.includes("백인규")) throw new Error("resume failed");
```

## Process Safety

- Use `spawn(command, args)` instead of `exec(commandString)`.
- Do not interpolate untrusted prompt text into a shell command string.
- Set a timeout and kill the child process if the app has request deadlines.
- Limit concurrent Codex child processes according to the host machine and account limits.
- Persist raw JSONL logs per request when diagnosing failures.
