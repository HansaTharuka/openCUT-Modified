# OpenCut — Local Setup Notes

_Personal reference notes from getting this repo running locally. Not part of the official docs._

## Branches

| Branch | What it is |
|---|---|
| `main` | The from-scratch rewrite (per README). Just a scaffold — stub routes, no editor logic, no timeline/clip functionality yet. |
| **`deploy`** | **The functional legacy editor.** Full Next.js app with a real timeline (tracks, elements, keyframes, masks, effects, split/move/duplicate commands), clipboard, export, Postgres-backed auth/projects. This is the one to run if you want an actual working video editor. |
| `dev`, `staging` | Earlier states of the same legacy app, superseded by `deploy`. |
| `rewrite`, `desktop` | More rewrite-era scaffolding (same generation as `main`). |
| `ripple-editing`, `timeline-zoom`, `feature/track-placement`, `canvas-rendering`, etc. | Feature branches built on top of the legacy app (i.e. branched from what's now `deploy`). |

Currently checked out locally: `deploy` (tracking `origin/deploy`).

## Prerequisites installed this session

- **proto** (toolchain manager) → installed to `C:\Users\Hansa\.proto`, added to PATH via `C:\Users\Hansa\Documents\WindowsPowerShell\Profile.ps1`
- **moon** 2.3.3 and **bun** 1.3.11 (installed via proto) — only needed for the `main` branch's moonrepo setup, not strictly required for `deploy`
- **Docker Desktop** — already present on this machine, used to run Postgres/Redis

## Running `deploy` (the functional editor)

### 1. Start backing services (Postgres, Redis, serverless-redis-http)
```powershell
cd D:\SELife\hardcore-projects\OpenCut
docker compose up -d db redis serverless-redis-http
```

### 2. Env file
`apps/web/.env.local` was created from `apps/web/.env.example`, with a randomly generated `BETTER_AUTH_SECRET`. Placeholders left as-is (not functional until real keys are supplied):
- `MARBLE_WORKSPACE_KEY` — blog/CMS content won't load without a real key
- `FREESOUND_CLIENT_ID` / `FREESOUND_API_KEY` — sound-effects search (`/api/sounds/search`) won't work without real keys

Core editor functionality (timeline, clips, keyframes, effects, export) does not depend on these.

### 3. Install deps + migrate DB (one-time, or after pulling new migrations)
```powershell
$env:PATH = "C:\Users\Hansa\.proto\bin;$env:PATH"
cd apps\web
bun install
bun run db:migrate
```

### 4. Run — development mode
```powershell
bun run dev
```
→ http://localhost:3000
(Dev mode auto-loads the **react-scan** devtools overlay — the blue/purple boxes with component names like `TimelineTick`, `ResizeHandle` etc. when hovering/clicking elements. It's intentional dev tooling from `apps/web/src/app/layout.tsx`, stripped out in production.)

### 5. Run — production mode (locally)
```powershell
bun run build
bun run start
```
→ http://localhost:3000 (no react-scan overlay)

### Stop
```powershell
# Ctrl+C the dev/start process, or:
Get-Process -Id (Get-NetTCPConnection -LocalPort 3000).OwningProcess | Stop-Process
docker compose down
```

## API endpoints

### `deploy` branch (`apps/web/src/app/api`) — the real app
| Endpoint | Methods | Purpose |
|---|---|---|
| `/api/health` | `GET` | Health check → `"OK"` (200) |
| `/api/feedback` | `POST` | Submit feedback. Body: `{ message: string }`. Rate-limited (Redis); `429`/`400`/`201` responses |
| `/api/sounds/search` | `GET` | Freesound sound-effect search (needs real Freesound API keys) |
| `/api/auth/[...all]` | `GET`, `POST` | better-auth catch-all (sign-in, sign-up, session, callbacks, etc.) |

### `main` branch (`apps/api`, Cloudflare Worker via Elysia) — the rewrite's stub API
| Endpoint | Methods | Purpose |
|---|---|---|
| `/` | `GET` | `{ status: "ok" }` |
| `/health` | `GET` | `{ healthy: true, timestamp }` |
| `/echo` | `POST` | Body `{ message: string }`, echoes it back |

## Web routes

### `main` branch (`apps/web/src/routes`, TanStack Router) — placeholders only
| Route | Content |
|---|---|
| `/` | `"hello world!"` |
| `/editor` | `"Editor — Coming soon."` |

## Full cleanup (remove everything installed this session)

```powershell
# 1. Docker containers/images/volumes
cd D:\SELife\hardcore-projects\OpenCut
docker compose down -v
docker image rm postgres:17 redis:7-alpine hiett/serverless-redis-http:latest

# 2. Project build artifacts / installed packages
cd apps\web
Remove-Item -Recurse -Force node_modules, .next
Remove-Item .env.local

# 3. proto (pulled in moon + bun)
Remove-Item -Recurse -Force "$HOME\.proto"
# then manually remove the "# proto" block from:
# C:\Users\Hansa\Documents\WindowsPowerShell\Profile.ps1

# 4. Git branch (local only, never pushed)
git checkout main
git branch -D deploy
```
