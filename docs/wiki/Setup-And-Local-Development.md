# Setup & Local Development

## `web-api`

Prerequisites: .NET SDK 11.0.101, PostgreSQL or SQLite/Docker as needed.

```bash
git clone --branch dev https://github.com/FatturaFacile/web-api.git
cd web-api
dotnet restore FatturaFacile.Api.slnx
dotnet build FatturaFacile.Api.slnx --configuration Release
dotnet run --project src/FatturaFacile.Api
dotnet test FatturaFacile.Api.slnx
```

## `web-frontend`

Prerequisites: Node >=22.15 and pnpm >=10.

```bash
git clone --branch dev https://github.com/FatturaFacile/web-frontend.git
cd web-frontend
pnpm install --frozen-lockfile
pnpm start:local
pnpm test
pnpm lint
pnpm run build --configuration production
```

## `mobile`

Prerequisites: Flutter stable 3.50+, Dart ^3.13.5 and target platform toolchains.

```bash
flutter pub get
dart run build_runner build --delete-conflicting-outputs
flutter gen-l10n
flutter analyze
flutter test
flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000
```

## `desktop`

Prerequisites: Windows 10/11 and .NET SDK 11.0.101.

```powershell
dotnet restore FatturaFacile.slnx
dotnet build FatturaFacile.slnx --configuration Release
dotnet run --project src/FatturaFacile.Wpf/FatturaFacile.Wpf.csproj
dotnet test FatturaFacile.slnx --configuration Release
```

## Supporting repositories

| Repository | Prerequisites | Main commands |
|---|---|---|
| `openapi-sdk` | Node >=24, pnpm >=9 | `pnpm lint:openapi`, `pnpm test`, `pnpm generate:all`, `pnpm docs` |
| `mcp-server` | Node >=22, pnpm 12 | `cp .env.example .env`, `pnpm dev`, `pnpm test`, `docker compose up --build` |
| `integrations` | Node >=20, pnpm 12 | `pnpm build`, `pnpm test`, `pnpm lint`, `docker compose up --build` |
| `web-frontend-inglorious` | Node >=26, pnpm 12 | `pnpm dev`, `pnpm test`, `pnpm lint`, `pnpm typecheck`, `pnpm build` |
| `website` | Node >=22.23.4 | `npm install`, `npm run dev`, `npm run test:i18n`, `npm run build` |
| `assets` | Git only | Browse/edit static assets; no runtime/build |
