# Avanza

A full-stack Kanban project management app. Organize work into projects with drag-and-drop swim-lane boards, collaborate with your team in real time, and track progress from "To Do" to "Done".

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Next.js 14 (App Router), Tailwind CSS, claymorphism design |
| Backend | Node.js + Express |
| Database | PostgreSQL (Prisma ORM) |
| Real-time | Socket.io |
| Auth | JWT (access + refresh tokens) |
| Monorepo | pnpm workspaces + Turborepo |

## Features

- **Kanban boards** — drag-and-drop cards across swim lanes
- **Projects** — multiple boards per organisation
- **Teams** — invite members with Owner / Admin / Member / Viewer roles
- **Real-time** — board updates broadcast instantly to all connected members
- **Labels & comments** — annotate cards with colour labels and threaded comments
- **Secure auth** — refresh token rotation with reuse detection

## Quick Start

### Prerequisites

- Node.js 20+
- pnpm 9+
- Docker (for local Postgres)

### Setup

```bash
git clone <repo-url>
cd avanza

cp .env.example apps/api/.env
# Edit apps/api/.env with your secrets

docker compose -f docker/docker-compose.yml up -d

pnpm install
pnpm --filter shared build
pnpm db:migrate
pnpm db:seed   # optional demo data

pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

### Available Scripts

| Command | Description |
|---|---|
| `pnpm dev` | Start all apps (API :4000, Web :3000) |
| `pnpm build` | Production build |
| `pnpm typecheck` | TypeScript check all packages |
| `pnpm lint` | ESLint all packages |
| `pnpm db:migrate` | Run pending database migrations |
| `pnpm db:studio` | Open Prisma Studio |
| `pnpm db:seed` | Seed demo data |

## Project Structure

```
apps/
  api/      Express backend
  web/      Next.js frontend
packages/
  shared/   Zod schemas + TypeScript types (shared between api and web)
docker/
  docker-compose.yml
```

## Contributing

See [AGENTS.md](./AGENTS.md) for architecture decisions, coding conventions, commit format, and everything an agent or developer needs before writing code.
