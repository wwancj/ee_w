# ee_w - WireGuard VPN + Web Admin UI

Forked from [wg-easy](https://github.com/wg-easy/wg-easy). Nuxt 3 full-stack application for managing WireGuard VPN clients.

## Tech Stack

- **Frontend:** Nuxt 3 (Vue 3), Pinia, Tailwind CSS 3, Radix Vue, ApexCharts
- **Backend:** Nitro, Drizzle ORM + SQLite (libsql), argon2, zod v4, otpauth
- **CLI:** citty + esbuild
- **Infra:** Docker (Alpine multi-stage), pnpm 10.33.3, Node 24 LTS
- **Docs:** MkDocs Material

## Project Structure

```
src/
├── app/                  # Frontend (Vue/Nuxt)
│   ├── components/       # UI components (Admin/, Base/, ClientCard/, Clients/, Form/, Header/, Icons/, Panel/, Ui/)
│   ├── pages/            # Routes (index, login, me, admin/*, clients/[id], setup/*)
│   ├── stores/           # Pinia stores (auth, clients, global, setup, toast)
│   ├── composables/      # useColorMode, useSubmit
│   ├── layouts/          # default, setup
│   └── middleware/        # auth.global.ts
├── server/               # Backend (Nitro)
│   ├── api/              # REST endpoints (session, client, admin, me, setup, information)
│   ├── routes/           # cnf/[oneTimeLink], metrics/prometheus, metrics/json
│   ├── database/         # Drizzle schema, migrations, repositories (client, user, general, interface, hooks, oneTimeLink, userConfig)
│   ├── utils/            # WireGuard, wgHelper, firewall, handler, session, password, types, ip, qr, config, cmd, Database
│   ├── middleware/        # setup.ts
│   └── plugins/          # manager.ts (startup/shutdown)
├── cli/                  # CLI tools (admin:reset, clients:list, clients:qr)
├── shared/               # permissions (RBAC), time utils
├── i18n/                 # 22 locales, localeDetector
└── test/                 # Vitest unit tests
```

## Key Commands

```bash
# Development (Docker)
pnpm dev                    # Start dev server in Docker
pnpm cli:dev                # Run CLI in Docker

# Build
pnpm build                  # Docker build (root)
cd src && pnpm build        # Nuxt + CLI build (local)

# Code Quality (from src/)
pnpm lint                   # ESLint
pnpm format                 # Prettier write
pnpm format:check           # Prettier check
pnpm typecheck              # vue-tsc
pnpm check:all              # typecheck + lint + format:check + build

# Database
pnpm db:generate            # Generate Drizzle migrations

# Testing
pnpm test:unit              # Vitest unit tests
```

## Key Patterns

- **Permission checking:** API routes use `definePermissionEventHandler` with `checkPermissions` callback (enforced at runtime)
- **Setup flow:** `defineSetupEventHandler` with step numbers; middleware redirects to correct step
- **Zod + i18n:** `validateZod` wraps Zod with i18n-aware error translation
- **Repository pattern:** Each entity has `schema.ts`, `service.ts`, `types.ts`; services use Drizzle prepared statements
- **Auto-imports:** Server utils (Database, WireGuard, wg, firewall, exec, etc.) are auto-imported via Nitro
- **Test exports:** Server utils expose internals via `*TestExports` objects for testing
- **Database singleton:** `Database.ts` uses Proxy null-object pattern; initialized async on startup
- **WireGuard abstraction:** `wg` object in `wgHelper.ts` abstracts `wg`/`awg` CLI calls
- **Auth:** Session-based (cookie) + HTTP Basic; configurable timeout
- **Cron:** 60s interval for client expiry and one-time link cleanup

## Path Aliases

- `#db` -> `./server/database/`
- `~~/` -> project root
- `~/` -> `src/`

## Environment Variables

| Var | Default | Description |
|-----|---------|-------------|
| `PORT` | `51821` | Web UI port |
| `HOST` | `0.0.0.0` | Bind address |
| `INSECURE` | `false` | Allow HTTP |
| `INIT_ENABLED` | `false` | Auto-setup from env |
| `DISABLE_IPV6` | `false` | Disable IPv6 |
| `DEBUG` | `Server,WireGuard,Database,CMD` | Debug namespaces |
| `EXPERIMENTAL_AWG` | - | Enable AmneziaWG mode |

## Naming Conventions

- API routes: `[resource].[method].ts` (e.g., `session.post.ts`)
- Vue components: PascalCase, grouped by directory
- Stores: camelCase files, PascalCase store names
- Repository files: `schema.ts`, `service.ts`, `types.ts`
