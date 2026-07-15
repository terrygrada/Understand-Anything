# Understand Anything

## Project Overview
An open-source tool combining LLM intelligence + static analysis to produce interactive dashboards for understanding codebases. It ships as a **multi-platform plugin** (Claude Code, Cursor, Copilot, opencode, codex, etc.): a set of slash-command skills + subagents that scan a repository, build a JSON **knowledge graph** in `.understand-anything/`, and render it as an interactive web dashboard.

## Prerequisites
- Node.js >= 22 (developed on v24)
- pnpm >= 10 (pinned via `packageManager` field in root `package.json`)

## Repository Layout
Monorepo with pnpm workspaces (`pnpm-workspace.yaml` globs `understand-anything-plugin`, `understand-anything-plugin/packages/*`, and `homepage`).

- **understand-anything-plugin/** — the distributed plugin; contains all analysis source:
  - **packages/core** (`@understand-anything/core`) — browser/Node shared analysis engine
  - **packages/dashboard** (`@understand-anything/dashboard`) — React + TypeScript web dashboard
  - **src/** (`@understand-anything/skill`) — TypeScript helpers backing the runtime skills (context/diff/explain/onboard builders, `understand-chat`); tests in `src/__tests__/`
  - **skills/** — skill definitions (the `SKILL.md` prompts + bundled scripts) for each slash command
  - **agents/** — subagent prompt definitions dispatched during the pipeline
  - **hooks/** — `hooks.json` + `auto-update-prompt.md` for commit-time / session-start graph refresh
- **tests/skill/** — skill/pipeline tests kept **outside** the plugin so they don't ship in the marketplace bundle; picked up by the repo-root `vitest.config.ts`
- **scripts/** — repo utilities (e.g. `generate-large-graph.mjs`); not part of the production pipeline
- **homepage/** — Astro marketing site (`homepage` workspace; deployed via `.github/workflows/deploy-homepage.yml`)
- **READMEs/** — translated READMEs (`README.zh-CN.md`, `README.ja-JP.md`, etc.)
- **docs/superpowers/** — design specs and dated implementation plans (historical context for features)
- **.claude-plugin / .cursor-plugin / .copilot-plugin** — per-platform plugin manifests (`plugin.json`); the Claude marketplace entry lives in `.claude-plugin/marketplace.json`

## packages/core
The engine. Uses **subpath exports** (`.`, `./search`, `./types`, `./schema`, `./languages`) so the browser dashboard can import type/search/schema logic without pulling in Node.js modules. Notable areas under `src/`:
- **types.ts / schema.ts** — `KnowledgeGraph` types + Zod validation (`validateGraph`, `sanitizeGraph`, `autoFixGraph`)
- **analyzer/** — `graph-builder`, `llm-analyzer` (prompt builders + response parsers), `normalize-graph`, `layer-detector`, `tour-generator`, `language-lesson`
- **languages/** — pluggable language + framework registries. `configs/` holds 40+ language configs (code and non-code: `python`, `go`, `rust`, `dockerfile`, `terraform`, `graphql`, `kubernetes`, `github-actions`, `sql`, `markdown`, …); `frameworks/` holds framework detectors (`django`, `flask`, `fastapi`, `express`, `nextjs`, `react`, `vue`, `rails`, `spring`, `gin`)
- **plugins/** — `tree-sitter-plugin`, `PluginRegistry`, `discovery` (plugin config), and `parsers/` for non-code files (Markdown, YAML, JSON, TOML, env, Dockerfile, SQL, GraphQL, Protobuf, Terraform, Makefile, Shell)
- **Incremental-update engine** — `fingerprint.ts` (per-file structural fingerprints), `change-classifier.ts` (`classifyUpdate`: NONE / COSMETIC / STRUCTURAL / FULL), `staleness.ts`, `persistence/`
- **search** — `search.ts` (Fuse.js `SearchEngine`) and `embedding-search.ts` (`SemanticSearchEngine`, cosine similarity)
- **ignore** — `ignore-filter.ts` (`.understandignore` handling, gitignore-style) + `ignore-generator.ts`

## packages/dashboard
React 19 + Vite + TailwindCSS v4 + Zustand; graph rendering via `@xyflow/react` (React Flow) with Dagre/ELK/d3-force layout and Graphology (Louvain communities).
- **Dark luxury theme:** deep blacks (`#0a0a0a`), gold/amber accents (`#d4a574`), DM Serif Display typography. A full theme system lives in `src/themes/` (`ThemeContext`, presets, `theme-engine`) with a `ThemePicker`.
- **Graph-first layout:** ~75% graph + 360px right sidebar. No ChatPanel or Monaco Editor.
- **Sidebar tabs:** `Info` (ProjectOverview default → NodeInfo when a node is selected → LearnPanel in Learn persona) and `Files` (FileExplorer tree built from the structural graph).
- **Multiple graph views:** `GraphView` (architecture), `DomainGraphView` (business-domain flow), `KnowledgeGraphView` (wiki knowledge graph). Layer/domain clustering nodes, path finder, filter panel, export menu.
- **Code viewer:** prism-react-renderer viewer that slides up on file-node click; expands to a full-screen modal. Source is fetched from the dev server's `/file-content.json` endpoint, gated by an access token (`TokenGate`) + a graph-derived path allowlist.
- **i18n:** `src/locales/` + `I18nContext` (en, zh, zh-TW, ja, ko, ru). **Mobile:** dedicated `MobileLayout` / `MobileDrawer` / `MobileBottomNav` and `useIsMobile`.
- Schema validation runs on graph load, surfacing a `WarningBanner` on errors.
- Dashboard-side utils tests live under `packages/dashboard/**/__tests__` and run via the root `pnpm test`.

## Skills (slash commands)
Defined under `understand-anything-plugin/skills/*/SKILL.md`:
- **/understand** — the main pipeline; scans a codebase and produces `.understand-anything/knowledge-graph.json`. Flags: `--full`, `--auto-update` / `--no-auto-update`, `--review`, `--language <lang>`, or a directory path. Auto-triggers `/understand-dashboard` on success.
- **/understand-dashboard** — launches the interactive dashboard dev server for the current graph.
- **/understand-chat** — answer questions about the codebase from the knowledge graph.
- **/understand-diff** — analyze a git diff / PR against the graph (changed components, risks).
- **/understand-explain** — deep-dive explanation of a file/function/module.
- **/understand-onboard** — generate a new-hire onboarding guide from the graph.
- **/understand-domain** — extract business-domain knowledge → `domain-graph.json` + horizontal flow view (standalone or derived from an existing graph).
- **/understand-knowledge** — analyze a Karpathy-pattern LLM wiki into a knowledge graph (entity extraction, implicit relationships, topic clustering).

