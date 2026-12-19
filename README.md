<h1 align="center">Erick Fonseca</h1>

<p align="center">
  <strong>Backend-focused developer</strong> · .NET · Go · TypeScript
</p>

<p align="center">
  Computer Science student at UFF (Rio de Janeiro), building production-minded backend systems:
  clean architecture, automated tests, containerized deploys and CI/CD pipelines.
</p>

---

## About me

- 🔭 Currently building **Apogeu**, a multi-tenant management platform for sports training centers.
- 🧱 I care about **tests, idempotency and observability** as first-class concerns, not afterthoughts.
- 📚 Currently learning **Rust** and **DuckDB** to step outside the .NET/Go comfort zone.
- 🌎 Fluent English.

## Stack

![.NET](https://img.shields.io/badge/.NET-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=csharp&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)

## Selected work

### [OrquestradorCompras](https://github.com/Fonsecax/OrquestradorCompras)

Purchase orchestration platform that centralizes orders, packages and delivery events in a single panel.

- **ASP.NET Core 10** API with EF Core, PostgreSQL and JWT authentication.
- **Go scraper** for incremental Gmail ingestion with OAuth, plus a background service integrated with LinkTrack for tracking updates.
- Idempotent email ingestion, PBKDF2-SHA512 password hashing with constant-time comparison, configurable CORS and login rate limiting.
- Docker Compose, EF Core migrations, unit tests and CI pipeline.

### Apogeu (private)

Multi-tenant platform for managing sports training centers, split into focused services.

- **`apogeu-api`**: .NET 10 API with Clean Architecture (Domain, Application, Infra, Api), PostgreSQL/Supabase and structured logging.
- **`apogeu-god`**: internal Go panel for tenant, user and invitation administration.
- **`apogeu-frontend` / `apogeu-mobile`**: React 19 + TypeScript + Bun, with a mobile-first PWA.
- Containerized releases published to GHCR with SemVer tags and automated deploys.

### [URL-Shortener](https://github.com/Fonsecax/URL-Shortener)

Go URL shortener built as a study of persistence, concurrency and HTTP semantics.

- SQLite storage behind a mutex-safe repository.
- Base62 short codes, URL validation and **301** redirects.
- Integration tests with `httptest` and `go test -race`.

## Currently learning

- **Rust** — ownership, error handling and CLI/TUI tooling.
- **DuckDB** — analytics-focused SQL and idempotent data pipelines.
- **Distributed systems** — conflict resolution and local-first sync.

---

<p align="center">
  Open to backend and platform engineering internships. Feel free to explore the repositories below.
</p>
