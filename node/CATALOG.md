---
title: Node.js
description: JavaScript runtime built on Chrome's V8 JavaScript engine
keywords: nodejs,node,javascript,typescript,runtime,v8
---

# Node.js

Node.js is a cross-platform JavaScript runtime built on Chrome's V8 engine. It enables server-side JavaScript execution and comes with npm, the largest ecosystem of open-source libraries.

## What's included

- **node** — JavaScript runtime
- **npm** — package manager
- **npx** — package runner
- **corepack** — manager for package managers (Yarn, pnpm)

## Set an npm prefix before `npm install -g`

> **`npm install -g` breaks with OCX 0.7.0 unless you set an npm prefix.** OCX 0.7.0 is planned to make installed packages read-only, and npm's default global prefix is the Node.js package itself. Even before 0.7.0, global tools installed there are gone after the next Node.js update.

Point the prefix at a directory you own. On Linux and macOS:

```sh
npm config set prefix ~/.npm-global
export PATH="$HOME/.npm-global/bin:$PATH"   # add this line to your shell profile
```

On Windows (PowerShell):

```powershell
npm config set prefix "$env:APPDATA\npm"
```

Then add `%APPDATA%\npm` to your user `PATH`.

`corepack enable` writes into the package too. Give it the same target:

```sh
mkdir -p ~/.npm-global/bin
corepack enable --install-directory ~/.npm-global/bin
```

## Links

- [Node.js Documentation](https://nodejs.org/docs/latest/api/)
- [Node.js on GitHub](https://github.com/nodejs/node)
- [Node.js Releases](https://nodejs.org/en/about/previous-releases)
