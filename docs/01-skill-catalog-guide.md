# Skill Catalog Guide (v4.1.0 Universal Edition)

> Unified system-wide skill discovery, context-aware resolution, and execution across every AI tool and plugin on your machine.

---

## Overview

The **Skill Catalog (v4.1.0 Universal Edition)** is a high-speed, context-aware skill resolver and execution oracle powered by an **SQLite FTS5 + Exact Index** with **<15ms query latency**.

Instead of limiting your AI assistant to a single directory, `skill-catalog` dynamically discovers, deduplicates, and indexes skills across your entire system:

| Metric | Value |
|---|---|
| **Engine** | SQLite FTS5 + Exact Index (`<15ms` latency) |
| **Unique Canonical Skills** | **10,798** |
| **Raw `SKILL.md` Files Scanned** | **16,306** |
| **Discovered System Roots** | **68** |
| **On-Demand Remote Catalog** | **11,248** skills (`.skill-sets-catalog/catalog.json`) |

---

## 7-Tier Source Precedence & Where Skills Live

When multiple copies of a skill exist across different tools or directories, `skill-catalog` resolves conflicts using a strict **7-tier precedence order** (highest to lowest):

| Tier | Source Type | Locations Covered |
| :--- | :--- | :--- |
| **1 (Highest)** | `workspace` | Live-scanned at query time from `<workspace>/.agents/skills`, `.agent/skills`, `.gemini/skills`, `.claude/skills`, `.cursor/skills`, `.codex/skills`, `.github/skills`, plus `skills.json` / `plugins.json` |
| **2** | `global` / `gemini` / `antigravity` | `~/.gemini/config/skills` (including symlinks/junctions & nested sub-skills), `~/.gemini/skills`, `~/.gemini/antigravity/skills`, `~/.gemini/config/skills.json` |
| **3** | `plugin` / `builtin` | `~/.gemini/config/plugins/*` (active Antigravity plugins such as `android-cli-plugin`, `chemistry`, `genomics`, `google-antigravity-sdk`, `scientific-literature`, `structural-biology`) & `~/.gemini/antigravity/builtin/skills` (`run-workflow`, `agy-customizations`, `native_swarm`, `generative_ui`, etc.) |
| **4** | `agents` / `codex` / `copilot` / `claude` / `android-cli` | `~/.agents/skills`, `~/.codex/skills`, `~/.codex/vendor_imports/skills`, `~/.copilot/skills`, `~/.claude/skills`, `~/.android/cli/skills` |
| **5** | `tool-dir` / `extra` | Auto-discovered `~/.*/skills` & `~/.config/*/skills` across 50+ AI tools (Windsurf, Continue, Goose, Roo, Kiro, OpenHands, Kilocode, etc.), plus custom paths registered via `--add-root` or `SKILL_CATALOG_EXTRA_ROOTS` |
| **6** | `marketplace-cache` | Latest semver version per cached plugin under `~/.gemini/antigravity/cache/marketplaces` |
| **7 (Fallback)** | `remote` | `.skill-sets-catalog/catalog.json` (**11,248** on-demand skills via `--include-remote` or automatic zero-hit fallback) |

---

## Using `/skill-catalog` (Mode A & Mode B)

When you invoke `/skill-catalog` in your AI assistant, it operates in one of two modes depending on your request:

### Mode A: Problem Solving with Context *(Default)*

Used whenever you provide a task, problem, error, codebase, or goal. The agent completes the full **resolve → load → execute → report** loop without stopping at a list of recommendations:

1. **Resolve & Load in One Call**: Query the catalog with `--resolve`, `--context`, `--workspace`, and `--include-body --json` so the top skill's `SKILL.md` is embedded immediately:
   ```powershell
   node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" --resolve "<task description>" --context "<extra context>" --workspace "<project_dir>" --include-body --json
   ```
