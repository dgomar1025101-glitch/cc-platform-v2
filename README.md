# cc-platform-v2 — target structure (skeleton)

Planning skeleton for the real Cash Converters Belgium platform. **No code yet**: every folder has a README saying what goes there, in which phase, and which demo file moves into it.
The live demo stays in `cc-platform` and is not touched.

| Folder | Role |
|---|---|
| `apps/web` | Public site (Next.js, good for Google) |
| `apps/backoffice` | Admin + staff in one app (PWA) |
| `packages/domain/*` | Business rules + tests (catalogue, search, reservations, intake, settings, kpi, assistant) |
| `packages/{db,ui,i18n,config}` | Database, shared UI + theme, languages, env checks |
| `integrations/*` | n8n, till (POS), PrestaShop migration, Claude prompts |
| `infra` | Server, Docker, backups |
| `tests/e2e` | End-to-end tests |
| `docs` | Decisions (adr), runbooks, comparison with the demo |

Rules: small clear files, plain-English comments, tests next to the rule, small commits, no secrets in Git.
