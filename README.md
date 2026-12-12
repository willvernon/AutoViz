# AutoViz

A proof-of-concept web application for automatically generating visualizations from sports data (such as college basketball stats) based on user-selected features.

Built with [Laravel for Go](https://laravel.com/go/docs), Inertia, React, TypeScript, Tailwind CSS, and PostgreSQL, with a Python (`uv` + `dbt`) data pipeline in `pipeline/`.

## Prerequisites

- **Go** 1.27+
- **Node.js** 22.18+ (or 24.11+ / 26+)
- **PostgreSQL** running locally
- **Laravel CLI** (optional, or use `go run .` and `npm run dev` directly):
  ```sh
  curl -fsSL https://laravel.com/install.sh | sh
  ```

## Setup

1. **Create your `.env` file** and point `DATABASE_URL` at your local PostgreSQL instance:

   ```sh
   cp .env.example .env
   ```

2. **Install dependencies**:

   ```sh
   go mod download
   npm install
   ```

3. **Generate an application key**:

   ```sh
   laravel key:generate
   # or: go run . key:generate
   ```

4. **Run database migrations**:
   ```sh
   laravel migrate
   # or: go run . migrate
   ```

## Running the App

Start the Go server, queue worker, and Vite dev server together:

```sh
laravel dev
# or: npm run dev
```

Once running, open [http://localhost:8000](http://localhost:8000).

## Useful Commands

| Task                   | Command                                       |
| ---------------------- | --------------------------------------------- |
| List app commands      | `laravel list` (or `go run . list`)           |
| List routes            | `laravel route:list`                          |
| Run Go tests           | `go test ./...`                               |
| Lint & format frontend | `npm run check` / `npm run check:fix`         |
| Typecheck frontend     | `npm run types:check`                         |
| Production build       | `npm run build && go build -o app . && ./app` |

## Data Pipeline

Data exploration and transformations live in `pipeline/` and use `uv`:

```sh
cd pipeline
uv sync
```
