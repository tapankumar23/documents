# Project Structure — `my_project`

**Scope / Intended Audience:** Repository layout and developer tooling for a TypeScript web app integrated with Claude agent tooling — intended for app developers and AI/tooling contributors.

```text
my_project/
│
├── CLAUDE.md
│
├── .claude/
│   ├── settings.json
│   ├── settings.local.json
│   │
│   ├── commands/
│   │   ├── review.md
│   │   ├── deploy.md
│   │   ├── test-all.md
│   │   └── bootstrap.md
│   │
│   ├── skills/
│   │   ├── code-review/
│   │   │   ├── SKILL.md
│   │   │   ├── scripts/
│   │   │   ├── references/
│   │   │   └── assets/
│   │   ├── text-writer/
│   │   │   └── SKILL.md
│   │   ├── security-audit/
│   │   │   └── SKILL.md
│   │   └── refactor/
│   │       └── SKILL.md
│   │
│   ├── agents/
│   │   ├── code-reviewer.yml
│   │   ├── test-writer.yml
│   │   ├── security-auditor.yml
│   │   └── devops-sre.yml
│   │
│   ├── plugins/
│   │   ├── manifest.json
│   │   └── my-plugin/
│   │
│   └── mcp.json
│
├── src/
│   ├── components/
│   │   ├── auth/
│   │   ├── dashboard/
│   │   └── shared/
│   ├── services/
│   │   ├── api.ts
│   │   ├── auth.ts
│   │   └── database.ts
│   ├── utils/
│   │   ├── logger.ts
│   │   ├── validators.ts
│   │   └── helpers.ts
│   ├── types/
│   │   └── index.ts
│   └── index.ts
│
├── tests/
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── docs/
│   ├── architecture.md
│   ├── api-reference.md
│   └── onboarding.md
│
├── scripts/
│   ├── setup.sh
│   ├── deploy.sh
│   └── seed-db.sh
│
├── package.json
├── tsconfig.json
├── .env.example
├── .gitignore
├── Dockerfile
└── README.md
```

---

## Directory Overview

### `.claude/`

Claude-specific configuration and AI tooling for the project.

| Path | Purpose |
| --- | --- |
| `settings.json` | Shared Claude settings committed to the repo |
| `settings.local.json` | Local overrides — not committed to version control |
| `commands/` | Custom slash commands available in Claude Code |
| `skills/` | Skill definitions that teach Claude specialised workflows |
| `agents/` | Agent persona configurations for task-specific Claude instances |
| `plugins/` | Plugin manifest and custom plugin implementations |
| `mcp.json` | MCP (Model Context Protocol) server configuration |

---

### `commands/`

Reusable Claude slash commands for common project tasks.

| File | Purpose |
| --- | --- |
| `review.md` | Triggers a code review workflow |
| `deploy.md` | Guided deployment command |
| `test-all.md` | Runs the full test suite with reporting |
| `bootstrap.md` | Project setup and onboarding automation |

---

### `skills/`

Each subdirectory is a self-contained skill that Claude loads when relevant.

| Skill | Purpose |
| --- | --- |
| `code-review/` | Full code review skill with scripts, references, and assets |
| `text-writer/` | Writing and documentation generation skill |
| `security-audit/` | Security vulnerability scanning and audit skill |
| `refactor/` | Code refactoring patterns and guidance skill |

---

### `agents/`

YAML-defined agent personas, each scoped to a specific engineering discipline.

| File | Purpose |
| --- | --- |
| `code-reviewer.yml` | Code quality and review agent |
| `test-writer.yml` | Test generation and coverage agent |
| `security-auditor.yml` | Security analysis agent |
| `devops-sre.yml` | Infrastructure and reliability agent |

---

### `src/`

Application source code.

| Path | Purpose |
| --- | --- |
| `components/` | UI components grouped by domain — `auth`, `dashboard`, `shared` |
| `services/` | External integrations — API client, auth, and database layer |
| `utils/` | Shared utilities — logger, validators, and helpers |
| `types/` | Global TypeScript type definitions |
| `index.ts` | Application entry point |

---

### `tests/`

Test suite organized by scope.

| Directory | Purpose |
| --- | --- |
| `unit/` | Isolated unit tests per module |
| `integration/` | Cross-service integration tests |
| `e2e/` | End-to-end tests simulating real user flows |

---

### `docs/`

Project documentation.

| File | Purpose |
| --- | --- |
| `architecture.md` | System architecture overview and decisions |
| `api-reference.md` | API endpoint documentation |
| `onboarding.md` | Developer onboarding guide |

---

### `scripts/`

Shell scripts for automation.

| File | Purpose |
| --- | --- |
| `setup.sh` | Initial project setup and dependency installation |
| `deploy.sh` | Deployment automation |
| `seed-db.sh` | Database seeding for local and staging environments |

---

### Root Files

| File | Purpose |
| --- | --- |
| `CLAUDE.md` | Top-level Claude instructions and project context |
| `package.json` | Node.js dependencies and scripts |
| `tsconfig.json` | TypeScript compiler configuration |
| `.env.example` | Environment variable template |
| `.gitignore` | Git ignore rules |
| `Dockerfile` | Container build definition |
| `README.md` | Project overview and quick start guide |

