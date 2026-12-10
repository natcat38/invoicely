# FILE-MAP

The directory index agents jump to instead of crawling the tree.
Hand-maintained — update it in the same commit that adds or moves a top-level
directory.

| Directory | Purpose |
| --------- | ------- |
| `docs` | Scope docs (product, tech, design direction) and `docs/adr/` decision records. |
| `knowledge` | OKF knowledge bundle: domain concepts (invoice lifecycle, money rules) validated against the house standard. |
| `src` | Spring Boot application (`src/main/java`), config and Flyway migrations (`src/main/resources/db/migration`), tests (`src/test/java`). |
| `.github` | `dependabot.yml` opens bump PRs (Actions weekly; Maven and npm monthly); the pull request template. |
| `.github/workflows` | CI: `okf.yml` validates the knowledge bundle; `ci.yml` refuses `double`/`float` in `src/main`, runs `./mvnw verify` (Testcontainers Postgres) and lints, tests and builds `web/`. |
| `.githooks` | Local hooks (`git config core.hooksPath .githooks`): pre-commit runs the OKF validator, pre-push refuses a push to `main`. |
| `web` | Phase 2 React UI (Vite + TypeScript + Tailwind 4 + shadcn/ui). Design tokens live in `web/src/index.css`; `web/src/lib/api.ts` is the only module that talks to the API, and `web/src/lib/preview-totals.ts` is the only place it does arithmetic. |
| `reports` | The Phase 1 self-audit (security, money/lifecycle, domain, tests, docs, architecture) and the fix plan that tracks it. `reports/phase1-audit/FIX-PLAN.md` also records how each owner decision it raised was answered. `reports/ux-audit-2026-10/` holds the UI audit, its owner decisions and fix log, with key screenshots. `reports/public-repo-audit-2026-10.md` records the October 2026 public-repo audit and its outcomes. |

Top-level deploy files: `Dockerfile` (the API image; the UI ships as static
files, see `docs/adr/0012-two-deployables.md`) and `.dockerignore`.

Top-level build files: `pom.xml` (Maven, Spring Boot 4.1), `mvnw`/`mvnw.cmd` +
`.mvn/` (Maven wrapper — no local Maven install needed), `compose.yaml`
(PostgreSQL 16 for local development).
