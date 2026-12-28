# Architecture & Modules

## Repository boundaries

- `web-api` owns ERP domain, persistence, fiscal logic and REST APIs.
- `web-frontend`, `mobile`, `desktop` and `web-frontend-inglorious` are clients.
- `openapi-sdk` is the public OpenAPI source and developer artifact generator.
- `mcp-server` adapts ERP API operations into MCP tools.
- `integrations` provides reusable third-party connector packages.
- `website` publishes static public content; `assets` supplies brand resources.

## `web-api`

The API uses .NET 11 and a layered solution:

- `FatturaFacile.Domain`: entities and domain contracts.
- `FatturaFacile.Application`: MediatR commands/queries and FluentValidation behavior.
- `FatturaFacile.Infrastructure`: EF Core and external service implementations.
- `FatturaFacile.Api`: ASP.NET Core host and API endpoints.
- Separate unit and integration test projects.

Observed domain areas include accounting, procurement, manufacturing, sales, inventory, payroll, CRM, projects, tax/fiscal, HR/attendance, field service, analytics, AI, helpdesk and system administration.

## Clients

`web-frontend` uses Angular 22 standalone patterns and feature-oriented data-access/core/page modules. `desktop` is WPF with MVVM and SQLite; synchronization and Copilot are optional. `mobile` uses feature-oriented domain/data/presentation layers, Riverpod, Drift/SQLite and Dio. `web-frontend-inglorious` is a Vite/PWA implementation with `/api/v1` API defaults.

## API contract

The public contract in `openapi-sdk` is OpenAPI 3.1.0. It covers bearer/API-key/OAuth2 security and paths for authentication, users/RBAC, companies, customers, products, inventory, services, quotes, invoices/SDI, credit notes, payments, projects, tasks, files and notifications.

The live .NET API contains additional ERP endpoints used by the web frontend, including procurement, project portfolio, manufacturing and supplier portals.
