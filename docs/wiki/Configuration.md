# Configuration & Environments

## Environment targets

| Environment | Trigger | Frontend | API |
|---|---|---|---|
| Production | successful `main` workflow/publish | repository-specific production target | `https://api.fatturafacile.eu` |
| Development | push to `dev` | `https://dev.fatturafacile.eu` | `https://dev-api.fatturafacile.eu` and dev-stack `/api/v1` |
| Inglorious | push to `main` in `web-frontend-inglorious` | `https://inglorious.fatturafacile.eu` | dev API `/api/v1` |
| Local | local scripts | Angular dev server or target host | `localhost:8000` or configured API |

## Repository-specific configuration

- **`web-api`**: SDK `11.0.101`; dev image tags `dev` and `sha-*`.
- **`web-frontend`**: `env/local.env`, `env/dev.env`, `env/development.env`, `env/demo.env`, `env/production.env`; local proxy uses `/api/v1`.
- **`desktop`**: `appsettings.json` with optional Sync, Copilot and Syncfusion keys; SQLite and optional external sync.
- **`mobile`**: `API_BASE_URL`, defaulting to `https://api.fatturafacile.eu`, passed with `--dart-define`.
- **`mcp-server`**: copy `.env.example` to `.env`; `FATTURA_FACILE_API_URL`, MCP transport/host/port and Redis settings are the key names.
- **`web-frontend-inglorious`**: `VITE_API_BASE_URL` defaults to `/api/v1`; `VITE_CSRF_COOKIE_URL` defaults to `/sanctum/csrf-cookie`.
- **`openapi-sdk`**: Node >=24/pnpm >=9; Docker Compose provides lint, docs, generation and test services.
- **`integrations`**: Node >=20/pnpm >=9; Compose exposes the playground, Redis and WireMock.

Never commit secret values. Real secrets belong in GitHub Actions environments/secrets or server `.env` files.
