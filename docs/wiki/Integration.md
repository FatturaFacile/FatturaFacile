# Integration & API Contracts

## API routing

Angular and other same-origin clients use `/api/v1`. The public OpenAPI server is `https://api.fatturafacile.eu`. Local Angular development proxies `/api/v1` and `/api/v1/realtime` to `localhost:8000` unless the environment configuration changes the API origin.

## Authentication

The API supports cookie authentication for SPA clients, bearer access/refresh tokens, API keys and OAuth2. Desktop/mobile use tenant-aware bearer flows. Mobile uses PKCE and secure token storage where configured. The MCP server uses API credentials configured through environment variables.

## Contract and seed strategy

- `openapi-sdk/openapi/openapi.yaml` is the public OpenAPI 3.1.0 contract.
- `web-api/docs/i18n/{it,en,de,fr}.json` contains exported UI dictionaries checked against Angular tests.
- Seed/bootstrap code exists in API source. Deploy workflows perform migrations; production does not reset or `migrate:fresh` the database in the documented workflow.
- `mcp-server` exposes API-backed tools rather than an independent ERP database.
- `mobile/docs/MAPPING.md` maps implemented mobile features to API/sync behavior.
- `desktop` and `mobile` optionally synchronize with `web-api`.
