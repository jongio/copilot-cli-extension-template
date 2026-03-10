# Copilot CLI Extension Spec & Template

A complete reference and ready-to-use template for building GitHub Copilot CLI extensions with `@github/copilot-sdk`.

## What's here

```
├── SPEC.md          ← Full specification: architecture, API reference, constraints, patterns
├── AGENTS.md        ← Instructions for coding agents building extensions
├── template/
│   ├── extension.mjs   ← Copy this, fill in your tools/hooks, reload
│   └── README.md        ← How to use the template
```

## Prerequisites

Extensions are an **experimental feature**. Enable experimental mode in the Copilot CLI first:

```bash
copilot --experimental
# or type /experimental inside a running session (persists across launches)
```

## Quick start (for coding agents)

1. Copy `template/` to `.github/extensions/<name>/` in the target repo
2. Edit `extension.mjs` — add tools, hooks, and events based on the user's request
3. Reload with `extensions_reload()`
4. Verify with `extensions_manage({ operation: "inspect", name: "<name>" })`

## Quick start (for humans)

1. Read `SPEC.md` for the full API reference
2. Copy `template/extension.mjs` to `.github/extensions/my-ext/extension.mjs`
3. Edit to add your tools and hooks
4. Run `/clear` in the Copilot CLI or restart to load your extension

## License

[MIT](LICENSE) © 2026 Jon Gallant (jongio)
