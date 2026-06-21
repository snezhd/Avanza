# Avanza — Agent Source of Truth

This file is the canonical reference for every agent (human or AI) working in this repository. CLAUDE.md defers here. Read this before touching any code.

---

## Project Overview

Avanza is a full-stack Kanban/project management app (Trello-like) built with:

- **Frontend**: Next.js 14 App Router + Tailwind CSS (claymorphism design)
- **Backend**: Node.js + Express (separate service)
- **Database**: PostgreSQL via Prisma ORM
- **Real-time**: Socket.io (Express backend → client post-hydration)
- **Auth**: Email/password, JWT access tokens (15 min) + refresh tokens (7 days, httpOnly cookie)
- **Monorepo**: pnpm workspaces + Turborepo

---

## Repository Layout

```
avanza/
├── apps/
│   ├── api/                    # Express backend (port 4000)
│   │   ├── prisma/
│   │   │   ├── schema.prisma
│   │   │   ├── migrations/
│   │   │   └── seed.ts
│   │   └── src/
│   │       ├── routes/         # Express Router definitions
│   │       ├── controllers/    # Request parsing → service call → response
│   │       ├── services/       # Business logic + auth checks
│   │       ├── repositories/   # Prisma queries only — no logic
│   │       ├── middleware/     # auth, validate, error, rateLimit
│   │       ├── socket/         # Socket.io server + singleton
│   │       ├── lib/            # prisma, jwt, password, position helpers
│   │       └── index.ts        # HTTP server bootstrap
│   └── web/                    # Next.js 14 frontend (port 3000)
│       ├── app/
│       │   ├── (auth)/         # login, register, accept-invite
│       │   └── (app)/          # protected: dashboard, projects, settings
│       ├── components/
│       │   ├── ui/             # primitive components
│       │   ├── board/          # KanbanBoard, SwimLane, KanbanCard, drag wrappers
│       │   ├── modals/         # CreateCard, EditCard, InviteMember, ConfirmDelete
│       │   ├── forms/          # LoginForm, RegisterForm, CardForm, etc.
│       │   └── layout/         # Sidebar, Header, OrgSwitcher
│       ├── hooks/              # useCards, useLanes, useAuth, useSocket, useOptimisticMove
│       ├── lib/                # api.ts (axios), queryClient.ts, cn.ts
│       ├── providers/          # QueryProvider, SocketProvider
│       ├── store/              # Zustand: auth.store, socket.store, ui.store
│       └── middleware.ts       # Next.js edge auth guard
└── packages/
    └── shared/                 # @avanza/shared — Zod schemas + TS types
        └── src/
            ├── schemas/        # Zod validation schemas (shared between API + Web)
            └── types/          # ApiResponse<T>, socket event payloads, etc.
```

---

## Engineering Principles

These are non-negotiable. Every PR is reviewed against them.

| Principle | What it means here |
|---|---|
| **SOLID** | Controllers parse + respond only. Services own logic. Repositories own Prisma. Single reason to change per class/module. |
| **KISS** | Simplest solution that works. No abstractions until the third repetition (see DRY). |
| **DRY** | Shared validation schemas live in `packages/shared`. Position math lives in `lib/position.ts`. Auth lives in middleware — not in every controller. |
| **YAGNI** | No email verification (add later), no file uploads, no OAuth (add later). Build exactly what's needed today. |

---

## Commit Convention

All commits **must** follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <short imperative summary>

[optional body]

