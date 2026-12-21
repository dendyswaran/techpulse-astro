---
title: "Bun 1.5 Ships Ahead-of-Time Native Compilation Plus Built-In Type Checker, Linter, and Formatter"
subtitle: "Oven's latest major release adds bun compile for native machine-code executables alongside bun check, bun lint, and bun fmt—and claims 40% lower CPU and memory in production on Claude Code."
pubDate: 2026-12-21T09:35:00+07:00
category: tech-update
tags: ["Bun", "JavaScript", "TypeScript", "Compiler", "Developer Tools", "Runtime"]
readingTime: "5 min read"
author:
  name: Mazzden
  role: "Systems & Infrastructure Editor"
featured: false
coverImage: "/images/covers/bun-1-5-ahead-of-time-native-compiler-check-lint-fmt.webp"
coverAlt: "Editorial ink-and-wash illustration of four minimal geometric drafting tools neatly arranged inside a quiet stone frame on warm archival paper"
coverCaption: "Bun 1.5 unifies ahead-of-time native compilation with built-in type checking, linting, and formatting in a single binary."
tldr:
  - "Bun 1.5 (bun-v1.5.0), released December 18, 2026, introduces bun compile to compile TypeScript and JavaScript apps—including npm packages—ahead of time into native machine-code executables."
  - "A compiled Express server starts 3.5× faster than on Bun's JIT and uses 39% less memory; compiling Claude Code ahead of time cut its production memory and CPU usage by 40%."
  - "Three new built-in CLI tools—bun check, bun lint, and bun fmt—eliminate the need to wire up separate type-checking, linting, and formatting packages for many projects."
  - "Additional upgrades include native Vitest test compatibility in bun test, HTTP/2 in Bun.serve(), 71%–91% lower idle server CPU, 5× faster gzip, and up to 30× faster Brotli."
sources:
  - label: "Bun Blog — Bun 1.5 Release Announcement"
    url: "https://bun.com/blog/bun-v1.5"
  - label: "GitHub — oven-sh/bun Release v1.5.0"
    url: "https://github.com/oven-sh/bun/releases/tag/bun-v1.5.0"
---

The Bun team has shipped **Bun 1.5** (`bun-v1.5.0`), one of the most ambitious releases in the JavaScript runtime's history. Instead of treating startup latency and memory footprint as reasons to rewrite hot services in Go or Rust, Bun 1.5 introduces an ahead-of-time (AOT) native compiler alongside a full built-in code-quality suite.

## Ahead-of-Time Native Executables with `bun compile`

Historically, single-file JavaScript executables bundled source code next to a full runtime and still paid JIT warm-up costs on boot. `bun compile` changes that model by compiling TypeScript and JavaScript—including third-party npm dependencies—directly to machine code ahead of time:

```bash
bun compile ./server.ts
./server
```

According to the Bun team's benchmarks, a compiled Express server **starts 3.5× faster** than running on Bun's JIT and **uses 39% less memory**. Even more notable is the production proof point cited in the release post: compiling **Claude Code** ahead of time with Bun 1.5 cut its **memory and CPU usage by 40%**. For CLI tools, serverless cold starts, and container-dense backend services, that directly narrows the operational gap with natively compiled languages without abandoning the TypeScript ecosystem.

## Built-In `bun check`, `bun lint`, and `bun fmt`

Bun 1.5 also expands its all-in-one toolkit pitch by baking three daily developer commands directly into the runtime binary—no extra `devDependencies` or multi-tool config glue required:

```bash
bun check  # native type checker
bun lint   # built-in linter
bun fmt    # built-in formatter
```

Consolidating type checking, linting, and formatting into the same binary that already handles package installation, bundling, and testing reduces CI setup friction and removes version drift across monorepos and agent-driven development environments.

## Runtime, Server, and Standard Library Upgrades

Beyond AOT compilation and the new CLI tools, Bun 1.5 closes over **1,300 issues** and delivers substantial server-side and library-author improvements:

- **Vitest compatibility in `bun test`:** Existing test suites written for Vitest can now run directly under `bun test`.
- **Server efficiency & HTTP/2:** `Bun.serve()` adds **HTTP/2** support, while idle servers consume **71% to 91% less CPU**.
- **Faster compression:** Built-in **gzip** runs **5× faster**, and **Brotli** compression is up to **30× faster**.
- **Library packaging:** `bun build --dts` now emits TypeScript declaration (`.d.ts`) files, and `bun build --library` builds publish-ready packages.
- **New built-in APIs:** `Bun.diff`, `Bun.FetchSession`, `import.meta.glob`, and zip archive support via `Bun.Archive`.

## Upgrading

Existing users can upgrade immediately with `bun upgrade`, or install fresh via `curl -fsSL https://bun.com/install | bash` (or `npm install -g bun`). Teams shipping TypeScript CLIs or high-density microservices should benchmark `bun compile` early—especially where container memory limits and cold-start times dominate infrastructure spend.
