# Changelog

All notable changes to `skill-doctor` are documented here.

## Unreleased

## 0.7.2 - 2026-12-25

### Project status

- The project is now in maintenance mode: only security fixes and scan-accuracy fixes are planned. See `ROADMAP.md`.

### Features

- Extend Claude Code coverage to match the official `.claude` layout: scan `~/.claude/commands`, `~/.claude/rules`, `.claude/rules` and `CLAUDE.local.md`, and include `~/.claude/agents` and `.claude/agents` subagent descriptions in context cost estimates only. Rules without `paths` frontmatter count as always-on; path-scoped rules count as file-scoped.

### Fixes

- Count a Claude command with `disable-model-invocation: true` as manual instead of startup metadata, matching how skills with the same setting are already handled.

### Security

- Close the bundled-code bypass in the audit (evilstar2016/skill-doctor#11). The audit used to read only a skill's name, description and triggers, so import-time code in files bundled next to `SKILL.md` was never inspected. It now also checks the skill folder:
  - New high-severity `bundled-executable` rule for compiled or packed code: `.pyc`/`.pyo`/`.pyd`/`.pyz`/`.whl`/`.egg`, `.so`/`.dylib`/`.dll`/`.exe`, `.class`/`.jar`, `.node`, `.wasm`, any file whose header identifies it as ELF, Mach-O, WebAssembly, a Java class or Python 3.7+ bytecode regardless of its name, and `.pth` files with an `import` line (run by Python at startup).
  - The existing text rules also run over bundled script sources (`.py`, `.sh`, `.js`, `.ts`, `.ps1`, etc., up to 1 MB each); findings name the file. Scripts using `subprocess`/`os.system` will now raise `shell-exec`; review them, or add the skill to `ignore.skillNames` once accepted.
  - New medium-severity `unscanned-content` rule for content the audit cannot read: scripts over 1 MB and symbolic links to directories (never followed). Links to files are checked as their target.
  - `node_modules`, `.git` and `.skill-doctor` inside a skill are no longer skipped silently. They are not entered by default (large trees are slow) but are reported: `skill-doctor audit` lists them and asks before scanning in an interactive terminal, prints a stderr notice otherwise, and accepts `--scan-heavy-dirs` to scan without asking. `--json` output gains `skippedDirectories`, and scans show a warning.
  - Limits: matching is still pattern-based, so code that assembles names at run time or fetches its payload later is not detected, and the AI audit still reads only `SKILL.md`. See `docs/manuals/security-audit.md`.

## 0.7.1 - 2026-10-17

### Features

- Add bulk operations to the Skill Center. Managed skills can be selected with a new header select-all checkbox, pending candidates support per-Agent group select-all (conflicting same-name entries are excluded), and the bulk bar gains batch deploy and batch re-sync alongside the existing batch adopt and batch uninstall.
- Batch deploy applies one target selection (platform, scope, install mode) to every selected skill, previews conflicts per skill-target pair, and resolves occupied targets with explicit replace/keep/skip decisions before committing.
- Batch re-sync restores every installation of the selected skills to the center-library state; outdated installations are updated safely while modified and conflicting ones are force-overwritten behind an explicit confirmation.
- Add GPT-6 Sol and Luna Standard API-equivalent prices for historical session costs and optimization savings. Above 272,000 input tokens, apply 2x input/cache rates and 1.5x output rates to the full request; savings account for crossing that threshold. Prices verified against the official model pages on 2026-09-26; regional and other service-tier adjustments are excluded.

### Documentation

- Document the batch operations (select-all, batch deploy, batch re-sync, batch adopt/uninstall) in the skill library manual §5.1, with the installation-state handling table, a worked example, and updates to the walkthrough scenarios and quick reference.

## 0.7.0 - 2026-09-20

### Features

- Default the context UI to Current Context for all agents. For Codex, show skill catalogs observed in trusted historical initial headers with session selection, provenance, explicit unknown/absent states, and an entry to Optimization Suggestions.
- Compact optimization controls into rows with hover/focus explanations and history-based recommendation badges; highlight Token/cost savings above the fold and collapse the inline session preview by default. Recommendations use explicit references in the selected project's period and avoid inferring non-use from incomplete logs or unclassified tool calls.
- Keep the Plugins optimization selectable when a complete historical header lacks a Plugins block but the effective Plugins setting is still on; report that case as zero-savings evidence instead of treating it as disabled.
- Allow multiple Codex context controls to be selected and applied as one reversible operation; add the verified whole-Plugins control (`features.plugins = false`) and an in-page new-session header preview.
- Emphasize cumulative session savings in Optimization Suggestions, with smaller first-response figures and recorded turn/response counts; track target retention and cache-price bounds per response, exposing incomplete coverage after compaction or missing data.
- Make the default cost view a full current-month total with a current-week switch; price by the highest bundled model by default and expose a subdued actual-model toggle with separate period coverage.
- Add the Codex three-step Optimization Suggestions page: per-task recorded usage, bounded first-response cost estimates, verified catalog/memory controls, explicit global confirmation, fresh-task JSONL verification and narrow-key undo. Unsupported or overridden controls remain unavailable.
- Fix the web UI to a Sentry-inspired deep-purple theme with consistent surfaces, warm-purple buttons, accessible focus states, and shared design tokens. Remove the previous theme/color switches and document the frontend style contract in `web/DESIGN.md`.
- Consolidate the Web UI's current context usage, historical recommendations, and benefit evidence under one Context Optimization entry, preserving report state across the three views.
- Add history-audit project controls shared by the benefit UI, CLI and context optimizer Skill: per-Skill disable, per-recommendation hiding, and whole recommendation-block control. Preview and digest confirmation precede writes; private operation backups support conflict-checked undo. Global configuration and installed plugins are not changed.
- Include per-candidate rationale, evidence and control commands in text/HTML history reports, plus a copyable Agent + Skill prompt in the UI.

### Fixes
- Compare session previews against the earliest scanned complete original header containing skills, memories, and Plugins; show full text in aligned block pairs and leave disabled blocks blank on the right.
- Remove ineffective project-level individual Codex skill controls from the UI and write APIs; ignore project skill-selector rules in local inventory while retaining user-level selectors and the separately verified whole-catalog control.
- Keep known Codex controls usable after version upgrades with a fresh-session verification reminder; add confirmed re-enable actions for disabled blocks and verify restoration as well as removal.
- Keep coverage-only context information out of the default issue count and navigation badge, show unknown estimates as unavailable, and restrict historical recommendations to Codex-supported analysis.
- Count removable Skill descriptions in every response retaining their context, preserving whitespace and exposing a recommended, usage-capped cached-prefix cost scenario with matching per-model costs.
- Rehydrate historical context when appending to metadata-only session indexes, and validate optimizer inventory fingerprints using the preview's resource scope and normalization.

### Documentation
- Document the `check`, `install`, `uninstall`, `center`, and `config` commands in both READMEs; extend the Pages command reference (EN/zh-CN) with `benefit`, `context blocks`, and `context control` sections; mark the installation-architecture and task-aware-optimization roadmap items with implementation status.
- Refresh `skills/skill-doctor` to cover the v0.5.0 command surface, supported platforms, structured diagnostic workflows, UI/reporting, managed Skill operations, central-library migration, and Codex resource controls.
- Correct the Skill's model capability checks and `diff` usage, and document when configured analysis, embedding, or MCP discovery can send data or start external processes.

## 0.6.0 - 2026-09-04

### Features
- Add first-class InfCode platform support for global/project Skills, Rules, project MCP configuration, installation targets, and context-cost estimation.
- Recognize InfCode's `~/.infcode` and `.infcode` roots during startup detection, including installations that have not created their Skills directories yet.
- Add an inline SVG InfCode brand mark to the Web UI Agent selector and platform resource views.

### Documentation and Testing
- Add InfCode coverage to the bilingual README, platform registry, scan-source fixtures, MCP fixtures, context-cost tests, install tests, UI regression tests, and the multi-platform scenario.
- Document InfCode invocation modes, scan paths, MCP coverage, and the `--platform infcode` quick start.

## 0.5.0 - 2026-08-15

### Features
- Add first-class Tencent WorkBuddy platform support with project, global, and connector Skill discovery.
- Parse WorkBuddy Skill frontmatter, enablement state, allowed tools, loading priority, and long-term context files.
- Discover static user/project WorkBuddy MCP configurations with disabled-state handling, malformed-config isolation, and secret redaction.
- Add WorkBuddy project/global Skill installation targets and `--platform workbuddy` filtering for scan and context-cost commands.
- Add WorkBuddy metadata and configuration-source provenance to CLI and Web UI results.
- Add the official WorkBuddy app mark as an inline SVG platform logo in the Web UI, avoiding a runtime remote-image dependency.

### Bug Fixes
- Preserve platform isolation when merging WorkBuddy resources, MCP servers, context-cost entries, and duplicate/conflict candidates.
- Keep disabled WorkBuddy Skills from incorrectly contributing effective context cost or falling back to lower-priority copies.
- Improve generic Skill parsing and rendering so missing frontmatter, allowed-tools metadata, and human-readable platform names remain compatible across agents.

### Documentation and Testing
- Add a six-part WorkBuddy implementation plan covering registration, discovery, context cost, MCP, installation, and release acceptance.
- Add WorkBuddy fixtures, adapter tests, installation tests, CLI integration coverage, UI regression coverage, and a multi-platform scenario regression.
- Update the bilingual README release links and platform-support documentation for `v0.5.0`.

## 0.4.2 - 2026-08-13

### Features
- Add opt-in debug logging for every LLM and embedding call site (explain, AI audit, conflict analysis, embedding provider), gated by `SKILL_DOCTOR_LLM_DEBUG` and streamed to stderr without exposing API keys. Load `.env` from the project root at CLI startup so the flag works from a `.env` entry instead of only a shell variable.
- Add brand-accurate agent platform logos, shown in the topbar agent tabs and on pending-agent group headings in the Skill Library.

### Bug Fixes
- Harden LLM JSON output and recover from malformed responses: enforce a JSON-only system prompt with few-shot examples and recover the first balanced JSON object from stray braces or markdown fences, instead of silently falling back to non-LLM output.
- Do not cache failed LLM calls so the deep health check retries the model instead of silently returning zero findings forever after one malformed response.
- Derive AI audit / embedding capabilities from live configuration in the UI.
- Filter pending skills by the selected agent, and scope pending imports and managed skills to the active library.

### Documentation
- Split `README` into English (`README.md`) and Chinese (`README.zh-CN.md`) with cross-links; publish a bilingual manual and UI gallery to the GitHub Pages source directory and link it prominently from each README.

## 0.4.1 - 2026-08-06

- Open-sourced the project: added `LICENSE` (MIT), `CODE_OF_CONDUCT.md`, and `SECURITY.md`.
- Cleaned up the repository: moved internal working docs (`doc/`, `docs/`, `feature-list/`, `UI_TECHNICAL_PLAN.zh-CN.md`) out of version control while keeping them locally; relocated public contributor docs to the repo root (`ADDING_PLATFORM.md`, `DEMO_OUTPUT.md`, `COMPARISON.md`).
- Fixed `README.md` / `README.zh-CN.md` version references and broken `docs/` links; added `"license": "MIT"` to `package.json`.

## 0.4.0 - 2026-08-06

- Added the complete `skill-doctor ui` local product interface with overview, issue triage, context cost, resource inventory, resource details, comparisons, install management, cleanup, and dashboard export.
- Added a shared application layer that composes the existing discovery, conflict, audit, cleanup, grouping, and context-cost engines into a stable UI snapshot.
- Added a loopback-only authenticated HTTP API with scan progress streaming, Codex resource controls, managed install/uninstall actions, and explicit destructive-action confirmation.
- Added responsive light/dark themes, local search and filtering, accessible status labels, and mobile navigation.
- Added local skill-directory preview and selective global/project installation in the management UI, with native directory selection, complete directory copy/link installation, and a reference list of skills already available to the target Agent.
- Added selective take-back of physical Agent skill directories into the central library, replacing approved originals with managed links while excluding existing links and blocking same-name content conflicts.
- Added `cost --platform codex --resource plugin --include-cache` to inventory cached plugin and Skill UI metadata without adding it to estimated context token tax.
- Added structured `catalog` JSON output with cache source, display metadata, icon paths, and implicit/explicit invocation policy.
- Added `config view/set/test` CLI commands for LLM and embedding configuration.
- Added side-by-side skill conflict diff view in the UI.
- Added full internationalization (i18n) with en-US and zh-CN coverage.
- Added managed skill deployment support across global and project scopes.
- Refactored platform adapters into modular components for maintainability.
- Fixed MCP context-cost discovery for VS Code JSONC configs, project-relative stdio servers, and legacy SSE transports; UI scans now inspect live tool lists by default for Copilot and Codex.

## 0.3.5 - 2026-07-08

- Fixed GitHub Copilot context cost accounting to include prompt files, nested `AGENTS.md` agent instructions, and multiple nested `.github/instructions/**/*.instructions.md` files.
- Added Copilot MCP config discovery for `.vscode/mcp.json` and `.github/mcp.json`, including `tools` allowlists.
- Documented Copilot instructions, prompts, skills, and MCP coverage in the cost report docs.

## 0.3.4 - 2026-06-30

- Added `cost` / `context` commands to estimate per-turn context token tax, grade it against a token budget, and fail CI with `--fail-on-budget`.
- Added platform-aware cost modes for Cursor rules, GitHub Copilot instruction files, and non-Claude skill-dir agents.
- Added per-coding-agent cost summaries, explicit `cost [project-dir]` support, default project+global cost accounting, and project/global `.codex` plus `.agent` skill discovery.
- Added `cost --platform <agent>` filtering for target-agent cost reports.
- Added JSON output and tests for context cost summaries, item-level estimates, and budget validation.

## 0.3.3 - 2026-06-21

- Added npm package keywords for AI agent, CLI, developer tooling, and security audit discovery.
- Kept this patch release focused on package metadata; no runtime behavior changed.

## 0.3.2 - 2026-06-20

- Added README quickstart demo artwork and clearer 30-second trial path.
- Updated GitHub repository metadata, topics, and project positioning.
- Added launch and roadmap materials for contributors and early adopters.
- Added contribution guide, issue templates, pull request template, release checklist, and starter issues.
- Added a runnable safe demo project that shows scan, conflict, and audit findings without scanning a user's real setup.

## 0.3.1

- Linked the npm package metadata back to the GitHub repository.
- Published the scoped package as `@evilstar2025/skill-doctor`.

## 0.3.0

- Added the `dashboard` command for a unified HTML report.
- Improved scan, audit, conflict, and cleanup rendering for local skill inventories.
- Expanded multi-platform skill discovery coverage.

## 0.2.0

- Added conflict detection for overlapping skill descriptions and trigger keywords.
- Added duplicate detection across global and project skill paths.
- Added JSON output support for automation and CI usage.

## 0.1.0

- Initial public release.
- Added local skill scanning and terminal reporting.
- Replace illustrative optimization headers with real selected-session blocks, showing the first 50 Unicode characters and full character counts before and after selected removals.
