# JavaScript / TypeScript

Load for JS/TS source, including build/test configuration and workspaces. Inspect package-manager locks, workspace boundaries, compiler references, module resolution, runtime targets, and generated type prerequisites.

## Choose coverage

- Reuse one formatter per file scope (either the project's existing formatter or a single maintained JS/TS formatter chosen for the stack). Use check mode; disable linter formatting rules that conflict with the formatting owner.
- For TS, use the project's compiler in project mode. `tsc --noEmit -p tsconfig.json` fits a simple project; project-reference/composite builds need a compatible build-mode task and generated declarations. A bundler's transpilation does not prove type checking. JS can use `checkJs`/JSDoc where appropriate; do not migrate JS to TS just to satisfy a matrix row.
- Reuse the linter if it provides required semantics. With ESLint, configure type-aware rules only for files with valid project/type context. Biome, Oxlint, or another existing checker is sufficient only for the demonstrated rule coverage in that version; speed or parsing TS is not proof of typed/deprecated diagnostics.
- Choose explicit checks for unused imports/symbols, unreachable code, nullability/type safety, suspicious promises and casts as applicable. Assign overlapping unused rules to one owner. Inspect TS strictness and project scope before widening it in a legacy repository. TypeScript's `allowUnreachableCode: false` diagnoses syntactic unreachable code; it does not provide full dataflow reachability. See [TSConfig](https://www.typescriptlang.org/tsconfig/).
- TS does not normally fail `tsc` for JSDoc `@deprecated` references. With typed ESLint, [`@typescript-eslint/no-deprecated`](https://typescript-eslint.io/rules/no-deprecated/) adds this semantic check; verify its project context and actual rule activation. Record missing third-party annotations and uncovered JS references as limits.
- Make lint warnings fail (for ESLint, `eslint . --max-warnings 0`), and use real test-run mode rather than watch mode. Validate the production bundle or library artifact separately.

## Formatting and style conventions

Choose a single maintained formatter suited to the project's toolchain (or retain the repository's existing effective formatter) without locking new projects into one specific formatter brand.

- Enforce idiomatic JS/TS formatting through checked-in formatter configuration, including same-line opening braces (K&R / 1TBS, never next-line Allman braces), consistent indentation, LF line endings, and predictable line wrapping.
- For an existing project, inspect effective configuration first (shared configs, overrides, and `.editorconfig`) and preserve intentional conventions; do not replace an effective formatter or reformat the entire codebase incidentally.
- When a frontend project uses Tailwind CSS, enable Tailwind class sorting if supported by the chosen formatter/linter ecosystem and verify configuration resolution against the project's Tailwind version and CSS/config entrypoint.
- Wire the pinned formatter check into the format stage of the unified gate, keeping write/fix mode separate, and verify that configuration resolution actually runs.

## Gate shape and boundaries

Reuse package scripts behind the active package manager (`<pm> run quality` or equivalent). For existing projects, resolve the package manager from repository evidence; for new projects, select the runtime and package manager best suited to the project's requirements (without defaulting to a fixed habit) and confirm the choice with the user before scaffolding or installing. Invoke all intended workspace packages and fail on missing required scripts; do not let an if-present/empty workspace filter create a passing gate. Generate framework declarations before their consumers.

Use frozen/immutable install semantics appropriate to the package manager in bootstrap/CI to validate locks. Check manifest, export/type entrypoints, runtime engine constraints, and relevant framework/config schemas. A dependency vulnerability scan is not a replacement for these checks.
For desktop (e.g. Electron, Tauri frontend) or CLI applications, identify the canonical application version source (often root `package.json`). UI display, User-Agent, and packaging manifests must derive from or synchronize with that source; verify that release builds assert parity across all consumer manifests.

Where frameworks provide official language-server CLI checkers (`vue-tsc --noEmit`, `svelte-check --fail-on-warnings`, `astro check`), wire them into the LSP/type stage rather than relying on plain `tsc`. When only editor language-service plugins exist without a CLI counterpart, enable equivalent type-aware linter rules for unused parameters, deprecated symbols, and unreachable code, and record any remaining plugin-only family. Add the React overlay when applicable.