2. **Load Companion Skills (if needed)**: If a secondary phase requires another skill, load it via `--load "<skill-id-or-name>"` or read its returned `path` (along with any `companions.scripts` or `companions.references`).
3. **Execute Directly**: Follow the loaded skill's instructions, tools, MCPs/sidecars, scripts, and verification rules to solve the problem.
4. **Report Transparently**: Briefly state which skill(s) and source root(s) were applied alongside the solution.
5. **On-Demand Fallback**: If no local skill matches and `remoteSuggestions` returns a skill from `.skill-sets-catalog`, surface the `npx skills add ...` command to install it.

### Mode B: Discovery & Inspection

Used when you explicitly ask to search, list, inspect roots, or check catalog health without solving a task:

```powershell
# Search across all 68 system roots with full metadata
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" "<query>" --detail

# List all discovered system roots
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" --roots

# Check index health, skill counts, and category breakdown
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" --stats
```

---

## Complete CLI Reference & Indexing

All catalog scripts live in `C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\`.

### Search & Resolution (`search.js`)

```powershell
# Context-aware resolution (primary entry point for solving problems)
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" --resolve "<problem>" --context "<stack/errors>" --workspace "<dir>" --include-body --json

# Directly load a skill's full SKILL.md + companion scripts/references
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" --load "<skill-id-or-name>"
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" --load "<skill-id-or-name>" --json

# Search across all system roots (with optional source or category filter)
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" "<query>" --detail
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" "<query>" --source plugin --json
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" "<query>" -c <category_or_alias>

# Multi-facet recommendations (primary + cross-domain companion skills)
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" --recommend "<task>" --include-body

# Include the 11,248 on-demand remote skills in search results
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" "<query>" --include-remote

# Run incremental indexing before searching
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" "<query>" --sync

# Inspect coverage and discovered roots
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" --stats
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" --roots
```

#### `search.js` Flags

| Flag | Alias | Description |
|---|---|---|
| `--resolve <task>` | `-x`, `--solve` | Context-aware skill stack selection using task, `--context`, and live workspace stack/skills |
| `--load <name\|id\|path>` | — | Directly retrieves a skill's `SKILL.md` body and `scripts/` / `references/` inventory |
| `--recommend <task>` | `-r` | Primary + cross-domain companion skill recommendation |
| `--workspace <dir>` | `-w` | Active workspace path for live project skill discovery and stack detection (auto-detects CWD) |
| `--context <text>` | — | Extra contextual clues (frameworks, error messages, file types, target platform) |
| `--source <type>` | — | Restrict results to a source (`workspace`, `global`, `gemini`, `antigravity`, `plugin`, `builtin`, `agents`, `codex`, `codex-curated`, `copilot`, `claude`, `android-cli`, `marketplace-cache`, `tool-dir`) |
| `--category <name\|alias>` | `-c` | Filter by one of the 14 functional domains or 75+ aliases |
| `--include-body` | — | Embed full `SKILL.md` content in `--resolve` / `--recommend` output |
| `--include-remote` | `--remote` | Also search `.skill-sets-catalog/catalog.json` for installable on-demand skills |
| `--sync` | — | Run incremental indexing before executing the query |
| `--limit <n>` | `-l` | Limit number of returned results |
| `--detail` | `-d` | Show full metadata and file paths in terminal output |
| `--json` | `-j` | Output structured JSON |
| `--stats` | `-s` | Print catalog health, source breakdown, and category counts |
| `--roots` | — | List all discovered system roots |
| `--help` | `-h` | Show CLI help |

### Indexing & Custom Roots (`index_skills.js`)

Run `index_skills.js` whenever you install new skills, enable plugins, or add custom skill directories:

```powershell
# Fast incremental delta sync across all discovered system roots
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\index_skills.js"

# Permanently register an extra custom skill directory
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\index_skills.js" --add-root "D:\MySkills"