## Agents (subagents)
Prompt definitions in `understand-anything-plugin/agents/`, dispatched by the skills:
- **project-scanner** — file inventory, language/framework detection, import map, complexity estimate
- **file-analyzer** — per-batch structural + LLM semantic analysis → graph nodes/edges
- **assemble-reviewer** — reviews `merge-batch-graphs.py` output, recovers dropped nodes/edges, fills cross-batch gaps
- **architecture-analyzer** — assigns every file node to exactly one architectural layer
- **tour-builder** — 5–15 step pedagogical guided tour
- **graph-reviewer** — full LLM validation pass (used with `--review`)
- **domain-analyzer** — business domains, flows, and process steps → `domain-graph.json`
- **article-analyzer** — markdown/wiki entity + relationship extraction (for `/understand-knowledge`)
- **knowledge-graph-guide** — helps users query/understand an existing graph

## Analysis Pipeline (`/understand`)
Seven phases; the skill orchestrates subagents and bundled scripts. Agents write intermediate results to `.understand-anything/intermediate/` **on disk** (not returned to context); temp files go to `.understand-anything/tmp/`.
- **Phase 0 — Pre-flight:** resolve `PROJECT_ROOT` (with git **worktree redirect** to the main checkout — see Gotchas), ensure core is built, decide full vs. incremental via commit hash + fingerprints, merge any subdomain graphs.
- **Phase 0.5 — Ignore config:** generate/confirm `.understand-anything/.understandignore`.
- **Phase 1 — Scan** (`scan-project.mjs` + project-scanner): file inventory, languages, frameworks, import map.
- **Phase 1.5 — Batch** (`compute-batches.mjs`): semantic batching of files.
- **Phase 2 — Analyze** (file-analyzer, up to 5 concurrent): per-batch nodes/edges. Output is named strictly `batch-<i>.json` / `batch-<i>-part-<k>.json`, then merged by `merge-batch-graphs.py` into `assembled-graph.json`.
- **Phase 3 — Assemble review** (assemble-reviewer).
- **Phase 4 — Architecture** (architecture-analyzer): layer assignment, with per-language (`languages/*.md`), per-framework (`frameworks/*.md`), and per-locale (`locales/*.md`) prompt context injection.
- **Phase 5 — Tour** (tour-builder).
- **Phase 6 — Review:** inline deterministic Node validation by default, or full LLM graph-reviewer with `--review`.
- **Phase 7 — Save:** write `knowledge-graph.json`, then **build fingerprints baseline BEFORE `meta.json`** (see Gotchas), write `meta.json`, clean up intermediate/tmp, auto-launch the dashboard.

