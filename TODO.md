# Avanza — Detailed Task List

Tasks tagged `[P]` can be executed in parallel by independent subagents once their prerequisites are met. Tasks tagged `[SEQ]` must run in sequence. Prerequisites are listed inline.

---

## Legend

| Tag | Meaning |
|---|---|
| `[P]` | Parallel — safe to run concurrently with other `[P]` tasks in the same phase |
| `[SEQ]` | Sequential — must complete before next task starts |
| `[ ]` | Not started |
| `[x]` | Complete |
| `[~]` | In progress |

---

## Phase 1 — Foundation

> Everything downstream depends on this phase. Run sequentially within the phase.

### 1.1 Repository & Tooling `[SEQ]`

- [ ] `[SEQ]` Initialize pnpm workspace: create `pnpm-workspace.yaml` listing `apps/*` and `packages/*`
- [ ] `[SEQ]` Create root `package.json` with workspace scripts (`dev`, `build`, `lint`, `typecheck`, `db:migrate`, `db:studio`, `db:seed`) and devDependencies (`turbo`, `prettier`, `typescript`)
- [ ] `[SEQ]` Create `turbo.json` with pipeline: `build` (dependsOn `^build`), `dev` (persistent, no cache), `lint` (dependsOn `^build`), `typecheck` (dependsOn `^build`)
- [ ] `[SEQ]` Create `tsconfig.base.json`: target ES2022, strict, esModuleInterop, moduleResolution NodeNext, skipLibCheck
- [ ] `[SEQ]` Create `.prettierrc` with consistent formatting config (single quotes, 2-space indent, trailing commas)
- [ ] `[SEQ]` Create `.gitignore` covering `node_modules`, `.next`, `dist`, `.env`, `.env.local`, `*.tsbuildinfo`
- [ ] `[SEQ]` Create `.env.example` with all required env var keys and placeholder values (no secrets)

### 1.2 Shared Package `[SEQ after 1.1]`

- [ ] `[SEQ]` Scaffold `packages/shared/`: `package.json` (name `@avanza/shared`), `tsconfig.json` extending base, `src/index.ts`
- [ ] `[SEQ]` Create `packages/shared/src/types/api.types.ts`: `ApiResponse<T>`, `PaginatedResponse<T>`, `ApiError`
- [ ] `[SEQ]` Create `packages/shared/src/types/socket.types.ts`: typed interfaces for every socket event payload (`CardCreatedEvent`, `CardMovedEvent`, `LaneCreatedEvent`, etc.)
- [ ] `[SEQ]` Create `packages/shared/src/schemas/auth.schema.ts`: `RegisterSchema`, `LoginSchema` (Zod)
- [ ] `[SEQ]` Create `packages/shared/src/schemas/organization.schema.ts`: `CreateOrgSchema`, `UpdateOrgSchema`, `InviteMemberSchema`
- [ ] `[SEQ]` Create `packages/shared/src/schemas/project.schema.ts`: `CreateProjectSchema`, `UpdateProjectSchema`
- [ ] `[SEQ]` Create `packages/shared/src/schemas/lane.schema.ts`: `CreateLaneSchema`, `UpdateLaneSchema`, `ReorderLaneSchema`
- [ ] `[SEQ]` Create `packages/shared/src/schemas/card.schema.ts`: `CreateCardSchema`, `UpdateCardSchema`, `MoveCardSchema`
- [ ] `[SEQ]` Create `packages/shared/src/schemas/index.ts` and `packages/shared/src/types/index.ts` re-exporting all
- [ ] `[SEQ]` Verify `pnpm --filter shared build` succeeds

### 1.3 Docker & Database `[P with 1.2]`

- [ ] `[P]` Create `docker/docker-compose.yml`: postgres:16-alpine, credentials, port 5432, named volume, healthcheck
- [ ] `[P]` Create `apps/api/prisma/schema.prisma` with full schema: User, Organization, OrganizationMember, Invitation, Project, SwimLane, Card, Label, CardLabel, Comment, RefreshToken, Role enum — all snake_case mapped
- [ ] `[SEQ after docker-compose and schema]` Run `docker compose -f docker/docker-compose.yml up -d` and verify healthy
- [ ] `[SEQ]` Run `pnpm db:migrate -- --name init` to generate initial migration
- [ ] `[SEQ]` Run `pnpm generate` (`prisma generate`) to emit Prisma Client

