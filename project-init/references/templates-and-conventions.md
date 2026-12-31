# Project Init Conventions & Starter Templates

Reference specifications for `project-init`. Adapt commands and paths to the actual resolved stack—never paste placeholder commands that fail execution.

---

## 1. Standard Repository Topology

```text
<project-root>/
├── .github/
│   ├── workflows/
│   │   ├── ci.yml                  # PR / main push -> runs root quality gate
│   │   └── release.yml             # v*.*.* tag -> version parity + quality + draft release from out/
│   └── release-note/
│       └── template.md             # Canonical release notes structure
├── docs/                           # ONLY home for project Markdown docs (besides root README.md & AGENTS.md)
│   ├── architecture.md             # Module boundaries, data flow, and core invariants
│   ├── quality.md                  # Quality contract, LSP Gate matrix & exemptions (managed by project-quality)
│   ├── adr/                        # Architecture Decision Records (.gitkeep or 0001-*.md)
│   └── tasks/                      # Vertical task slices (.gitkeep; consumed by breakdown & impl)
├── apps/                           # [Multi-project example] Runnable targets (adapt to stack idioms: e.g. crates/, cmd/+internal/)
├── packages/                       # [Multi-project example] Shared contracts, libraries, SDKs
├── scripts/                        # [When needed] Native-stack root runner (NEVER add a foreign scripting language)
├── out/                            # [GITIGNORED] SINGLE root for ALL build, cache, coverage, PID & log artifacts
│   ├── bin/                        # Compiled native executables (Go, C/C++, CLI binaries)
│   ├── dist/                       # Bundled web assets, packages, wheels, release archives
│   ├── target/                     # Rust Cargo target-dir
│   ├── build/                      # CMake / Gradle / TS intermediate compilation outputs
│   ├── coverage/                   # Unit/integration coverage reports
│   ├── run/                        # Managed service state (<service>.json: pid, port, startedAt)
│   └── logs/                       # Background daemon stdout/stderr logs (<service>.log)
├── .editorconfig                   # UTF-8, LF, indent & trailing-whitespace rules
├── .gitattributes                  # LF line-ending normalization across OSes
├── .gitignore                      # Ignores /out/, dependencies, secrets (.env*), IDE caches
├── .xerjignore                     # [Optional, when XERJ is available] Excludes /out/, lockfiles, minified/SVG bloat
├── AGENTS.md                       # Authoritative Agent engineering contract
└── README.md                       # Human-facing quickstart, architecture pointer & root commands
```

---

## 2. Redirecting Stack Outputs Strictly into Root `out/`

Never leave default `dist/`, `build/`, `target/`, `bin/`, or `coverage/` folders at the repo root or nested inside subprojects. Wire native tool configs to `<repo-root>/out/...`.

*The rows below are representative per-tool configuration examples, not prescribed stack or tool defaults. Apply the native redirection mechanism of whichever toolchain the project selects.*

| Ecosystem (Examples) | Native Redirection Configuration |
| :--- | :--- |
| **JS / TS (Compiler & Bundlers)** | Set `compilerOptions.outDir` to `out/build` (or `../../out/build/<name>`) and `tsBuildInfoFile` under `out/build/`; configure the chosen bundler's output dir to `out/dist` (or `../../out/dist/<name>`) and test coverage directory to `out/coverage`. |
| **Framework-Locked Cache Dirs** | Where a framework requires an in-package dev cache directory, export release/static bundles to `out/dist/<name>` and gitignore framework caches explicitly without exposing root clutter. |
| **Rust / Cargo (& Tauri)** | Create `.cargo/config.toml` at workspace root: `[build]\ntarget-dir = "out/target"`. Where a desktop shell reads bundled frontend assets, point its frontend dist path into `out/dist/...`. |
| **Go (`go.mod`)** | Compile binaries exclusively with `go build -o out/bin/<app>[.exe] ./cmd/<app>` and write coverage to `out/coverage/coverage.out` (`mkdir -p out/bin out/coverage` first). Never run bare `go build` that drops binaries in the root directory. |
| **Python** | Direct package builds into `out/dist` using the chosen build/package runner; configure test cache and coverage paths in `pyproject.toml` under `out/build/` and `out/coverage/`. |
| **C / C++ (e.g., CMake / Meson)** | Configure out-of-source build directories under `out/build` and emit compiled executables/libraries into `out/bin` or `out/dist`. |
| **JVM (e.g., Gradle / Maven)** | Redirect project build directories into `out/build/<module>` via the build system's native directory setting. |

---

## 3. Baseline Dotfiles

