# Backend

Go API server for Intent Sales AI.

## Tech Stack

- **Go 1.22+** — Language
- **chi** — HTTP router
- **sqlx** — Database access
- **golang-migrate** — Migrations
- **go-redis** — Redis client
- **clickhouse-go** — ClickHouse client

## Getting Started

```bash
# Install dependencies
go mod download

# Run migrations
make migrate-up

# Start server
make run

# Run tests
make test
```

## Project Structure

```
cmd/
├── api/            # Main API server
├── worker/         # Background job worker
└── signal-worker/  # Signal processing worker

internal/
├── api/            # HTTP handlers
├── config/         # Configuration
├── domain/         # Business logic
├── repository/     # Data access
├── service/        # Service layer
└── middleware/     # HTTP middleware

pkg/
├── ai/             # AI provider clients
├── email/          # Email sending
├── signals/        # Signal sources
└── integrations/   # CRM integrations
```

## Environment Variables

```env
DATABASE_URL=postgres://...
REDIS_URL=redis://localhost:6379
CLICKHOUSE_URL=clickhouse://localhost:9000
OPENAI_API_KEY=sk-...
PORT=8080
```

## API Documentation

See `/docs/api.md` for full API documentation.
