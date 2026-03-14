# CodeKit

> **AI-native code quality and security toolkit for AI-assisted development**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)

CodeKit is a monorepo containing two complementary tools that make AI agents write better and safer code.

## Packages

| Package | npm | Description |
|---------|-----|-------------|
| [ai-native](./packages/ai-native) | [![npm](https://img.shields.io/npm/v/ai-native)](https://www.npmjs.com/package/ai-native) | Evidence-based coding guidelines for AI agent interaction. Constitution + MCP tools. |
| [codesure](./packages/codesure) | [![npm](https://img.shields.io/npm/v/codesure)](https://www.npmjs.com/package/codesure) | Privacy-first security scanner. 5-stage pipeline, 36 YAML rules, 100% local. |

## Quick Start

One command installs both tools for all your AI coding clients:

```bash
npx -y ai-native setup
```

This registers both `ai-native` (code quality) and `codesure` (security scanning) as MCP servers for Claude Code, Claude Desktop, Cursor, Codex, and more.

## How They Work Together

```
Developer writes code with AI assistant
         │
         ├── ai-native (Layer 1)
         │     Constitution loaded per prompt (~1,100 tokens)
         │     Enforces: naming, types, error handling, architecture
         │
         └── codesure (on code changes)
               5-stage security scan runs automatically
               Catches: injection, XSS, secrets, malicious patterns
```

**ai-native** sets the quality bar. **codesure** enforces the security floor. Together they create a feedback loop where AI agents produce code that is both well-structured and vulnerability-free.

## Architecture

```
codekit/
├── packages/
│   ├── ai-native/          # npm: ai-native
│   │   ├── src/             # MCP server + CLI (setup, init)
│   │   ├── docs/            # 16 guideline files (Layer 2)
│   │   ├── research/        # 25+ paper citations
│   │   └── templates/       # AGENTS.md, tsconfig templates
│   │
│   └── codesure/            # npm: codesure
│       ├── src/
│       │   ├── engine/      # regex, AST taint, entropy, chain, context
│       │   ├── tools/       # scan_code, scan_package, scan_manifest
│       │   └── rules/       # 36 YAML detection rules
│       └── AGENTS.md
│
├── scripts/
│   └── update-readme.js     # Shared: auto-inject changelog on npm version
└── package.json              # npm workspaces root
```

## Development

```bash
# Install all dependencies
npm install

# Build both packages
npm run build

# Test both packages
npm run test

# Build/test individual package
npm run build -w packages/ai-native
npm run test -w packages/codesure
```

<details>
<summary><strong>Release Process</strong></summary>

Each package is versioned and published independently:

```bash
# Release ai-native
cd packages/ai-native
npm version patch
npm run build
npm publish
cd ../..
git push --follow-tags

# Release codesure
cd packages/codesure
npm version patch
npm run build
npm publish
cd ../..
git push --follow-tags
```

The `version` script automatically injects changelog entries into each package's README.

</details>

<details>
<summary><strong>Cross-Evaluation</strong></summary>

These packages evaluate each other:

- **ai-native evaluates codesure**: Checks code quality (naming, types, error handling, function size, TSDoc coverage)
- **codesure evaluates ai-native**: Scans for security vulnerabilities (injection, secrets, command execution)

This mutual evaluation ensures both packages maintain high standards.

</details>

## Previously

This monorepo consolidates two previously separate repositories:

- [`xodn348/ai-native`](https://github.com/xodn348/ai-native) — Original ai-native repo (archived)
- [`xodn348/codesure`](https://github.com/xodn348/codesure) — Original codesure repo (archived)

Git history from both repositories is preserved.

## License

MIT