### `.gitattributes`
```gitattributes
* text=auto eol=lf
*.bat text eol=crlf
*.cmd text eol=crlf
*.ps1 text eol=crlf
*.png binary
*.jpg binary
*.webp binary
*.ico binary
*.woff2 binary
```

### `.editorconfig`
```ini
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 2

[*.{go,Makefile}]
indent_style = tab
indent_size = 4

[*.{py,rs,java,kt,cs,c,cpp,h,hpp}]
indent_size = 4

[*.{bat,cmd,ps1}]
end_of_line = crlf
```

### `.gitignore` Core Entries (append stack-specific caches)
```gitignore
# Unified build, cache, coverage, PID & daemon log root
/out/

# Dependencies
node_modules/
.venv/
vendor/

# Environment & secrets
.env
.env.*
!.env.example

# OS & editor noise
.DS_Store
Thumbs.db
*.swp
*.tmp
```

### `.xerjignore` *(optional, only when XERJ is available)*
```gitignore
out/
node_modules/
.venv/
vendor/
*.min.js
*.min.css
*.map
*.svg
*.lock
*.lockb
go.sum
```

---

## 4. Native-Stack Entrypoints & Lifecycle Contract (Zero Foreign Runtimes)

### Hard Rule: Zero Foreign Scripting Languages
**NEVER** introduce a second language/runtime solely to orchestrate builds, quality checks, packaging, or Git hooks—doing so turns a single-language repository into a polyglot repository and drags in an extra formatter/linter/typechecker stack (e.g., Python scripts pulling Python linters/typecheckers into a Go/Rust repo, or `package.json`/JS hook tools pulling a JS runtime into a pure Go/Python repo).

*Tool names below illustrate native-stack patterns, not mandated package managers or build tools.*

| Repository Stack | Canonical Native Runner (Zero Extra Runtime) |
| :--- | :--- |
| **JS / TS / Frontend** | Root `package.json` `scripts` invoked via the project's chosen JS/TS package manager; add `scripts/ctl.*` using the active JS runtime's standard library **only** for multi-process orchestration. |
| **Go / CGO** | Native Go command (`go run ./scripts/ctl <subcmd>` or `./cmd/devctl`) using Go stdlib (`os/exec`, `flag`)—cross-platform and checked by the repo's own toolchain. |
| **Rust** | `.cargo/config.toml` `[alias]` for simple repos, or native `cargo xtask` workspace binary crate when custom cross-platform scripting is required. |
| **Python** | `pyproject.toml` scripts / native Python invocation inside the project's active environment runner. |
| **JVM / .NET / C++** | Native build tool tasks (e.g., Gradle/Maven wrapper, `dotnet`, CMake/Meson presets), or an already-installed declarative runner without pulling in Python or a JS runtime. |
| **True Polyglot Repo** | Reuse **one** runtime already required by the application stack—never introduce a third language. |

