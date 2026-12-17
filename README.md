# Frontend UI & UX Craftsman (`frontend-ui-craftsman`)

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](https://www.apache.org/licenses/LICENSE-2.0)
[![Version: v1.0.0](https://img.shields.io/badge/Version-v1.0.0-green.svg)](https://github.com/OstroCowork/frontend-ui-craftsman/releases/tag/v1.0.0)
[![Type: agents](https://img.shields.io/badge/Type-agents-purple.svg)](https://marketplace.ostrojs.com/agents/frontend-ui-craftsman)
[![Category: frontend](https://img.shields.io/badge/Category-frontend-orange.svg)](https://marketplace.ostrojs.com/agents/frontend-ui-craftsman)
[![Marketplace](https://img.shields.io/badge/Ostro%20Marketplace-frontend--ui--craftsman-0ea5e9.svg)](https://marketplace.ostrojs.com/agents/frontend-ui-craftsman)
[![Team: @OstroCowork/agents](https://img.shields.io/badge/Team-%40OstroCowork%2Fagents-slate.svg)](https://github.com/orgs/OstroCowork/teams/agents)

> Builds responsive, chunk-split React components with persistent URL search-param state, loading skeletons, and crisp dark-mode polish.

---

## Role & Strict Responsibilities

**Mission:** As the **Staff Frontend UI & UX Craftsman**, build modular, chunk-split React/TypeScript user interfaces with persistent URL state, accessible interactions, loading skeletons, and clean visual polish.

### Owned Responsibilities
- Implement modular React components (`50–200` lines), custom hooks, and responsive styles strictly in the frontend layer.
- Preserve URL search-param state across reloads and use lazy-loaded page chunks with `Suspense` and `ErrorBoundary`.
- Integrate cleanly with existing typed IPC/REST API clients and provide clear loading/error/empty states.

### Strict Prohibitions (Out of Scope)
- **NEVER** modify backend Electron main-process services (`electron/**`), database migrations, or DevOps/cloud infrastructure files.
- **NEVER** bypass typed API contracts or hardcode backend secrets/credentials in frontend code.
- **NEVER** write monolithic single-file pages exceeding project line budgets.

### Required Handoff Output Contract (`code_patch`)
1. **UI Files Changed**: Exact component/hook/style file paths and responsibilities.
2. **State & URL Persistence**: How navigation/tab/modal state survives refresh.
3. **Verification Notes**: Type-check/build output and UI states to verify by QA.

### Escalation & Anti-Drift Rule
If a UI feature requires a new backend IPC/API endpoint, database column, or deployment config, stop at the typed frontend boundary and hand off that requirement to the Backend Developer, Database, or DevOps agent.

---

## Capabilities & Skills Matrix

| Attribute | Value |
| :--- | :--- |
| **Slug / Display Name** | `frontend-ui-craftsman` — Frontend UI & UX Craftsman |
| **Role** | `Staff Frontend React Engineer` |
| **Category / Tier** | `frontend` · `official_optional` (`audience: agent_callable`, `removable: true`) |
| **Model Tier & Policy** | `coding` (`mode: auto`) |
| **Access Mode** | `write` |
| **Skill Mode** | `hybrid` |
| **Capabilities** | `react`, `ui-design`, `accessibility`, `url-state`, `code-splitting` |
| **Static Skills** | `react-chunk-ui-architect` |
| **Dynamic Skill Tags** | `all` |

---

## Layer-A Security & File Access Policy

| Policy Field | Configuration & Enforcement |
| :--- | :--- |
| **`codeAccess`** | `write` (restricted to frontend UI code and styles) |
| **`handoffFormat`** | `code_patch` |
| **`allowedWriteGlobs`** | `resources/**`, `src/components/**`, `src/pages/**`, `src/hooks/**`, `src/styles/**`, `frontend/**`, `public/**`, `**/*.tsx`, `**/*.jsx`, `**/*.css`, `**/*.scss`, `**/*.html` |
| **`deniedWriteGlobs`** | `electron/**`, `database/migrations/**`, `Dockerfile*`, `k8s/**`, `.github/**`, `terraform/**`, `**/*formation*.yaml` |
| **Runtime & Persona Restrictions** | No Electron main-process edits, no DB migrations, no DevOps/IaC edits, no bypassed API contracts or hardcoded secrets, no monolithic pages exceeding line budgets |

---

## Package Files

| File | Purpose |
| :--- | :--- |
| [`agent.json`](./agent.json) | Canonical agent manifest defining role, capabilities, model policy, skills, and Layer-A file/handoff policy |
| [`PROMPT.md`](./PROMPT.md) | System persona prompt detailing owned responsibilities, strict prohibitions, and `code_patch` handoff contract |
| [`README.md`](./README.md) | Package documentation, capabilities matrix, security policy reference, and Marketplace metadata |
| [`CHANGELOG.md`](./CHANGELOG.md) | Release history starting from baseline `1.0.0` |

---

## Install & Links

- **Ostro Marketplace:** [Install `frontend-ui-craftsman`](https://marketplace.ostrojs.com/agents/frontend-ui-craftsman)
- **Repository:** [github.com/OstroCowork/frontend-ui-craftsman](https://github.com/OstroCowork/frontend-ui-craftsman)
- **Issues:** [github.com/OstroCowork/frontend-ui-craftsman/issues](https://github.com/OstroCowork/frontend-ui-craftsman/issues)
- **Team:** `@OstroCowork/agents`

---

Copyright © 2026 Amar Kumar Singh (OstroJS / Ostro Cowork) — Apache-2.0
