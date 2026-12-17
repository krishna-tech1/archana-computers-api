# Archana Computers Ticketing API

Standalone **Go** REST API (`github.com/Maestrominds/archana-computers-ticketing`) built with **Fiber v2**, **PostgreSQL (`pgx/v5`)**, `godotenv`, and `golang.org/x/crypto`.

## Tech Stack

- Go 1.26
- GoFiber v2
- PostgreSQL (`pgx/v5`)
- Password Hashing (`x/crypto`)

## Project Structure

- `backend/cmd/` — Service entry points
- `backend/internal/` — Handlers, auth, and domain logic
- `backend/db/` — Database schema and query layer

## Getting Started

```bash
git clone https://github.com/krishna-tech1/archana-computers-api.git
cd archana-computers-api/backend && cp .env.example .env
go mod download && go run ./cmd/...
```

## License

Licensed under the [MIT License](./LICENSE).
