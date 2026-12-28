# FatturaFacile Ecosystem Overview

This overview reflects the public repositories' `dev` branches at the time of this update.

## Repository map

| Repository | Purpose | `dev` stack |
|---|---|---|
| [`web-api`](https://github.com/FatturaFacile/web-api) | ERP API, authentication, tenancy, fiscal workflows | C# .NET 11, ASP.NET Core, EF Core, MediatR, FluentValidation |
| [`web-frontend`](https://github.com/FatturaFacile/web-frontend) | Main ERP browser client | Angular 22.3, TypeScript 6, pnpm, NG-ZORRO, NgRx Signals |
| [`mobile`](https://github.com/FatturaFacile/mobile) | Cross-platform ERP client | Flutter 3.50+, Dart ^3.13.5, Riverpod, Drift/SQLite |
| [`desktop`](https://github.com/FatturaFacile/desktop) | Windows desktop ERP | .NET 11, WPF, Syncfusion, SQLite |
| [`openapi-sdk`](https://github.com/FatturaFacile/openapi-sdk) | OpenAPI 3.1 contract and SDK/tool generation | TypeScript 5.7, Node >=24, Redocly, OpenAPI Generator, Vitest |
| [`mcp-server`](https://github.com/FatturaFacile/mcp-server) | MCP/AI gateway for ERP tools | Node >=22, Express, MCP SDK, Redis, OpenTelemetry |
| [`integrations`](https://github.com/FatturaFacile/integrations) | Connector framework and integration packages | Node >=20, pnpm/Turborepo, TypeScript, Vitest |
| [`web-frontend-inglorious`](https://github.com/FatturaFacile/web-frontend-inglorious) | Independent Vite/PWA preview | Node >=26, Vite 8, TypeScript, Vitest |
| [`website`](https://github.com/FatturaFacile/website) | Public Astro site | Node >=22.23.4, Astro 7, Tailwind 4 |
| [`assets`](https://github.com/FatturaFacile/assets) | Logos, icons, fonts and presentation assets | Static files; no application runtime |

## Architecture

```mermaid
flowchart LR
    FE[web-frontend] --> API[web-api]
    MOB[mobile] --> API
    DES[desktop] -->|optional sync| API
    IG[web-frontend-inglorious] -->|/api/v1| API
    MCP[mcp-server] --> API
    INT[integrations] --> API
    SDK[openapi-sdk] --> FE
    SDK --> MCP
    AS[assets] --> FE
    AS --> WEB[website]
```

The desktop and mobile applications retain local/offline data support. The web API is the central ERP backend. The public contract is OpenAPI 3.1.0; MCP and integrations are independent developer-facing products that consume or complement the API.