# Force a full index rebuild from scratch
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\index_skills.js" --rebuild
```

You can also set the `SKILL_CATALOG_EXTRA_ROOTS` environment variable (semicolon-separated on Windows, colon-separated on POSIX) before running `index_skills.js`.

---

## The 14 Functional Domains

Every indexed skill is classified into one or more of **14 core functional domains**. Browse the full domain index in [skills-index/README.md](skills-index/README.md) or jump directly to a category:

| Domain | Skills | Aliases | Flagship Skills | Index |
|---|---:|---|---|---|
| **UI & UX Design** | 697 | `design`, `ui`, `ux`, `theme`, `css`, `colors`, `styling`, `figma`, `layout`, `a11y` | `ui-ux-pro-max`, `frontend-design`, `tailwind-design-system`, `dark-mode-design`, `design-critique` | [ui-ux-design.md](skills-index/ui-ux-design.md) |
| **Frontend Engineering** | 509 | `frontend`, `fe`, `web`, `react`, `vue`, `nextjs`, `typescript`, `javascript`, `winui` | `react-expert`, `nextjs-app-router`, `typescript-expert`, `vue-expert`, `tanstack-query`, `winui-app` | [frontend-engineering.md](skills-index/frontend-engineering.md) |
| **Backend & APIs** | 1,456 | `backend`, `be`, `api`, `node`, `fastapi`, `django`, `spring`, `rust`, `go`, `sql`, `java`, `csharp`, `cpp`, `python` | `backend-architect`, `fastapi-patterns`, `java-springboot`, `csharp-expert`, `cpp-pro`, `golang-pro`, `rust-engineer`, `drizzle-orm` | [backend-apis.md](skills-index/backend-apis.md) |
| **Debugging & Code Quality** | 714 | `debug`, `debugging`, `fix`, `rca`, `review`, `refactor`, `diagnostics`, `quality` | `systematic-debugging`, `agent-debugging-specialist`, `clean-code`, `code-review-excellence`, `performance-profiler` | [debugging-code-quality.md](skills-index/debugging-code-quality.md) |
| **System Architecture** | 301 | `architecture`, `system-design`, `ddd`, `c4`, `arch`, `distributed`, `patterns` | `architect-review`, `domain-driven-design`, `event-driven-architecture`, `c4-architecture`, `adr-drafting` | [system-architecture.md](skills-index/system-architecture.md) |
| **DevOps & Cloud Infra** | 856 | `devops`, `cloud`, `aws`, `azure`, `gcp`, `docker`, `kubernetes`, `k8s`, `infra`, `cicd`, `terraform` | `docker-expert`, `kubernetes-architect`, `terraform`, `aws-well-architected-review`, `ci-cd-pipeline-builder` | [devops-cloud-infra.md](skills-index/devops-cloud-infra.md) |
| **Cybersecurity & Auditing** | 573 | `security`, `pentest`, `audit`, `exploit`, `owasp`, `sec`, `auth`, `cyber` | `security-reviewer`, `owasp-top-10-testing`, `api-security-testing`, `threat-modeling-expert` | [cybersecurity-auditing.md](skills-index/cybersecurity-auditing.md) |
| **AI, ML, Data & Science** | 928 | `ai`, `ml`, `llm`, `prompt`, `rag`, `pytorch`, `cuda`, `data`, `analytics`, `science`, `bio`, `chem`, `genomics` | `rag-architect`, `prompt-engineering-patterns`, `llm-app-patterns`, `pytorch-patterns`, `biomolecular-structure-viewer`, `rdkit-general` | [ai-ml-data-science.md](skills-index/ai-ml-data-science.md) |
| **Mobile & Cross-Platform** | 280 | `mobile`, `ios`, `swift`, `android`, `flutter`, `compose`, `react-native` | `android-jetpack-compose-expert`, `android-cli`, `flutter-expert`, `react-native`, `swiftui-expert-skill` | [mobile-cross-platform.md](skills-index/mobile-cross-platform.md) |
| **Testing & QA** | 552 | `test`, `testing`, `qa`, `vitest`, `playwright`, `e2e`, `unit-test`, `tdd`, `pytest` | `tdd-workflow`, `playwright-expert`, `vitest-skill`, `jest-skill`, `pytest-skill`, `k6-load-testing` | [testing-qa-automation.md](skills-index/testing-qa-automation.md) |
| **Product & Strategy** | 283 | `product`, `pm`, `roadmap`, `strategy`, `backlog`, `agile`, `scrum` | `product-manager-toolkit`, `user-story-mapping`, `prioritization-frameworks` | [product-strategy-management.md](skills-index/product-strategy-management.md) |
| **E-Commerce, Marketing & SEO** | 428 | `marketing`, `seo`, `copy`, `sales`, `shopify`, `growth`, `ads`, `ecommerce`, `cro` | `seo-aeo-best-practices`, `landing-page-conversion-audit`, `copywriting`, `shopify-expert` | [ecommerce-marketing-seo.md](skills-index/ecommerce-marketing-seo.md) |
| **Game Dev & 3D Graphics** | 276 | `game`, `games`, `unity`, `unreal`, `godot`, `threejs`, `3d`, `shader`, `graphics` | `threejs-skills`, `unity-developer`, `godot-gdscript-patterns`, `shader-programming-glsl` | [game-dev-3d-graphics.md](skills-index/game-dev-3d-graphics.md) |
| **Docs, Productivity & Agent Workflows** | 3,349 | `docs`, `doc`, `agent`, `swarm`, `workflow`, `office`, `pdf`, `excel`, `notion`, `plugin`, `antigravity` | `readme-best-practices`, `api-documentation-generator`, `pdf-conversion-router`, `swarm-orchestration`, `run-workflow`, `agy-customizations`, `google-antigravity-sdk` | [documentation-agent-workflows.md](skills-index/documentation-agent-workflows.md) |

---

## Where and How to Download Skills

### 1. Antigravity Awesome Skills CLI

Install the core community library for your preferred AI coding assistant:

```bash
# Antigravity IDE (installs to ~/.agents/skills/)
npx antigravity-awesome-skills -- antigravity