---

## Phase 2 — API (apps/api)

> Prerequisites: Phase 1 complete. Shared package built. DB migrated.

### 2.1 API Scaffold `[SEQ]`

- [ ] `[SEQ]` Scaffold `apps/api/`: `package.json` (deps: express, @prisma/client, socket.io, jsonwebtoken, bcryptjs, zod, cookie-parser, cors, express-rate-limit; devDeps: tsx, typescript, prisma, @types/*), `tsconfig.json` extending base
- [ ] `[SEQ]` Create `apps/api/src/index.ts`: create Express app, attach JSON/cookie/cors middleware, mount router, start HTTP server, attach Socket.io server
- [ ] `[SEQ]` Create `apps/api/src/lib/prisma.ts`: PrismaClient singleton (global pattern for dev hot-reload safety)

### 2.2 Core Library Utilities `[P after 2.1]`

- [ ] `[P]` Create `apps/api/src/lib/jwt.ts`: `signAccessToken(payload)`, `signRefreshToken()`, `verifyAccessToken(token)` — typed, using `ACCESS_TOKEN_SECRET` / `REFRESH_TOKEN_SECRET` env vars
- [ ] `[P]` Create `apps/api/src/lib/password.ts`: `hashPassword(plain)`, `comparePassword(plain, hash)` — bcrypt, rounds from `BCRYPT_ROUNDS` env var
- [ ] `[P]` Create `apps/api/src/lib/position.ts`: `appendPosition(lastPos?)`, `prependPosition(firstPos?)`, `betweenPositions(prev, next)`, `needsRebalance(gap)`, `rebalancePositions(items)` — pure functions, no Prisma

### 2.3 Middleware `[P after 2.1]`

- [ ] `[P]` Create `apps/api/src/middleware/auth.middleware.ts`: `requireAuth` — extracts Bearer token, verifies JWT, attaches `req.user: { sub: string; email: string }`, returns 401 on failure
- [ ] `[P]` Create `apps/api/src/middleware/validate.middleware.ts`: `validate(schema: ZodSchema)` factory — runs `safeParse` on `req.body`, returns 400 with flattened Zod errors on failure, assigns `req.body = result.data` on success
- [ ] `[P]` Create `apps/api/src/middleware/error.middleware.ts`: `AppError` base class + subclasses (`BadRequestError`, `UnauthorizedError`, `ForbiddenError`, `NotFoundError`, `ConflictError`); global Express error handler mapping these to HTTP status codes
- [ ] `[P]` Create `apps/api/src/middleware/rateLimit.middleware.ts`: `authRateLimit` (10 req/min for auth routes), `apiRateLimit` (300 req/min for everything else) using `express-rate-limit`

### 2.4 Auth Module `[P after 2.2 and 2.3]`

- [ ] `[SEQ within module]` Create `apps/api/src/repositories/user.repository.ts`: `findByEmail(email)`, `findById(id)`, `create(data)`
- [ ] `[SEQ within module]` Create `apps/api/src/repositories/refreshToken.repository.ts`: `create(userId, tokenHash, expiresAt)`, `findByHash(hash)`, `revoke(id)`, `revokeAllForUser(userId)`
- [ ] `[SEQ within module]` Create `apps/api/src/services/auth.service.ts`: `register(dto)`, `login(dto)`, `refresh(rawToken)`, `logout(rawToken)` — uses user.repository, refreshToken.repository, jwt, password lib, throws typed errors
- [ ] `[SEQ within module]` Create `apps/api/src/controllers/auth.controller.ts`: handlers for register, login, refresh, logout, me — call service, set/clear refresh cookie, return access token
- [ ] `[SEQ within module]` Create `apps/api/src/routes/auth.routes.ts`: mount controller handlers, apply `authRateLimit` and `validate()` middleware

### 2.5 Organization & Member Module `[P after 2.3]`

- [ ] `[P]` Create `apps/api/src/repositories/organization.repository.ts`: `findById`, `findAllForUser`, `create`, `update`, `delete`
- [ ] `[P]` Create `apps/api/src/repositories/invitation.repository.ts`: `create`, `findByToken`, `accept`, `findPendingForOrg`
- [ ] `[P]` Create `apps/api/src/services/organization.service.ts`: create org (also creates OWNER membership in transaction), update, delete (OWNER only), list members, change role (ADMIN+), remove member (ADMIN+)
- [ ] `[P]` Create `apps/api/src/services/invitation.service.ts`: create invitation (ADMIN+, 7-day expiry), preview by token (public), accept (transaction: create membership, mark accepted), list pending
- [ ] `[P]` Create `apps/api/src/controllers/organizations.controller.ts` and `apps/api/src/controllers/invitations.controller.ts`
- [ ] `[P]` Create `apps/api/src/routes/organizations.routes.ts` and `apps/api/src/routes/invitations.routes.ts`

### 2.6 Project Module `[P after 2.5]`

- [ ] `[P]` Create `apps/api/src/repositories/project.repository.ts`: `findById`, `findAllForOrg`, `create`, `update`, `archive`
- [ ] `[P]` Create `apps/api/src/services/project.service.ts`: create (validates org membership, creates project, seeds 3 default lanes in transaction), update, archive, get with lanes+cards
- [ ] `[P]` Create `apps/api/src/controllers/projects.controller.ts`
- [ ] `[P]` Create `apps/api/src/routes/projects.routes.ts`

### 2.7 Swim Lane Module `[P after 2.6]`

- [ ] `[P]` Create `apps/api/src/repositories/lane.repository.ts`: `findAllForProject`, `findById`, `create`, `update`, `archive`, `updatePosition`
- [ ] `[P]` Create `apps/api/src/services/lane.service.ts`: create (append position), update name/color, reorder (calculates new position using `lib/position.ts`, rebalances if needed), archive
- [ ] `[P]` Create `apps/api/src/controllers/lanes.controller.ts`
- [ ] `[P]` Create `apps/api/src/routes/lanes.routes.ts`

### 2.8 Card Module `[P after 2.7]`

- [ ] `[P]` Create `apps/api/src/repositories/card.repository.ts`: `findById`, `findAllForLane`, `findAllForProject`, `create`, `update`, `move`, `archive`
- [ ] `[P]` Create `apps/api/src/services/card.service.ts`: create (append position in lane), update, move (cross-lane: recalculate position in target lane, rebalance if needed), archive, assign/unassign
- [ ] `[P]` Create `apps/api/src/controllers/cards.controller.ts`
- [ ] `[P]` Create `apps/api/src/routes/cards.routes.ts`

### 2.9 Comment & Label Modules `[P after 2.8]`

- [ ] `[P]` Create `apps/api/src/repositories/comment.repository.ts`: `findAllForCard`, `findById`, `create`, `update`, `delete`
- [ ] `[P]` Create `apps/api/src/services/comment.service.ts`: create, update (author only), delete (author or ADMIN+)
- [ ] `[P]` Create `apps/api/src/controllers/comments.controller.ts` and `apps/api/src/routes/comments.routes.ts`
- [ ] `[P]` Create `apps/api/src/repositories/label.repository.ts`: `findAllForProject`, `create`, `update`, `delete`, `attachToCard`, `detachFromCard`
- [ ] `[P]` Create `apps/api/src/services/label.service.ts`: CRUD, attach/detach
- [ ] `[P]` Create `apps/api/src/controllers/labels.controller.ts` and `apps/api/src/routes/labels.routes.ts`

### 2.10 Socket.io Server `[SEQ after 2.4–2.9]`

- [ ] `[SEQ]` Create `apps/api/src/socket/socket.singleton.ts`: `setIO(io)`, `getIO()` — module-level singleton so controllers can emit without passing `io` around
- [ ] `[SEQ]` Create `apps/api/src/socket/socket.server.ts`: attach to HTTP server, authenticate via `handshake.auth.token` (JWT verify), handle `join:project` (verify membership, `socket.join(room)`), handle `leave:project`, handle `disconnect`
- [ ] `[SEQ]` Update all write endpoints (card create/update/move/delete, lane create/update/reorder/delete, comment CRUD, member changes) to call `getIO().to('project:'+id).emit(event, payload)` after successful DB write

### 2.11 API Integration `[SEQ after 2.10]`

- [ ] `[SEQ]` Wire all route files into `apps/api/src/index.ts` under `/` prefix
- [ ] `[SEQ]` Attach global error middleware last in Express chain
- [ ] `[SEQ]` Run `pnpm typecheck --filter api` — fix all TS errors
- [ ] `[SEQ]` Smoke test with curl/Postman: register, login, refresh, create org, create project, create card, move card, real-time socket

### 2.12 Database Seed `[P with 2.11]`

- [ ] `[P]` Create `apps/api/prisma/seed.ts`: create demo user, org, project with 3 lanes, sample cards per lane

---

## Phase 3 — Web Shell (apps/web)

> Prerequisites: Phase 1 complete. Can start Phase 3 in parallel with Phase 2.

### 3.1 Next.js Scaffold `[SEQ]`

- [ ] `[SEQ]` Scaffold `apps/web/` with Next.js 14 App Router, TypeScript, Tailwind (via `create-next-app` or manual)
- [ ] `[SEQ]` Create `apps/web/tailwind.config.ts`: extend with `clay` color palette, `clay-*` boxShadow tokens, `clay-*` borderRadius tokens, keyframe animations for lift/press
- [ ] `[SEQ]` Update `apps/web/app/globals.css`: import Tailwind directives, set `body { background: theme(colors.clay.base) }`, font stack
- [ ] `[SEQ]` Create `apps/web/next.config.ts`: rewrite `/api/:path*` → `http://localhost:4000/:path*`
- [ ] `[SEQ]` Create `apps/web/lib/cn.ts`: `cn(...inputs)` using `clsx` + `tailwind-merge`

### 3.2 State & Providers `[P after 3.1]`

- [ ] `[P]` Create `apps/web/store/auth.store.ts`: Zustand store `{ user, accessToken, setAuth, clearAuth }` — access token in memory only
- [ ] `[P]` Create `apps/web/store/ui.store.ts`: Zustand store `{ activeModal, modalProps, openModal, closeModal }`
- [ ] `[P]` Create `apps/web/store/socket.store.ts`: Zustand store `{ socket, setSocket, clearSocket }`
- [ ] `[P]` Create `apps/web/lib/api.ts`: axios instance pointing to `/api`, request interceptor attaching `Authorization: Bearer {accessToken}` from Zustand, response interceptor handling 401 (mutex-guarded refresh → retry)
- [ ] `[P]` Create `apps/web/lib/queryClient.ts`: TanStack Query client with sensible defaults (staleTime 1 min, retry 1)
- [ ] `[P]` Create `apps/web/providers/QueryProvider.tsx`: client component wrapping children in `QueryClientProvider`
- [ ] `[P]` Create `apps/web/providers/SocketProvider.tsx`: client component — on mount, read access token from Zustand, create `socket.io-client` instance pointing to `NEXT_PUBLIC_WS_URL`, store in `socket.store`, disconnect on unmount
- [ ] `[P]` Create `apps/web/middleware.ts`: edge middleware checking `refresh_token` cookie presence, redirecting `/dashboard*`, `/projects/*`, `/settings/*` to `/login`

### 3.3 UI Primitives (claymorphism) `[P after 3.1]`

- [ ] `[P]` Create `apps/web/components/ui/Button.tsx`: variants (primary, ghost, danger), sizes (sm, md, lg), clay shadow + hover lift, loading spinner state, disabled state
- [ ] `[P]` Create `apps/web/components/ui/Input.tsx`: text input with clay-inset shadow, label, error message, forwarded ref
- [ ] `[P]` Create `apps/web/components/ui/Modal.tsx`: React Portal to `document.body`, backdrop blur, focus trap, Escape key close, clay-lg shadow + clay-xl radius
- [ ] `[P]` Create `apps/web/components/ui/Avatar.tsx`: initials fallback, size variants, clay-pill radius
- [ ] `[P]` Create `apps/web/components/ui/Badge.tsx`: color dot + label, label-only variant, clay-pill radius
- [ ] `[P]` Create `apps/web/components/ui/Dropdown.tsx`: trigger + portal menu, keyboard navigation, outside click close
- [ ] `[P]` Create `apps/web/components/ui/Tooltip.tsx`: hover tooltip via Radix or custom, clay-sm shadow
- [ ] `[P]` Create `apps/web/components/ui/Spinner.tsx`: CSS animation, size variants, matches clay color palette
- [ ] `[P]` Create `apps/web/components/ui/ColorDot.tsx`: solid circle, accepts hex or named clay color

### 3.4 Auth Pages `[P after 3.2 and 3.3]`

- [ ] `[P]` Create `apps/web/app/(auth)/layout.tsx`: centered card, full-height clay-base background, no sidebar
- [ ] `[P]` Create `apps/web/components/forms/LoginForm.tsx`: email + password fields, React Hook Form + Zod `LoginSchema`, submit → `POST /api/auth/login`, update `auth.store`, redirect to `/dashboard`
- [ ] `[P]` Create `apps/web/app/(auth)/login/page.tsx`: render `LoginForm`, link to register
- [ ] `[P]` Create `apps/web/components/forms/RegisterForm.tsx`: name + email + password + confirm, `RegisterSchema` validation, submit → `POST /api/auth/register`, auto-login, redirect to `/dashboard`
- [ ] `[P]` Create `apps/web/app/(auth)/register/page.tsx`: render `RegisterForm`, link to login
- [ ] `[P]` Create `apps/web/app/(auth)/accept-invite/page.tsx`: reads `?token=` from search params, calls `GET /api/invitations/:token` for preview (org name, role), confirm button calls `POST /api/invitations/:token/accept`, redirect to dashboard or login

### 3.5 App Layout & Navigation `[P after 3.2 and 3.3]`

- [ ] `[P]` Create `apps/web/hooks/useAuth.ts`: on mount, call `POST /api/auth/refresh` to hydrate Zustand from cookie; expose `user`, `isLoading`, `logout`
- [ ] `[P]` Create `apps/web/components/layout/OrgSwitcher.tsx`: dropdown listing user's orgs, "Create org" option, highlights active org by slug
- [ ] `[P]` Create `apps/web/components/layout/Sidebar.tsx`: org logo + OrgSwitcher, project list for active org, settings link, user avatar + logout
- [ ] `[P]` Create `apps/web/components/layout/Header.tsx`: breadcrumb (org / project), optional action buttons slot
- [ ] `[P]` Create `apps/web/app/(app)/layout.tsx`: client component — runs `useAuth` for silent refresh, renders `Sidebar` + `Header` + `SocketProvider` + `{children}`

### 3.6 Dashboard Page `[SEQ after 3.5]`

- [ ] `[SEQ]` Create `apps/web/hooks/useProjects.ts`: TanStack Query wrapping `GET /api/organizations/:orgId/projects`
- [ ] `[SEQ]` Create `apps/web/app/(app)/dashboard/page.tsx`: async server component fetching projects via cookie-forwarded request; renders project grid cards (clay-md style) with name, color, lane count; "New Project" button opens `CreateProjectModal`
- [ ] `[SEQ]` Create `apps/web/app/(app)/dashboard/loading.tsx`: skeleton grid of 6 placeholder clay cards
- [ ] `[SEQ]` Create `apps/web/components/forms/CreateProjectForm.tsx`: name, description, color picker using clay color palette; `CreateProjectSchema`; submit → `POST /api/organizations/:orgId/projects`; invalidates projects query

### 3.7 Board Components `[P after 3.5]`

- [ ] `[P]` Create `apps/web/hooks/useLanes.ts`: TanStack Query wrapping `GET /api/projects/:projectId/lanes`
- [ ] `[P]` Create `apps/web/hooks/useCards.ts`: TanStack Query wrapping `GET /api/projects/:projectId/cards`
- [ ] `[P]` Create `apps/web/hooks/useOptimisticMove.ts`: calculates new local position for a card move before server response; returns `applyOptimisticMove(cards, cardId, toLaneId, afterCardId?)`
- [ ] `[P]` Create `apps/web/components/board/KanbanCard.tsx`: displays title, label badges, due date chip, assignee avatar, priority indicator — all clay-sm styled, non-interactive display component
- [ ] `[P]` Create `apps/web/components/board/DraggableCard.tsx`: wraps `KanbanCard` with `useDraggable` from `@dnd-kit/core`; `data: { type: 'card', cardId, laneId }`
- [ ] `[P]` Create `apps/web/components/board/DroppableLane.tsx`: wraps lane content with `useDroppable`; `data: { type: 'lane', laneId }`; visual highlight on `isOver`
- [ ] `[P]` Create `apps/web/components/board/DragOverlay.tsx`: renders ghost `KanbanCard` during drag with `shadow-clay-lifted scale-105 rotate-1`
- [ ] `[P]` Create `apps/web/components/board/SwimLane.tsx`: lane header (name, card count, add button, kebab menu), `DroppableLane` wrapper, vertically scrollable card list
- [ ] `[P]` Create `apps/web/components/board/AddLaneButton.tsx`: dashed clay-sm button that opens `CreateLaneModal`
- [ ] `[SEQ after P above]` Create `apps/web/components/board/KanbanBoard.tsx`: `DndContext` with `PointerSensor` (activation distance 8px), `closestCorners` collision, `onDragStart` (set `activeCard`), `onDragEnd` (optimistic update + `PATCH /cards/:id/move`), renders horizontal scroll list of `SwimLane` + `AddLaneButton`, `DragOverlay`

### 3.8 Board Page `[SEQ after 3.7]`

- [ ] `[SEQ]` Create `apps/web/app/(app)/projects/[projectId]/page.tsx`: async server component — fetch board data (lanes + cards), render `KanbanBoard` with initial data as `initialData` for TanStack Query
- [ ] `[SEQ]` Create `apps/web/app/(app)/projects/[projectId]/loading.tsx`: skeleton of 3 clay lane columns with placeholder cards
- [ ] `[SEQ]` Create `apps/web/app/(app)/projects/[projectId]/error.tsx`: error boundary with retry button

---

## Phase 4 — Integration

> Prerequisites: Phase 2 API running. Phase 3 web shell complete.

### 4.1 TanStack Query Wiring `[SEQ]`

- [ ] `[SEQ]` Wire `useLanes` and `useCards` to API — verify board renders live data
- [ ] `[SEQ]` Add mutation in `KanbanBoard.tsx`: `useMutation` wrapping `PATCH /api/cards/:id/move`, optimistic update via `useOptimisticMove`, rollback via `onError`
- [ ] `[SEQ]` Add create-card mutation in `CreateCardModal` → `POST /api/lanes/:id/cards` → invalidate cards query
- [ ] `[SEQ]` Add update-card mutation in `EditCardModal` → `PATCH /api/cards/:id` → invalidate card query
- [ ] `[SEQ]` Add delete-card mutation in `ConfirmDeleteModal` → `DELETE /api/cards/:id` → invalidate cards query

### 4.2 Socket.io Real-time Sync `[SEQ after 4.1]`

- [ ] `[SEQ]` Create `apps/web/hooks/useSocket.ts`: subscribe to all server→client socket events; for each event, call `queryClient.setQueryData(...)` to patch the relevant query cache entry in-place (no invalidation/refetch)
- [ ] `[SEQ]` In `apps/web/app/(app)/projects/[projectId]/page.tsx` (client portion): emit `join:project` on mount, `leave:project` on unmount
- [ ] `[SEQ]` End-to-end test: open board in two browsers, move card in one, confirm it appears in the other within ~100ms

### 4.3 Lane Drag & Drop `[SEQ after 4.2]`

- [ ] `[SEQ]` Extend `KanbanBoard.tsx` to support lane reordering: add `SortableContext` over lanes, distinguish card vs lane in `onDragEnd` via `data.type`, call `PATCH /api/lanes/:id/position` on lane drop

---

## Phase 5 — Polish

> Can fan out into parallel subagents per feature.

### 5.1 Modals & Forms `[P]`

- [ ] `[P]` Create `apps/web/components/modals/CreateCardModal.tsx`: title (required), description (optional textarea), assignee picker (members dropdown), due date (date input), labels multi-select; full `CardForm` with validation
- [ ] `[P]` Create `apps/web/components/modals/EditCardModal.tsx`: same as create, pre-filled from card data; delete button at bottom
- [ ] `[P]` Create `apps/web/components/modals/InviteMemberModal.tsx`: email input, role select, submit → `POST /api/organizations/:orgId/invitations`, show copy-link success state
- [ ] `[P]` Create `apps/web/components/modals/ConfirmDeleteModal.tsx`: generic confirmation with item name, confirm/cancel buttons
- [ ] `[P]` Wire modal open/close through `ui.store.ts` — `openModal('editCard', { cardId })` → `EditCardModal` reads from `ui.store`

### 5.2 Labels Feature `[P]`

- [ ] `[P]` Create `apps/web/hooks/useLabels.ts`: TanStack Query wrapping `GET /api/projects/:projectId/labels`
- [ ] `[P]` Create `apps/web/app/(app)/projects/[projectId]/settings/page.tsx`: project name/description edit, label management (create label with name + color, delete), danger zone (archive project)
- [ ] `[P]` Add label attach/detach in `EditCardModal` — optimistic UI, calls `POST/DELETE /api/cards/:id/labels/:labelId`

### 5.3 Comments Feature `[P]`

- [ ] `[P]` Create `apps/web/hooks/useComments.ts`: TanStack Query wrapping `GET /api/cards/:cardId/comments`
- [ ] `[P]` Add comment thread panel inside `EditCardModal`: scrollable list of comments with author avatar + timestamp, text input at bottom, submit → `POST /api/cards/:id/comments`, delete own comments
- [ ] `[P]` Subscribe to `comment:added/updated/deleted` in `useSocket.ts` and patch comments query cache

### 5.4 Settings Pages `[P]`

- [ ] `[P]` Create `apps/web/app/(app)/settings/layout.tsx`: two-column layout with settings nav (Profile, Members)
- [ ] `[P]` Create `apps/web/app/(app)/settings/page.tsx`: profile form (name, avatar URL), submit → `PATCH /api/users/me`
- [ ] `[P]` Create `apps/web/app/(app)/settings/members/page.tsx`: table of org members (name, email, role, joined date), change role dropdown (ADMIN+), remove button (ADMIN+), "Invite Member" button → `InviteMemberModal`, pending invitations list

### 5.5 Role Guards `[P after 5.4]`

- [ ] `[P]` Create `apps/web/hooks/useCurrentMember.ts`: looks up current user's role in active org from members query
- [ ] `[P]` Apply role-based visibility throughout UI: hide "Add card", "Edit card", "Delete card", "Add lane" for VIEWER; hide "Archive project", member management for non-ADMIN; all guarded in components, not routes (API is the real guard)

### 5.6 Error, Loading & Empty States `[P]`

- [ ] `[P]` Add loading skeletons: `dashboard/loading.tsx` (project grid), `projects/[projectId]/loading.tsx` (lane columns + cards)
- [ ] `[P]` Add empty states: empty dashboard ("Create your first project" CTA), empty lane ("No cards yet" with add button), empty org members (invite CTA)
- [ ] `[P]` Add `not-found.tsx` at `app/(app)/projects/[projectId]/` for unknown project IDs
- [ ] `[P]` Add toast notifications (or inline alerts) for mutation errors — use a lightweight solution (react-hot-toast or custom)

---

## Phase 6 — Verification

> Run end-to-end against the checklist in `docs/PLAN.md § 7`.

- [ ] `[SEQ]` Docker Postgres healthy
- [ ] `[SEQ]` `pnpm install` — all workspace deps resolved
- [ ] `[SEQ]` `pnpm --filter shared build` — dist present
- [ ] `[SEQ]` `pnpm db:migrate` — all tables created
- [ ] `[SEQ]` `pnpm dev` — API :4000, Web :3000, zero TS errors
- [ ] `[SEQ]` Register → 201, access token in body, refresh cookie set
- [ ] `[SEQ]` Login → 200
- [ ] `[SEQ]` Silent refresh in new tab → board loads without login prompt
- [ ] `[SEQ]` Create org → project → board with 3 default lanes
- [ ] `[SEQ]` Create card → appears without page reload
- [ ] `[SEQ]` Drag card → position persisted after reload
- [ ] `[SEQ]` Two-browser real-time: drag in A → appears in B within ~100ms
- [ ] `[SEQ]` Invite flow end-to-end
- [ ] `[SEQ]` VIEWER → 403 on DELETE card
- [ ] `[SEQ]` 401 → auto-refresh → retry transparent to UI
- [ ] `[SEQ]` Logout → redirect to login