- **Git Hooks**: Keep local hooks (`pre-commit`, `commit-msg`) as minimal POSIX `#!/bin/sh` shims (`exec <native-root-quality-cmd>`) configured via `git config core.hooksPath .githooks` (or the ecosystem's own hook tool **only** when that ecosystem is already primary). Never add Python `pre-commit` (`pre-commit.com`) to non-Python repos or JS hook managers to non-JS/TS repos.

### Match Commands to Project Archetype
- **Libraries, Plugins (CGO `.dll`/`.so`, FFI, Wasm), SDKs & CLI Tools**:
  - Expose **only** `build` (emitting into `out/bin/` or `out/dist/`), `test`, and `quality` (plus `pack` if needed).
  - **DO NOT** create `start`, `stop`, `restart`, `status`, `out/run/`, or `out/logs/` daemon scaffolding when there is no long-running background service.
- **Single Frontend Project**: Keep `dev`, `build`, `test`, and `quality` in root `package.json` `scripts`—create zero `scripts/ctl.*` files.
- **Long-Running Services & Multi-Service Repos**: Centralize process lifecycle in **one** root native controller exposing:
  1. **`start [--daemon] [--only <name>]` / `dev`**: Ensure `out/run/` and `out/logs/` exist; check `out/run/<name>.json` + port availability first; in `--daemon` mode spawn detached with output to `out/logs/<name>.log`, write `{ "name", "pid", "port", "startedAt" }` to `out/run/<name>.json`, poll readiness (`127.0.0.1:<port>` or health URL), print concise status, and exit `0` without stealing desktop focus.
  2. **`stop [--only <name>]`**: Read `out/run/<name>.json`, verify PID liveness, terminate **only** that process tree (Windows `taskkill /PID <pid> /T /F`; POSIX process group `-pid` `SIGTERM` → bounded wait → `SIGKILL`), wait until port closes, and remove `out/run/<name>.json`. **NEVER** invoke global name-based kills (`taskkill /IM node.exe`, `pkill python`, `killall go`).
  3. **`restart`**: Run `stop` followed by `start`.
  4. **`status`**: Inspect `out/run/*.json`, verify live PID + port state, and print `service | status | pid | port | log`.
  5. **`quality`**: Execute the unified `project-quality` gate across all modules (`quiet-on-success`, dumping full captured stdout/stderr immediately on nonzero exit).
---

## 5. `.github/` Starter Templates

### `.github/workflows/ci.yml`
```yaml
name: CI

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

permissions:
  contents: read

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # Add pinned stack setup step(s) matching the repository's chosen toolchain
      # Restore locked dependencies using the package/build manager's frozen/locked install command
      - name: Run Unified Quality Gate
        run: <CANONICAL_ROOT_QUALITY_COMMAND>
```

### `.github/workflows/release.yml`
```yaml
name: Release

on:
  push:
    tags:
      - "v*.*.*"

permissions:
  contents: write

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      # Add pinned stack setup step(s) matching ci.yml
      - name: Verify Tag Matches Canonical Version SSOT & Run Quality Gate
        env:
          RELEASE_TAG: ${{ github.ref_name }}
        run: |
          <CANONICAL_VERSION_PARITY_CHECK_COMMAND>
          <CANONICAL_ROOT_QUALITY_COMMAND>
      - name: Build Release Artifacts into out/dist
        run: <CANONICAL_RELEASE_BUILD_COMMAND>
      - name: Create Draft GitHub Release
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          NOTES_FILE=".github/release-note/${GITHUB_REF_NAME}.md"
          if [ ! -f "$NOTES_FILE" ]; then
            NOTES_FILE=".github/release-note/template.md"
          fi
          gh release create "$GITHUB_REF_NAME" out/dist/* \
            --title "$GITHUB_REF_NAME" \
            --notes-file "$NOTES_FILE" \
            --draft
```

### `.github/release-note/template.md`
```markdown
## Highlights
- Brief summary of the most impactful user-facing or architectural improvements in this release.

## Breaking Changes
- None.

## Features
- Added ...

## Bug Fixes
- Fixed ...

## Upgrade & Verification Notes
- Canonical version verified against `RELEASE_TAG` and full Quality Gate passed.
```

---

## 6. Compact `AGENTS.md` Blueprint (~60–90 lines)

```markdown
# AGENTS.md

<One-sentence project purpose and pinned tech stack>.

## Canonical Commands
- Install / Sync: `<exact locked install command>`
- Dev / Start: `<root dev/start command>` (`--daemon` for background; *omit start/stop/status for libraries, plugins & CLIs*)
- Stop / Status: `<root stop command>` / `<root status command>` *(services/apps only)*
- Single Test: `<exact targeted test command>`
- **Unified Quality Gate**: `<exact root quality command>`

## Repository Topology & Hard Invariants
- **Root Markdown Policy**: Keep ONLY `README.md` and `AGENTS.md` at the repository root. Place all architecture, quality, ADR, and task docs under `docs/` (`docs/architecture.md`, `docs/quality.md`, `docs/adr/`, `docs/tasks/`). Never create hidden dot-directories for planning.
- **Unified `out/` Artifact Root**: Route ALL build outputs, binaries, target caches, coverage reports, PID files (`out/run/`), and daemon logs (`out/logs/`) under `out/`. Never emit `dist/`, `build/`, `target/`, or `bin/` at root or inside subprojects.
- **Root-Only Lifecycle**: Manage all subproject startup/shutdown and quality checks strictly from the repository root; never add per-subdirectory `.sh`/`.ps1`/`.bat` scripts.
- **Version SSOT**: `<canonical version file & field>` is the single source of truth for application version parity.

## Module Navigation & File Boundaries
- **Core File Map**: Before exploring a feature across multiple files, check the `Core File Map` (`Area | File | Responsibility`) in `docs/architecture.md` to jump directly to the owning module.
- **Cohesive File Granularity & Targeted Reading**: Keep source files focused by cohesive responsibility (sweet spot ~200–500 lines; split centralized tables/dictionaries or >600-line files once clear sub-responsibilities emerge). Avoid over-fragmentation (never split into tiny 20–60 line micro-files or artificial single-function wrappers). For >500-line files, use a bare `read` (declarations skeleton) or indexed symbol lookup/`grep` to locate target symbols first, then read only the needed range.
- **XERJ Retrieval** *(optional, include only when XERJ is configured)*: `XERJ prefix: "<unique-prefix>"` — prefer `xerj_def`/`xerj_search` before broad grep and call `xerj_sync()` after code changes.

## Living Docs & Constraint Sync (Mandatory)
Keep repository documentation synchronized with code changes in the same task (never leave stale docs behind):
- **`README.md`**: Update whenever user-facing capabilities, CLI/root commands, env/config options, prerequisites, repository layout, or Roadmap items change.
- **`docs/architecture.md`**: Update module boundaries, data flow, and the `Core File Map` whenever core modules are added, split, merged, removed, or re-routed.
- **`AGENTS.md`**: Update whenever durable engineering constraints, root commands, directory/output invariants, Version SSOT, or cross-module conventions are added or changed (keep concise; never append work logs or rejected drafts).

## Coding & Completion Gate
- Write behavioral tests at public interfaces/seams for every new capability or bug fix.
- During iteration, run targeted tests and incremental LSP diagnostics on changed files. Before handoff, sync any affected living docs (`README.md`, `docs/architecture.md`, `AGENTS.md`), run `<exact root quality command>` once on the final working tree (see `docs/quality.md` for full coverage matrix and debt policy), re-sync XERJ if configured, and execute `post-impl` convergence. Never suppress errors/linters or use `--no-verify`.
```

---

## 7. Open-Source `README.md` Blueprint

Write a clear, scannable, human-facing open-source README—not a 10-line stub. Populate every section with real facts from the initialized repository; omit badges or sections that do not apply (e.g., omit `Configuration` if no env/config exists, omit `License` if none was selected) and **never fabricate features, metrics, or broken badge URLs**.

````markdown
# <Project Name>

<Concise 1–2 sentence value proposition stating what the project does and who it is for.>

<!-- Include only verified badges (e.g., real CI workflow URL once remote exists, language/runtime version, chosen license). -->

## Overview

<2–4 sentences explaining the problem solved, core design philosophy, and target operating model.>

## Capabilities & Roadmap

<!-- Keep this section honest at Day-0 bootstrap and update checkboxes as features ship. -->

- [x] Core project scaffold, unified `out/` build layout, and automated Quality Gate
- [ ] <Primary planned capability 1>
- [ ] <Primary planned capability 2>
- [ ] <Primary planned capability 3>

## Architecture

<Compact Mermaid diagram or 3–5 bullet summary of core modules and data flow.>

See [docs/architecture.md](docs/architecture.md) for module boundaries, invariants, and the `Core File Map`.

## Quick Start

### Prerequisites
- <Pinned runtime / SDK / toolchain version>

### Install & Run
```sh
<exact locked install command>
<exact dev / start / build command>
```

### Configuration *(include only when runtime env/config exists)*
Copy `.env.example` to `.env` and configure:

| Variable | Required | Default | Description |
| :--- | :--- | :--- | :--- |
| `<ENV_VAR>` | Yes/No | `<default>` | <Concise purpose> |

## Development & Quality

All lifecycle and verification commands run from the repository root:

| Command | Purpose |
| :--- | :--- |
| `<install command>` | Restore locked dependencies |
| `<dev/start/build command>` | Run locally or compile artifacts into `out/` |
| `<test command>` | Run unit / integration test suite |
| `<quality command>` | Run unified Quality Gate (format, type/LSP, lint, tests, build) |

- **Documentation**: Architecture notes, ADRs, and task slices live under `docs/`; see [docs/quality.md](docs/quality.md) for the Quality Gate contract and [AGENTS.md](AGENTS.md) for engineering invariants.
- **Build Outputs**: All compiled artifacts, coverage reports, and runtime logs write strictly to gitignored `out/`.

## Contributing

1. Run `<quality command>` locally before opening a pull request.
2. Follow the repository's commit convention and keep `README.md`, `docs/architecture.md`, and `AGENTS.md` in sync with behavioral or architectural changes.

## License *(include only when a LICENSE file exists)*

Licensed under the [<License Name>](LICENSE).
````

---

## 8. `docs/architecture.md` Blueprint

```markdown
# Architecture

## System Overview
<Concise summary of system responsibilities, runtime boundaries, and external dependencies.>

## Module Boundaries & Data Flow
<Compact Mermaid diagram or structured list describing primary components and how data/control flows between them.>

## Core File Map

| Area | File | Responsibility |
| :--- | :--- | :--- |
| Entrypoint | `<path>` | <Bootstrap / public entrypoint> |
| <Domain / Module> | `<path>` | <Single cohesive responsibility> |

## Key Invariants
- **Version SSOT**: `<canonical version file & field>`
- **Artifact Root**: All build, cache, coverage, and runtime outputs reside under `out/`.
- <Additional architectural invariants as the system evolves>
```
