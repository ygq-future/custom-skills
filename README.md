# Custom Skills

A cohesive, minimal-overhead suite of engineering skills for coding agents (Claude Code, Codex, OpenCode, Oh My Pi), covering the full software lifecycle from Day-0 project bootstrapping, requirement clarification, and vertical slicing to implementation, UI craft, review, convergence, and architectural optimization.

## Skills Matrix

| Skill | Stage | Core Purpose | Invocation |
| :--- | :--- | :--- | :--- |
| [`project-init`](./project-init) | Bootstrap | Bootstrap or standardize an Agent-ready repo: clean `docs/` & single `out/` root, open-source `README.md` & `docs/architecture.md`, Git/`.github`, root lifecycle, XERJ, Quality Gate, and initial commit. | User-Initiated Only |
| [`clarify`](./clarify) | Alignment | Clarify ambiguous requirements or trade-offs via frontier decision rounds with recommended answers. | Auto / On Demand |
| [`breakdown`](./breakdown) | Planning | Break a large feature or wide refactor in one step into dependency-ordered vertical slices (`docs/tasks/` or GitHub Issues). | User-Initiated Only |
| [`impl`](./impl) | Execution | Implement features, slices, GitHub Issues, or fixes with seam tests, mandatory AC check-off, living-doc/constraint sync, and adaptive review gates. | Auto / On Demand |
| [`diagnose`](./diagnose) | Debugging | Diagnose hard, flaky, or performance bugs with unknown root causes via a fast headless reproduction loop. | Auto / On Demand |
| [`ui-craft`](./ui-craft) | Frontend / UI | Design, build, polish, or audit UI surfaces with mode-aware aesthetics, complete state matrices, and a11y floor. | Auto / On Demand |
| [`code-review`](./code-review) | Macro Review | Fast two-axis parallel review (Spec/AC conformance + Architecture & repo standards) over pre-packaged diffs. | High-Scope Auto / On Demand |
| [`post-impl`](./post-impl) | Micro Convergence | Final 7-dimensional cleanup audit eliminating dead code, write-only state, duplicate rules, living-doc/constraint drift, and LSP `hint/info` drift. | Post-Task Gate |
| [`arch-optimize`](./arch-optimize) | Architecture | Audit codebase hotspots to surface shallow modules and leaky seams, then plan module-deepening refactors. | User-Initiated Only |
| [`project-quality`](./project-quality) | Quality Infra | Establish, audit, or maintain a cross-stack quality system with compiler/LSP diagnostics and a unified Quality Gate. | User-Initiated Only |
| [`no-echo`](./no-echo) | Artifact Hygiene | Strip rejected drafts, reversals, and conversational corrections from code, docs, commits, PRs, and handoffs. | Auto / On Demand |

## End-to-End Workflow

1. **Day-0 Bootstrap**: Invoke [`project-init`](./project-init) to scaffold a clean repository (`docs/` Markdown consolidation, single `out/` build/artifact root, `.github/` CI/Release + release-note templates, root-only service lifecycle, XERJ indexing, chained [`project-quality`](./project-quality) gate, and verified initial commit).
2. **Align & Decompose**: Clear requests go straight to [`impl`](./impl). Ambiguous trade-offs trigger [`clarify`](./clarify); multi-session features use [`breakdown`](./breakdown) to emit vertical slices directly to `docs/tasks/<slug>.md` or GitHub Issues.
3. **Execute & Verify**: [`impl`](./impl) enforces behavioral tests at public seams, pairs with [`ui-craft`](./ui-craft) for UI surfaces or [`diagnose`](./diagnose) for elusive bugs, **checks off `- [x]` Acceptance Criteria** in `docs/tasks/` or GitHub Issues (keeping uncommitted issues open until commit/push), and **synchronizes living docs** (`README.md`, `docs/architecture.md`, `AGENTS.md`) whenever features, module boundaries, or durable constraints change.
4. **Scope-Driven Quality Gates** (judged by semantic blast radius, never file count):
   - **Contained scope** (localized fixes, UI tweaks, single-seam features, or mechanical wiring without contract/concurrency/state-machine changes) → [`post-impl`](./post-impl).
   - **High semantic blast radius** (shared API/IPC/DB contract changes, state-machine/concurrency/auth/recovery rewrites even in one file, or non-trivial cross-subsystem coupling) → [`code-review`](./code-review) (pre-packaged 2-subagent fast review) followed by [`post-impl`](./post-impl).
5. **Periodic Maintenance**: Run [`project-quality`](./project-quality) on existing repos to audit/upgrade compiler + LSP CLI gates, and [`arch-optimize`](./arch-optimize) to deepen high-churn shallow modules.

## Repository Layout

```text
custom-skills/
├── project-init/            # Day-0 standard Agent repo bootstrap, single out/ root & root lifecycle
├── clarify/                 # Frontier decision rounds & domain term alignment
├── breakdown/               # One-step vertical slice decomposition (docs/tasks/ or GitHub Issues)
├── impl/                    # Adaptive implementation, seam tests, AC check-off & living-doc sync
├── diagnose/                # Headless reproduction loop & falsifiable bug diagnosis
├── ui-craft/                # Mode-aware UI design, component state floor & headless audit
├── code-review/             # Parallel Spec/AC + Standards/Smells review
├── post-impl/               # 7-dimensional post-task convergence, doc-drift & LSP hint check
├── arch-optimize/           # Deep-module hotspot survey & non-intrusive refactoring plan
├── project-quality/         # Cross-stack unified Quality Gate & LSP CLI parity profiles
└── no-echo/                 # Accepted-state artifact & prose hygiene (zero conversational residue)
```
