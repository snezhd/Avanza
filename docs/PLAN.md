# Avanza — Implementation Plan

> Approved plan. See TODO.md for the executable task list derived from this plan.

## Context

Building a Trello-like Kanban board application from scratch. Production-quality codebase following SOLID, KISS, DRY, YAGNI. Stack: Next.js 14 (App Router) frontend, separate Node.js/Express backend, PostgreSQL via Prisma, claymorphism UI with Tailwind. Features: email/password auth with JWT sessions, team collaboration with roles, real-time board updates via Socket.io, drag-and-drop kanban with swim lanes.

WebSockets + SSR: SSR renders initial board state server-side; Socket.io connects client-side after hydration. Different lifecycle stages — no conflict.

---

## 1. Monorepo Structure

```
avanza/
├── apps/
│   ├── web/                    # Next.js 14 frontend
│   └── api/                    # Express backend
├── packages/
│   └── shared/                 # @avanza/shared — Zod schemas + TS types
├── docker/
│   └── docker-compose.yml      # Postgres
├── pnpm-workspace.yaml
├── turbo.json
├── package.json                # root scripts
├── tsconfig.base.json
└── .env.example
```

### Root `package.json` scripts
```json
{
  "scripts": {
    "dev":        "turbo dev",
    "build":      "turbo build",
    "lint":       "turbo lint",
    "typecheck":  "turbo typecheck",
    "db:migrate": "pnpm --filter api prisma migrate dev",
    "db:studio":  "pnpm --filter api prisma studio",
    "db:seed":    "pnpm --filter api prisma db seed"
  }
}
```

---

## 2. Database Schema (Prisma)

**File:** `apps/api/prisma/schema.prisma`

### Entities
- **User** — id (cuid), email (unique), name, passwordHash, avatarUrl
- **Organization** — id, name, slug (unique), ownerId FK
- **OrganizationMember** — organizationId FK, userId FK, role enum (OWNER/ADMIN/MEMBER/VIEWER) — composite unique
- **Invitation** — organizationId, email, role, token (unique cuid), invitedById, acceptedAt, expiresAt
- **Project** — organizationId FK, name, description, color, archivedAt, createdById
- **SwimLane** — projectId FK, name, position Float, color, archivedAt
- **Card** — swimLaneId FK, projectId FK, title, description, position Float, assigneeId?, dueDate?, archivedAt, createdById
- **Label** — projectId FK, name, color
- **CardLabel** — cardId + labelId composite PK (join table)
- **Comment** — cardId FK, authorId FK, content
- **RefreshToken** — userId FK, tokenHash (unique), expiresAt, revokedAt

All tables: `@map("snake_case")` for columns, `@@map("snake_case")` for tables. All FKs cascade on project/org delete.

### Position ordering strategy (`apps/api/src/lib/position.ts`)
- Append: `last.position + 1.0`
- Prepend: `first.position / 2.0`
- Between: `(prev.position + next.position) / 2.0`
- Rebalance when gap < 0.00001 (renumber in transaction)

On project creation, seed 3 default lanes: "To Do" (1.0), "In Progress" (2.0), "Done" (3.0).

---

## 3. API Endpoints

### Layered call chain
```
Request → Route → Middleware (auth, validate) → Controller → Service → Repository → Prisma
                                                                      ↓
                                                              socket.emit() after write
```

REST is the single write path. Socket.io is broadcast-only (server→client).

| Resource | Endpoints |
|---|---|
| Auth | `POST /auth/register` · `POST /auth/login` · `POST /auth/refresh` · `POST /auth/logout` · `GET /auth/me` |
| Organizations | CRUD on `/organizations` and `/:orgId` |
| Members | `GET/PATCH/DELETE /organizations/:orgId/members/:userId` |
| Invitations | `POST /:orgId/invitations` · `GET /invitations/:token` · `POST /invitations/:token/accept` |
| Projects | CRUD on `/organizations/:orgId/projects` and `/projects/:projectId` |
| Swim Lanes | CRUD + `PATCH /lanes/:laneId/position` |
| Cards | CRUD + `PATCH /cards/:cardId/move` |
| Comments | CRUD on `/cards/:cardId/comments` and `/comments/:commentId` |
| Labels | CRUD on `/projects/:projectId/labels` + attach/detach on cards |

---

## 4. Auth Flow

| Token | Lifetime | Transport | Storage |
|---|---|---|---|
| Access token | 15 min | Response body | Zustand (memory) |
| Refresh token | 7 days | httpOnly cookie | `refresh_tokens` table (SHA-256 hash) |

- Refresh rotation: revoke old + create new in one transaction
- Reuse detection: revoked token presented → revoke ALL user tokens
- Next.js middleware: cookie presence check only (edge runtime, no secrets)
- Express middleware: full JWT verification, attaches `req.user`

---

## 5. WebSocket Events

Rooms: `project:{projectId}`. Auth via JWT in handshake.

**Client → Server**: `join:project`, `leave:project`

**Server → Client**: `card:created/updated/moved/deleted`, `lane:created/updated/reordered/deleted`, `comment:added/updated/deleted`, `member:added/removed/roleChanged`

Frontend: subscribe in `useSocket.ts`, patch TanStack Query cache in-place (no refetch).

---

## 6. Implementation Sequence

1. **Foundation** — monorepo scaffold, shared package, Docker, Prisma schema + migrations
2. **API** — auth → orgs/members → projects/lanes/cards → middleware → Socket.io
3. **Web shell** — Next.js + Tailwind clay theme → auth pages → dashboard → board (static data)
4. **Integration** — TanStack Query → drag and drop → Socket.io real-time sync
5. **Polish** — modals/forms → labels/comments → role guards → error/loading/empty states

---

## 7. Verification Checklist

1. `docker compose up -d` → postgres healthy
2. `pnpm install` → workspace deps resolved
3. `pnpm --filter shared build` → `dist/` present
4. `pnpm db:migrate` → all tables created
5. `pnpm dev` → API :4000, Web :3000, no TS errors
6. Register/login → tokens issued correctly
7. Silent refresh → board loads in new tab without login
8. Create org → project → board with 3 default lanes
9. Create card → appears without page reload
10. Drag card → position persisted after reload
11. Two-browser real-time: move in A → appears in B within ~100ms
12. Invite user → accepts → appears in members list
13. VIEWER attempts DELETE → 403
14. 401 → interceptor refreshes → request retried transparently
15. Logout → redirect to login
