# CI/CD, Testing & Git Workflow

## Branch conventions

- `dev` is the integration branch and default branch for the ten active repositories.
- `main` is the release/CI branch for most repositories.
- Pull requests run repository CI before merge. Branch-specific deploy workflows run after successful CI or publish events.
- Some repositories enforce that PRs to `main` originate from `dev`.

## Test and coverage gates

- **`web-api`**: format/build, unit tests and 12 integration-test shards; unit and merged integration coverage use a 90% line/branch gate, with a temporary non-blocking exception outside `main` documented in the workflow.
- **`web-frontend`**: Node 22, pnpm lint, 12 sharded Vitest suites with merged coverage, production build and Playwright/E2E checks.
- **`desktop`**: Windows build, xUnit tests and Coverlet coverage, plus ReSharper/Qodana analysis.
- **`mobile`**: stable Flutter setup, `flutter analyze`, `flutter test --coverage`.
- **`openapi-sdk`**: Redocly lint, contract tests, Zod/MCP metadata and SDK publishing/coverage checks.
- **`mcp-server`**: lint/typecheck/build and unit/integration/transport tests.
- **`integrations`**: Turborepo lint/typecheck/build/test/coverage across packages.
- **`web-frontend-inglorious`**: lint/typecheck/tests/build and benchmark scripts.
- **`website`**: Astro build and i18n parity scripts.
- **`assets`**: no application test suite; SonarQube/build and Telegram notification workflows.

## Deployment

- Push to `dev` in `web-api` builds/pushes GHCR `dev`/`sha-*` images and deploys to the dev stack.
- Push to `dev` in `web-frontend` runs CI, builds with the `dev` Angular configuration and atomically uploads static files to the dev server.
- Production API deployment is environment-gated and uses SSH/Docker Compose with health checks.
- `web-frontend-inglorious` deploys push-to-`main` builds to `inglorious.fatturafacile.eu`.
