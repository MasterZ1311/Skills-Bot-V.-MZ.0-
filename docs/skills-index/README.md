# Skills Directory

This directory lists all **10,798 unique canonical skills** (across 14 functional domains, totaling 11,202 domain entries with some skills appearing in multiple domains) distilled from **16,306 raw `SKILL.md` files** across **68 system roots**.

## Using Local & On-Demand Remote Skills

- **Invoke a canonical skill directly:** Use `@<skill-id>` or load its full `SKILL.md` and companion scripts/references:
  ```powershell
  node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" --load "<skill-id>"
  ```
- **Resolve skills for a task:**
  ```powershell
  node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" --resolve "<task description>" --include-body --json
  ```
- **Access 11,248 on-demand remote skills:** Search the remote ecosystem catalog and install any needed skill globally:
  ```powershell
  node "C:\Users\sivak\.gemini\config\skills\skill-catalog\scripts\search.js" "<query>" --include-remote
  npx skills add <owner/repo> --skill <name> -g -y
  ```

## Functional Domains

| Category | Skills | Aliases |
| :--- | ---: | :--- |
| [AI, Machine Learning & Data Science](ai-ml-data-science.md) | 928 | `ai`, `ml`, `llm`, `prompt`, `rag`, `pytorch`, `cuda`, `data`, `analytics`, `science`, `bio`, `chem`, `genomics` |
| [Backend & APIs](backend-apis.md) | 1,456 | `backend`, `be`, `api`, `node`, `fastapi`, `django`, `spring`, `rust`, `go`, `sql`, `java`, `csharp`, `cpp`, `python` |
| [Cybersecurity, Pentesting & Auditing](cybersecurity-auditing.md) | 573 | `security`, `pentest`, `audit`, `exploit`, `owasp`, `sec`, `auth`, `cyber` |
| [Debugging & Code Quality](debugging-code-quality.md) | 714 | `debug`, `debugging`, `fix`, `rca`, `review`, `refactor`, `diagnostics`, `quality` |
| [DevOps & Cloud Infrastructure](devops-cloud-infra.md) | 856 | `devops`, `cloud`, `aws`, `azure`, `gcp`, `docker`, `kubernetes`, `k8s`, `infra`, `cicd`, `terraform` |
| [Documentation, Productivity & Agent Workflows](documentation-agent-workflows.md) | 3,349 | `docs`, `doc`, `agent`, `swarm`, `workflow`, `office`, `pdf`, `excel`, `notion`, `plugin`, `antigravity` |
| [E-Commerce, Marketing & SEO](ecommerce-marketing-seo.md) | 428 | `marketing`, `seo`, `copy`, `sales`, `shopify`, `growth`, `ads`, `ecommerce`, `cro` |
| [Frontend Engineering](frontend-engineering.md) | 509 | `frontend`, `fe`, `web`, `react`, `vue`, `nextjs`, `typescript`, `javascript`, `winui` |
| [Game Development & 3D Graphics](game-dev-3d-graphics.md) | 276 | `game`, `games`, `unity`, `unreal`, `godot`, `threejs`, `3d`, `shader`, `graphics` |
| [Mobile & Cross-Platform Development](mobile-cross-platform.md) | 280 | `mobile`, `ios`, `swift`, `android`, `flutter`, `compose`, `react-native` |
| [Product, Strategy & Project Management](product-strategy-management.md) | 283 | `product`, `pm`, `roadmap`, `strategy`, `backlog`, `agile`, `scrum` |
| [System Architecture & Design Patterns](system-architecture.md) | 301 | `architecture`, `system-design`, `ddd`, `c4`, `arch`, `distributed`, `patterns` |
| [Testing, QA & Automation](testing-qa-automation.md) | 552 | `test`, `testing`, `qa`, `vitest`, `playwright`, `e2e`, `unit-test`, `tdd`, `pytest` |
| [UI & UX Design](ui-ux-design.md) | 697 | `design`, `ui`, `ux`, `theme`, `css`, `colors`, `styling`, `figma`, `layout`, `a11y` |

**Total Domain Entries:** 11,202 | **Unique Canonical Skills:** 10,798