Bundled skill scripts live next to `skills/understand/SKILL.md`: `scan-project.mjs`, `extract-structure.mjs`, `extract-import-map.mjs`, `compute-batches.mjs`, `merge-batch-graphs.py`, `merge-subdomain-graphs.py`, `build-fingerprints.mjs`.

### Incremental updates & hooks
- Incremental path re-analyzes only files changed since the recorded commit hash (`git diff <lastCommit>..HEAD`), prunes stale nodes/edges, and re-merges. Architecture is always re-run on the full node set.
- **hooks/hooks.json** wires two refresh triggers, both gated on `autoUpdate: true` in `.understand-anything/config.json`:
  - **PostToolUse (Bash):** on `git commit|merge|cherry-pick|rebase`, instructs the agent to run `hooks/auto-update-prompt.md`.
  - **SessionStart:** if `meta.json.gitCommitHash` != current `HEAD`, prompts an incremental update.

## Output artifacts (`.understand-anything/` in the analyzed project)
- **knowledge-graph.json** — the graph (nodes, edges, layers, tour, project metadata). 13 node types, 26 edge types (see the schema table in `skills/understand/SKILL.md`).
- **meta.json** — `lastAnalyzedAt`, `gitCommitHash`, `version`, `analyzedFiles` (drives staleness detection).
- **config.json** — `autoUpdate`, `outputLanguage`.
- **.understandignore** — gitignore-style exclusions for analysis.
- **domain-graph.json** — from `/understand-domain`.
- `intermediate/` and `tmp/` are transient and removed after a successful run.

## Key Commands
- `pnpm install` — install all dependencies
- `pnpm build` — build every workspace package (`pnpm -r build`)
- `pnpm --filter @understand-anything/core build` — build core
- `pnpm --filter @understand-anything/core test` — run core tests (core owns its own `vitest.config.ts`)
- `pnpm --filter @understand-anything/skill build` — build the skill/plugin TS
- `pnpm test` — run all non-core tests via root `vitest.config.ts` (skill tests in `tests/skill/`, `src/**`, dashboard utils)
- `pnpm --filter @understand-anything/dashboard build` — build the dashboard
- `pnpm dev:dashboard` — start the dashboard dev server
- `pnpm lint` — run ESLint across the repo

## CI
`.github/workflows/ci.yml` runs on every PR (Node 22 + pnpm): `pnpm install` → `pnpm lint` → build core → build skill → test core → `pnpm test`. All must pass. `deploy-homepage.yml` builds/deploys the Astro homepage.

## Conventions
- TypeScript strict mode everywhere; avoid `any` (use `unknown`); `no-unused-vars` allows `_`-prefixed names (see `eslint.config.mjs`).
- ESM modules (`"type": "module"`).
- Vitest for testing; tests in `__tests__/` dirs or `*.test.ts` / `*.test.mjs`.
- Conventional-commit style messages (`feat:`, `fix:`, `docs:`, `chore:`, …); feature branches like `feat/…`, `fix/…`, `docs/…`.
- Core uses subpath exports (`./search`, `./types`, `./schema`, `./languages`) to keep Node-only code out of the browser bundle.
- Knowledge graph JSON lives in the analyzed project's `.understand-anything/` directory.
- Node IDs are prefixed by type (`file:`, `function:<path>:<name>`, `class:…`, `config:`, `document:`, `service:`, `table:`, `endpoint:`, `pipeline:`, `schema:`, `resource:`, `module:`, `concept:`).

