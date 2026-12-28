# Ecosystem & Repositories

The active public ecosystem contains ten repositories. `database` is archived and is excluded from the active ecosystem.

## Core applications

- **`web-api`**: ASP.NET Core/.NET 11 ERP API with domain, application, infrastructure, API and test projects.
- **`web-frontend`**: Angular 22.3 SPA using NG-ZORRO, NgRx Signals, Vitest and Playwright.
- **`desktop`**: .NET 11 WPF application using NuGet packages for domain/application/infrastructure, Syncfusion WPF and SQLite.
- **`mobile`**: Flutter 3.50+/Dart application using Riverpod, Drift/SQLite, Dio and synchronization outboxes.

## Contract and integration products

- **`openapi-sdk`**: Maintains OpenAPI 3.1.0 and generates Zod, JSON Schema, MCP metadata, collections and SDKs.
- **`mcp-server`**: Express/TypeScript MCP gateway with stdio and HTTP transport, Redis and OpenTelemetry.
- **`integrations`**: pnpm/Turborepo monorepo for accounting, AI, CMS, CRM, ecommerce, shipping, payments and developer tools.

## Publishing and preview

- **`web-frontend-inglorious`**: Independent Vite 8/PWA preview deployed separately.
- **`website`**: Astro 7 public/static site with i18n parity checks and Tailwind 4.
- **`assets`**: Static logos, icons, fonts and presentations; no application runtime.