[optional footer: Co-Authored-By, Closes #n, etc.]
```

### Types
| Type | When to use |
|---|---|
| `feat` | New user-facing feature |
| `fix` | Bug fix |
| `refactor` | Code change with no behaviour change |
| `style` | Formatting, whitespace, no logic change |
| `test` | Adding or updating tests |
| `chore` | Build, tooling, dependency updates |
| `docs` | Documentation only |
| `perf` | Performance improvement |
| `ci` | CI/CD changes |

### Scopes
Use the app/package name or feature area: `api`, `web`, `shared`, `auth`, `board`, `cards`, `lanes`, `orgs`, `socket`, `db`, `dx`.

### Examples
```
feat(board): add drag-and-drop card reordering
fix(auth): revoke all tokens on refresh token reuse
chore(dx): add turbo.json pipeline config
refactor(cards): extract position math to lib/position.ts
docs: update AGENTS.md with socket event reference
```

### Rules
- Single line only — no body, no footer, no attribution
- Imperative mood, lowercase after colon, no period, max 72 chars
- No `WIP` commits on `main`
- Squash fixup commits before merging

---

## Architecture Decisions

### API Layer (apps/api)

**Call chain** (never skip a layer):
```
Request → Route → Middleware → Controller → Service → Repository → Prisma
                                                    ↓
                                            socket.emit() after write
```

- REST is the single **write** path. Socket.io is **broadcast-only** (server→client).
- Controllers must not contain business logic. A controller that does `if user.role === 'VIEWER'` is wrong — that belongs in the service.
- Repositories must not contain business logic. A repository that checks permissions is wrong.

**Error handling**: throw `AppError` subclasses from services. The global error middleware in `middleware/error.middleware.ts` maps them to HTTP status codes. Controllers never write `res.status(403)` directly — they `next(new ForbiddenError())`.

**Validation**: every mutating endpoint uses `validate(schema)` middleware from `middleware/validate.middleware.ts` with a Zod schema imported from `@avanza/shared`. Never validate in the controller body.

### Web Layer (apps/web)

**State ownership**:
- Server state: TanStack Query (`@tanstack/react-query@^5`)
- Access token: Zustand `auth.store` (memory only — never localStorage)
- Modal state: Zustand `ui.store`
- Ephemeral drag state: local React state inside `KanbanBoard.tsx`

**Auth lifecycle**:
1. `(app)/layout.tsx` client component calls `POST /api/auth/refresh` on mount (silent auth)
2. Zustand `auth.store` receives `{ user, accessToken }`
3. `lib/api.ts` axios interceptor attaches `Bearer` token to every request
4. On 401: interceptor calls refresh with a mutex, retries original request

**Socket**: connects after hydration in `SocketProvider`. Events update TanStack Query cache via `queryClient.setQueryData(...)` in `hooks/useSocket.ts` — no full refetch.

**Optimistic updates**: card moves apply locally in `useOptimisticMove.ts` before the server responds. On error, TanStack Query rollback restores previous state.

### Shared Package (@avanza/shared)

- All Zod schemas live here. Both API (validation) and Web (form validation + types) import from here.
- No runtime dependencies except `zod`.
- Built to `dist/` before any app can compile. Turbo `dependsOn: ["^build"]` enforces this.

### Database (Prisma)

**Position ordering** (`lib/position.ts`): float-based fractional indexing.
- Append: `last.position + 1.0`
- Prepend: `first.position / 2.0`
- Between: `(prev.position + next.position) / 2.0`
- Rebalance when gap < 0.00001 (renumber in transaction)

**Soft deletes**: use `archivedAt DateTime?` on Project, SwimLane, Card. Never hard-delete user-created content. Use `WHERE archived_at IS NULL` in default queries.

**Naming conventions**: Prisma model fields use camelCase, mapped to snake_case in DB (`@map`, `@@map`). All IDs use `cuid()`.

---

## Auth Reference

| Token | Lifetime | Transport | Storage |
|---|---|---|---|
| Access token | 15 min | Response body → Authorization header | Zustand (memory) |
| Refresh token | 7 days | `Set-Cookie` httpOnly, SameSite=Lax | `refresh_tokens` table (hashed) |

**Refresh token rotation**: old token revoked + new token issued in one DB transaction. If a revoked token is presented, revoke ALL tokens for that user (compromise assumed).

**Next.js middleware** (edge runtime): checks cookie *presence* only — no JWT verification. Only redirects unauthenticated requests.

**Express auth middleware**: verifies JWT signature and expiry. Attaches `req.user: { sub, email }`.

---

## Role Permissions

| Action | VIEWER | MEMBER | ADMIN | OWNER |
|---|---|---|---|---|
| View board | ✓ | ✓ | ✓ | ✓ |
| Create/edit cards | — | ✓ | ✓ | ✓ |
| Delete cards | — | own | ✓ | ✓ |
| Manage lanes | — | — | ✓ | ✓ |
| Invite members | — | — | ✓ | ✓ |
| Change member roles | — | — | ✓ | ✓ |
| Delete project | — | — | — | ✓ |
| Delete org | — | — | — | ✓ |

Role checks belong in the **service layer**, not controllers or routes.

---

## Socket.io Events Reference

**Rooms**: `project:{projectId}` — join on board open, leave on unmount.

**Authentication**: JWT passed in `socket.handshake.auth.token`. Server verifies on `connection`.

### Client → Server
| Event | Payload |
|---|---|
| `join:project` | `{ projectId: string }` |
| `leave:project` | `{ projectId: string }` |

### Server → Client
| Event | Payload | Fired after |
|---|---|---|
| `card:created` | `{ card }` | POST /lanes/:id/cards |
| `card:updated` | `{ card }` | PATCH /cards/:id |
| `card:moved` | `{ card, fromLaneId, toLaneId }` | PATCH /cards/:id/move |
| `card:deleted` | `{ cardId, laneId }` | DELETE /cards/:id |
| `lane:created` | `{ lane }` | POST /projects/:id/lanes |
| `lane:updated` | `{ lane }` | PATCH /lanes/:id |
| `lane:reordered` | `{ lane }` | PATCH /lanes/:id/position |
| `lane:deleted` | `{ laneId }` | DELETE /lanes/:id |
| `comment:added` | `{ comment }` | POST /cards/:id/comments |
| `comment:updated` | `{ comment }` | PATCH /comments/:id |
| `comment:deleted` | `{ commentId, cardId }` | DELETE /comments/:id |
| `member:added` | `{ member }` | Accept invitation |
| `member:removed` | `{ userId }` | DELETE /members/:id |
| `member:roleChanged` | `{ userId, role }` | PATCH /members/:id |

---

## Local Development

### Prerequisites
- Node.js 20+
- pnpm 9+
- Docker (for Postgres)

### First-time setup
```bash
cp .env.example apps/api/.env
cp .env.example apps/web/.env.local   # edit NEXT_PUBLIC_* vars
docker compose -f docker/docker-compose.yml up -d
pnpm install
pnpm --filter shared build
pnpm db:migrate
pnpm db:seed
pnpm dev
```

### Running
| Command | What it does |
|---|---|
| `pnpm dev` | Start all apps via Turborepo (API :4000, Web :3000) |
| `pnpm build` | Production build all apps |
| `pnpm db:migrate` | Run pending Prisma migrations |
| `pnpm db:studio` | Open Prisma Studio (DB browser) |
| `pnpm db:seed` | Seed demo data |
| `pnpm typecheck` | TypeScript check all packages |
| `pnpm lint` | ESLint all packages |

### Ports
| Service | Port |
|---|---|
| Next.js (web) | 3000 |
| Express (api) | 4000 |
| PostgreSQL | 5432 |

Web rewrites `/api/*` → `http://localhost:4000/*` via `next.config.ts`. Browser calls are always same-origin — no CORS issues.

---

## Claymorphism Design System

Design token classes defined in `apps/web/tailwind.config.ts`:

| Token | Class |
|---|---|
| Card default | `bg-clay-surface shadow-clay-md rounded-clay-md` |
| Card hover | `hover:shadow-clay-lifted hover:scale-[1.02] transition-all duration-150` |
| Card dragging | `shadow-clay-lifted scale-105 rotate-1 cursor-grabbing` |
| Lane | `bg-clay-lavender shadow-clay-sm rounded-clay-lg` |
| Modal | `bg-clay-surface shadow-clay-lg rounded-clay-xl` |
| Button primary | `bg-clay-lavender shadow-clay-sm rounded-clay-pill hover:shadow-clay-md` |

Color palette: `clay-base`, `clay-lavender`, `clay-mint`, `clay-peach`, `clay-sky`, `clay-rose`, `clay-lemon`, `clay-surface`, `clay-border`.

---

## What NOT to do

- Do not add error handling for impossible cases. Trust Prisma types and Zod-validated inputs.
- Do not add comments explaining WHAT the code does. Name things well instead.
- Do not add OAuth, file uploads, email verification, or mobile-specific code — YAGNI.
- Do not write business logic in controllers or repositories.
- Do not store the access token in localStorage or sessionStorage.
- Do not verify JWT in Next.js edge middleware — no secrets on edge.
- Do not use `any` in TypeScript. Use `unknown` and narrow it.
- Do not skip the shared package for Zod schemas — duplication creates drift.
- Do not hard-delete user content (cards, projects, lanes) — use `archivedAt`.
