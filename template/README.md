# Extension Template

This is a ready-to-copy template for building Copilot CLI extensions.

## Usage

### For coding agents

1. Copy this entire `template/` folder to the target location:
   ```
   .github/extensions/<your-extension-name>/
   ```

2. The only file that matters is `extension.mjs` — edit it to implement the user's requirements.

3. The file has all patterns (tools, hooks, events) commented out with full documentation. Uncomment and fill in what you need, delete what you don't.

4. After editing, reload and verify:
   ```
   extensions_reload()
   extensions_manage({ operation: "inspect", name: "<your-extension-name>" })
   ```

### For humans

1. Copy `extension.mjs` to `.github/extensions/my-ext/extension.mjs` in your repo
2. Edit to add your tools and hooks
3. Run `/clear` in the Copilot CLI to reload extensions
4. Your tools will be available to the agent immediately

## What's in extension.mjs

The template includes commented scaffolding for:

| Section | What it does |
|---|---|
| **Tools** | Custom functions the agent can call (API calls, shell commands, data processing) |
| **Hooks** | Intercept prompts, tool calls, results, session lifecycle, and errors |
| **Events** | React to agent messages, tool executions, user messages, session state |
| **Session** | Send messages, log to timeline, subscribe to events |

## Quick checklist

- [ ] Experimental mode is enabled (`copilot --experimental` or `/experimental` slash command)
- [ ] File is named `extension.mjs` (not `.js`, `.ts`, or anything else)
- [ ] Uses `import` syntax (ES modules)
- [ ] Calls `joinSession()` with `onPermissionRequest`
- [ ] Tool names are unique (won't collide with other extensions)
- [ ] No `console.log()` anywhere (use `session.log()`)
- [ ] All handlers wrapped in `try/catch`
- [ ] `@github/copilot-sdk` is NOT installed via npm (auto-provided)