# Claude Code (installs to ./.claude/skills/)
npx antigravity-awesome-skills -- claude

# Cursor (installs to ./.cursor/skills/)
npx antigravity-awesome-skills -- cursor

# Gemini CLI (installs to ~/.gemini/skills/)
npx antigravity-awesome-skills -- gemini

# Codex CLI (installs to ~/.codex/skills/)
npx antigravity-awesome-skills -- codex

# Custom directory
npx antigravity-awesome-skills -- path ./my-skills
```

To avoid context overload, use filtered installs:

```bash
npx antigravity-awesome-skills --category development,backend --risk safe,none
npx antigravity-awesome-skills --category frontend --path ./.agents/skills
npx antigravity-awesome-skills --tags react,nextjs,typescript
```

### 2. Skills CLI / `skill-sets.md` Ecosystem (11,248+ On-Demand Skills)

Discover remote skills with `search.js "<query>" --include-remote` or browse [https://skill-sets.md/](https://skill-sets.md/), then install any skill globally on demand:

```bash
npx skills add <owner/repo> --skill <skill-name> -g -y
```

### 3. Antigravity Plugins & Marketplace

Official and partner plugins (`antigravity-plugins-official` and `antigravity-plugins-partners`) are installed and managed through the **Antigravity Plugins Manager**. Active plugins are automatically indexed from `~/.gemini/config/plugins/*`, and cached marketplace versions are indexed from `~/.gemini/antigravity/cache/marketplaces`.

### 4. Manual / Git Installation & Custom Roots

You can install any skill manually by placing its folder (containing `SKILL.md`) into:
- **Workspace-local**: `<workspace>/.agents/skills/<skill-name>/` (highest precedence, live-scanned at query time)
- **Global**: `~/.gemini/config/skills/<skill-name>/`

After adding local or global skills manually, synchronize the catalog index:

```powershell
# Incremental sync
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\index_skills.js"

# Or register a custom directory permanently
node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\index_skills.js" --add-root "D:\MySkills"
```
