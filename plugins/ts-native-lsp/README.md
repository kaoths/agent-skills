# ts-native-lsp

Claude Code only. Gives Claude Code's LSP tool (go to definition, find references, hover, and so on)
TypeScript/JavaScript support through TypeScript 7's built-in language server: `tsc --lsp --stdio`.

## Why

The official `typescript-lsp@claude-plugins-official` plugin runs `typescript-language-server`, which
needs `typescript/lib/tsserver.js`. TypeScript 7, the Go-native build, no longer ships that file, so
the official plugin fails with "Could not find a valid TypeScript installation". Claude Code only reads
language servers from plugins, so this plugin points it at `tsc --lsp` instead.

## Requirements

TypeScript 7 installed globally, so the `tsc` first on your PATH is 7.x:

```bash
npm install -g typescript   # or: pnpm add -g typescript
tsc --version               # 7.x
tsc --lsp --help            # should list -stdio
```

## Install

```bash
claude plugin uninstall typescript-lsp@claude-plugins-official   # if installed; both would claim .ts files
claude plugin marketplace add kaoths/agent-skills
claude plugin install ts-native-lsp@kaoths
```

Restart Claude Code afterwards.

## Retiring it

Once the official plugin supports TypeScript 7, switch back:

```bash
claude plugin uninstall ts-native-lsp@kaoths
claude plugin install typescript-lsp@claude-plugins-official
```

## Known gap

TypeScript 7 removed `baseUrl`. A project whose `tsconfig.json` still relies on it for bare imports
(e.g. `import x from 'src/foo'`) shows error TS5102 on that line, and go to definition can't follow
those imports. Adding `"paths": { "src/*": ["./src/*"] }` to that tsconfig fixes it.
