# URL Shortener

A small ASP.NET Core 10 API to create short links and store them in Postgres.
A `GET /{code}` request redirects to the original URL and increments a click counter, so persistence is easy to see.

- Swagger UI at `/swagger`
- PostgreSQL via EF Core (with a checked-in migration)
- One entity, four link endpoints, one redirect endpoint
- Two Dockerfiles: a naively written one and an optimized one

## Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/links` | Create a short link |
| `GET` | `/api/links` | List all short links |
| `GET` | `/api/links/{code}` | Get one short link |
| `DELETE` | `/api/links/{code}` | Delete a short link |
| `GET` | `/{code}` | Redirect to the original URL (HTTP 302) |
| `GET` | `/healthz` | App + database health |

Two links are seeded on first start: `/dotnet` and `/docker`.

## Run with Docker Compose

From the repository root, start the API and PostgreSQL:

```sh
docker compose up --build
```

The API is available at <http://localhost:8080> and Swagger UI at
<http://localhost:8080/swagger>. Compose uses `shortener` as a local default
database password. To override it, copy `.env.example` to `.env` and set
`POSTGRES_PASSWORD`. Do not use the development default in production.

To select the intentionally inefficient image instead, change the Compose
`dockerfile` from `Dockerfile.optimized` to `Dockerfile.inefficient`.

Stop the services with `docker compose down`. Add `-v` only if you also want
to delete the persisted PostgreSQL data.

## Requirements

Docker with Compose v2 (the `docker compose` command). To run the API outside
Docker you need the .NET 10 SDK and a PostgreSQL 17 instance.