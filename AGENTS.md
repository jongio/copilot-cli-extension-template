# Building Copilot CLI Extensions

You are a coding agent tasked with building a Copilot CLI extension. Follow these instructions precisely.

## Prerequisites

Extensions require **experimental mode** to be enabled in the Copilot CLI. Before building or testing an extension, ensure the user has activated it:

- **Launch flag:** `copilot --experimental`
- **Slash command (persistent):** type `/experimental` inside a running session

Once enabled via the slash command, it persists across launches. Without experimental mode, extensions will not be discovered or loaded.

## Context

Read `SPEC.md` in this directory for the complete API reference.It covers:
- Architecture (JSON-RPC over stdio, forked child process)
- File structure and discovery rules
- Full SDK API: `joinSession()`, tools, hooks, session object, events
- Constraints and rules (critical — read these before writing code)
- Platform notes (Windows/macOS/Linux differences)
- Patterns and recipes for common use cases

## How to build an extension

### Step 1: Understand the request

Read the user's prompt carefully. Identify:
- **Tools needed** — What functions should the agent be able to call?
- **Hooks needed** — Should behavior be modified at prompt time? Before/after tool execution? On session start/end?
- **Events needed** — Should the extension react to assistant messages, tool completions, or other events?
- **External dependencies** — Does it need to call APIs, run shell commands, read/write files?

### Step 2: Create the extension

1. Copy the `template/` folder to the target location:
   - **Project-level**: `<git-root>/.github/extensions/<extension-name>/`
   - **User-level**: `~/.copilot/extensions/<extension-name>/`

   Alternatively, use the scaffold tool:
   ```
   extensions_manage({ operation: "scaffold", name: "<extension-name>" })
   ```

2. Edit `extension.mjs` based on the user's requirements. Use `SPEC.md` as your API reference.

### Step 3: Reload and verify

```
extensions_reload()
extensions_manage({ operation: "list" })
extensions_manage({ operation: "inspect", name: "<extension-name>" })
```

If the extension shows as "failed", check for:
- Syntax errors in the `.mjs` file
- Tool name collisions with other extensions
- Missing `onPermissionRequest` handler
- Use of `console.log()` (breaks JSON-RPC — use `session.log()` instead)

## Critical rules (do NOT violate)

1. **File must be named `extension.mjs`** — no other names or extensions work
2. **Never use `console.log()`** — stdout is the JSON-RPC transport. Use `session.log()`.
3. **Tool names must be globally unique** — check existing extensions before naming tools
4. **Don't call `session.send()` synchronously from `onUserPromptSubmitted`** — use `setTimeout(() => session.send(...), 0)`
5. **Don't `npm install @github/copilot-sdk`** — it's provided by the CLI runtime automatically
6. **Always wrap handler logic in try/catch** — unhandled errors crash the extension process
7. **Use ES module syntax** — `import`/`export`, not `require()`/`module.exports`

## Extension design guidelines

### Tools
- Give tools clear, descriptive `name` and `description` fields — the agent uses these to decide when to call them
- Use JSON Schema `parameters` to define expected arguments with descriptions
- Return structured results: success as strings, failures as `{ textResultForLlm, resultType: "failure" }`
- Keep tool names short but specific: `run_tests`, `check_coverage`, `deploy_preview`

### Hooks
- `onUserPromptSubmitted` — Best for: injecting team standards, modifying prompts, triggering side effects
- `onPreToolUse` — Best for: security guardrails, argument validation, permission overrides
- `onPostToolUse` — Best for: auto-linting, logging, enriching results with additional context
- `onSessionStart` — Best for: initial context injection, environment setup
- `onErrorOccurred` — Best for: retry logic, graceful degradation

### Events
- Use `session.on()` for passive observation (logging, analytics, clipboard)
- Correlate `tool.execution_start` and `tool.execution_complete` by `toolCallId`
- Use `session.idle` to detect when the agent has finished a turn

## Template usage

The `template/extension.mjs` file contains a complete skeleton with all tool, hook, and event patterns commented and ready to fill in. Start there and remove what you don't need.

## Testing your extension

1. Reload: `extensions_reload()`
2. Inspect: `extensions_manage({ operation: "inspect", name: "<name>" })`
3. Test tools: Ask the agent to use your custom tool by name or description
4. Test hooks: Perform the action that triggers the hook and verify the behavior
5. Check logs: Look for `session.log()` output in the CLI timeline
