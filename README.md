# StreetPacker API

Backend API for StreetPacker, a platform for sharing street parking spots and parking-related classified ads. Built with ASP.NET Core 9 and PostgreSQL, following a clean architecture split across four projects.

## Architecture

The solution is organized into four layers:

- **SP.Domain** — entities (`Spot`, `Ad`, `User`, `Tag`, `FavoriteSpot`, `FavoriteAd`, `RefreshToken`)
- **SP.Core** — service and repository interfaces, business logic implementations
- **SP.Infrastructure** — EF Core `DbContext`, entity configurations, repository implementations, migrations
- **SP.Presentation** — ASP.NET Core Web API (controllers, DTOs, mappers, background workers, startup configuration)

## Features

- JWT authentication with refresh tokens (register, login, refresh)
- Street parking spot listings with geolocation, tags, and favorites
- Classified ads (parking spots for rent/sale) with tags and favorites
- Spot freshness scoring, decayed daily by a background worker
- Media upload endpoint
- User profile management

## Tech stack

- ASP.NET Core 9 (Web API)
- Entity Framework Core 9 with Npgsql (PostgreSQL / Supabase)
- JWT Bearer authentication
- Swagger / Swashbuckle

## Prerequisites

- [.NET SDK 9.0](https://dotnet.microsoft.com/download)
- A PostgreSQL database (e.g. Supabase)

## Configuration

Configuration is read from `appsettings.json` / `appsettings.Development.json`, or environment variables in production. The required settings are:

```json
{
  "Jwt": {
    "Key": "<32+ character secret>",
    "Issuer": "StreetPackerAPI",
    "Audience": "StreetPackerUsers"
  },
  "ConnectionStrings": {
    "DefaultConnection": "Host=...;Port=5432;Database=...;Username=...;Password=...;SSL Mode=Require"
  }
}
```

Secrets (JWT key, database credentials) must not be committed to source control. Use environment variables, user secrets, or a secret manager in every environment beyond local development.

## Running locally

```bash
dotnet restore
dotnet ef database update --project SP.Infrastructure --startup-project SP.Presentation
dotnet run --project SP.Presentation
```

The API listens on the port defined by ASP.NET Core defaults (override with `ASPNETCORE_URLS` if needed). Swagger UI is available at `/swagger` when the application is running.

## Running with Docker

```bash
docker build -t streetpacker-api .
docker run -p 10000:10000 streetpacker-api
```

The container listens on port `10000` (set via `ASPNETCORE_URLS` in the `Dockerfile`, matching Render's default).

## API overview

| Resource | Base route | Description |
|---|---|---|
| Auth | `/api/auth` | Register, login, refresh token |
| Spots | `/api/spots` | CRUD, favorites, voting, tags |
| Ads | `/api/ads` | CRUD, favorites, tags |
| Users | `/api/users` | Current user profile |
| Media | `/api/media` | File upload |

Full endpoint details are available via Swagger UI.

## Database migrations

Migrations live in `SP.Infrastructure/Migrations`. To add a new one:

```bash
dotnet ef migrations add <MigrationName> --project SP.Infrastructure --startup-project SP.Presentation
```

## Deployment

The `main` branch is built and deployed to Azure Web App via the workflow in `.github/workflows/main_streetpacker.yml`. A `Dockerfile` is also provided for container-based deployment (e.g. Render).