## Gotchas
- **tree-sitter:** uses `web-tree-sitter` (WASM), not native `tree-sitter` — native bindings fail on darwin/arm64 + Node 24.
- **Dashboard imports:** the dashboard must import only from core's browser-safe subpaths (`./search`, `./types`, `./schema`), never the main entry (`.`) which pulls in Node.js modules.
- **Agent `model` field:** omitted from agent frontmatter so each platform falls back to its configured default. `inherit` was a Claude-only keyword that opencode (and similar tools) treated as a literal model id and rejected with `ProviderModelNotFoundError` (#167).
- **Worktree redirect:** `/understand` writes to the **main** repo root when run inside a git worktree, because Claude Code worktrees are ephemeral and would destroy `.understand-anything/` (#133). Override with `UNDERSTAND_NO_WORKTREE_REDIRECT=1`.
- **Fingerprints before `meta.json`:** Phase 7 must build the fingerprint baseline before writing `meta.json`; otherwise auto-update sees a new commit hash with no baseline, classifies every file STRUCTURAL, and escalates to a full rebuild on every commit (#152).
- **Batch output naming:** file-analyzer outputs must be named `batch-<i>.json` / `batch-<i>-part-<k>.json` — the merge script's regex silently drops any other name, losing all nodes/edges in that file.

## Scripts
- `scripts/generate-large-graph.mjs` — generates a fake knowledge graph for performance testing (e.g. large-graph layout). Writes to `.understand-anything/knowledge-graph.json`. Usage: `node scripts/generate-large-graph.mjs [nodeCount]` (default 3000). Not part of the production pipeline.

## Versioning
When pushing to remote, bump the version in **all five** of these files (keep them in sync — currently `2.7.5`):
- `understand-anything-plugin/package.json` → `"version"`
- `understand-anything-plugin/.claude-plugin/plugin.json` → `"version"`
- `.claude-plugin/plugin.json` → `"version"`
- `.cursor-plugin/plugin.json` → `"version"`
- `.copilot-plugin/plugin.json` → `"version"`

Note: `.claude-plugin/marketplace.json` does **not** carry a version — the `plugins[]` entry only supports `name` and `source`, and adding other fields causes marketplace schema validation failures. (`packages/core` and `packages/dashboard` keep their own independent `0.1.0` package versions.)

## Testing Local Plugin Changes

Claude Code caches installed plugins at `~/.claude/plugins/cache/understand-anything/understand-anything/<version>/`. Symlinks don't work because Claude's Search/Glob tools can't follow them. To test local changes:

1. **Build the packages:**
   ```bash
   pnpm --filter @understand-anything/core build
   pnpm --filter @understand-anything/skill build
   ```

2. **Find the installed version** (must match what the marketplace currently serves):
   ```bash
   ls ~/.claude/plugins/cache/understand-anything/understand-anything/
   ```

3. **Copy your local plugin into the cache**, replacing `<VERSION>` with the version from step 2:
   ```bash
   rm -rf ~/.claude/plugins/cache/understand-anything/understand-anything/<VERSION>
   cp -R ./understand-anything-plugin ~/.claude/plugins/cache/understand-anything/understand-anything/<VERSION>
   ```

4. **Start a fresh Claude Code session** (existing sessions cache the old prompts in context).

5. **Run `/understand --full`** in the target project to verify.

**Re-sync after further changes:**
```bash
pnpm --filter @understand-anything/core build && \
cp -R ./understand-anything-plugin/* ~/.claude/plugins/cache/understand-anything/understand-anything/<VERSION>/
```

**To revert to upstream:** Uninstall and reinstall the plugin from the marketplace — it repopulates the cache from the upstream repo.
