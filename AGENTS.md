# AGENTS.md — bulb-api

Guidance for AI agents and contributors working in this repository. Read this
before changing code. It describes what the app does and the conventions the
existing code follows — match them.

## What this is

A small Rust API (axum 0.8) backed by PostgreSQL for controlling a single smart
bulb from an ESP8266/ESP32 or any HTTP client. Features: JWT auth (HTTP-only
cookies), bulb on/off state, and cron **schedules** that flip the bulb at local
times. OpenAPI docs are generated from the handlers and served by Swagger UI.

- **Stack:** axum 0.8, tokio, deadpool-postgres / tokio-postgres, refinery
  (migrations), utoipa + utoipa-axum + utoipa-swagger-ui, tokio-cron-scheduler,
  argon2 (password hashing), jsonwebtoken (HS256), chrono / chrono-tz.
- **Port:** `0.0.0.0:3000`. Swagger UI at `/docs`, raw spec at
  `/api-docs/openapi.json`.

## Commands

```bash
cargo run --bin migrate      # apply migrations — run first, and after every pull
cargo run                    # run the server (debug)
cargo build --locked --bins  # build all binaries
cargo clippy --locked --all-targets -- -D warnings   # CI treats warnings as errors
cargo test --locked          # run tests
cargo fmt --check            # informational only — repo is NOT rustfmt-clean yet
```

CI (`.github/workflows/ci.yml`) runs build + clippy (`-D warnings`) + tests + a
full `docker compose` smoke test that boots Postgres, migrates, and exercises
every endpoint. `deploy.yml` reuses it before building/pushing the image.

> The repo is **not** rustfmt-clean. Do not run `cargo fmt` across the whole
> tree unless asked — it will create a large unrelated diff. Format your own
> edits to match surrounding code.

## Layout

```
src/
├── main.rs        # startup: logging, dotenv, pool, scheduler, router, CORS, bind :3000
├── lib.rs         # crate root — declares the modules
├── state.rs       # AppState { pool, runner } + FromRef impls for per-handler extraction
├── db.rs          # deadpool Postgres pool from env vars
├── error.rs       # AppError enum + IntoResponse (JSON error envelope)
├── openapi.rs     # root OpenAPI document (ApiDoc) + cookie security scheme
├── api/
│   ├── mod.rs         # composes routers; applies auth middleware; 404 fallback
│   ├── response.rs    # ApiResponse<T> success envelope
│   ├── auth/          # dto / handlers / jwt / middleware / repo
│   ├── bulb/          # dto / handlers / repo
│   └── schedule/      # dto / handlers / repo + runner.rs (the cron scheduler)
└── bin/
    ├── migrate.rs   # applies migrations/ via refinery (embedded at compile time)
    └── seed.rs      # optional dev seed data
migrations/          # V{n}__{name}.sql, embedded into the migrate binary
esp8266/             # bulb-client.ino firmware
```

Each resource module is split by responsibility: **dto** (types + serde/utoipa),
**handlers** (HTTP layer), **repo** (SQL), and — for schedules — **runner** (the
in-memory cron jobs). Keep these boundaries: handlers never write SQL, repos
never touch HTTP types, the runner never knows about HTTP.

## API surface

### Public (no auth)

- `GET /bulb` — legacy flat shape `{ is_on, updated_at }`, `updated_at` is raw
  Postgres text. **FROZEN** — deployed IoT devices poll this exact path/shape.
  Never change it. New clients use `GET /v1/bulb`.
- `POST /v1/auth/register`, `POST /v1/auth/login`, `POST /v1/auth/refresh`,
  `POST /v1/auth/logout` — set/clear HTTP-only cookies.
- `GET /v1/auth/me` — requires a valid token (enforced by extractor).

### Protected (`/v1/bulb/*`, `/v1/schedules/*`)

Enforced by `auth_middleware` via `route_layer` in `api::router()`. `GET /bulb`
is explicitly exempted in the middleware.

- `GET /v1/bulb`, `PUT /v1/bulb` (`{"is_on":bool}`), `POST /v1/bulb/on`,
  `POST /v1/bulb/off`
- `POST /v1/schedules`, `GET /v1/schedules`, `GET /v1/schedules/{id}`,
  `PUT /v1/schedules/{id}` (any subset of `name`/`cron_expr`/`action`/`enabled`),
  `DELETE /v1/schedules/{id}`

### Response contract

Every `/v1/` endpoint wraps its payload:

```json
{ "success": true, "data": { ... } }
```

Errors use a matching envelope (`AppError` renders it):

```json
{ "success": false, "error": { "code": "bad_request", "message": "..." } }
```

Status mapping: `NotFound`→404 `not_found`, `BadRequest`→400 `bad_request`,
`Unauthorized`→401 `unauthorized`, `Internal`→500 `internal_error`. Internal
details are logged with `tracing::error!` and **never** returned to the client.

## Conventions

### Handlers (`handlers.rs`)

- Thin: extract → delegate to `repo` (and `runner` for schedules) → wrap in
  `ApiResponse` → return `Result<Json<...>, AppError>`.
- Every handler has a `#[utoipa::path(...)]` attribute — this is the **single**
  declaration of its method/path and feeds both axum and the OpenAPI doc. Add
  the attribute when adding a route.
- Parse path ids with the local `parse_id(&str) -> Result<Uuid, AppError>` helper
  rather than `Path<Uuid>`, so the 400 uses the standard envelope, not axum's
  plain-text rejection.
- **Validate before writing.** Action and cron are validated before the DB
  write so an invalid schedule can never be persisted.
- For schedules, ordering matters: (1) validate, (2) write to Postgres,
  (3) `runner.sync`/`runner.remove`. The DB is the source of truth; jobs follow.

### Repos (`repo.rs`)

- One function per operation, `async fn ...(pool: &Pool, ...) -> Result<T, AppError>`.
- Use `pool.get().await?` then `.query_opt` / `.query` / `.execute`. Convert
  "row not found" to `AppError::NotFound`, unexpected empties to
  `AppError::Internal`.
- Prefer `RETURNING {COLS}` with a `const COLS: &str` so list/get/create/update
  all share one column set. Cast timestamps `::TEXT` when the DTO field is
  `String` (this preserves the raw Postgres rendering used by the bulb v1 shape).
- Parameterized queries only (`$1`, `$2`, …). Never string-interpolate values.
- `bulb::repo` is `pub(crate)` because the schedule runner writes bulb state
  through it.

### DTOs (`dto.rs`)

- Derive `Serialize`/`Deserialize` and `ToSchema` as needed. Use
  `#[schema(example = ...)]` for useful OpenAPI examples.
- Model `Uuid` fields with `#[schema(value_type = String)]`.
- `action` is carried as a `String` in DTOs; the `Action` enum in
  `schedule/dto.rs` is the single source of truth for parsing `"on"`/`"off"` —
  both HTTP validation and the runner go through `Action::parse`.

### Errors

- Return `Result<_, AppError>` from handlers and repos; use `?`. Add new
  `From<...>` impls in `error.rs` when a new dependency's error should map in
  (see the existing pool/tokio-postgres/argon2/jsonwebtoken/scheduler impls).
- Do not leak internal error strings to clients — route them through
  `AppError::Internal`.

### State & wiring

- Share things through `AppState` (`pool`, `runner`) and add `FromRef` impls so
  handlers extract only what they use (`State<Pool>`, `State<Arc<ScheduleRunner>>`).
- Register new routes in the resource's `mod.rs` `router()` using
  `routes!(...)`. Handlers sharing a URL must be in the **same** `routes!` call.
- Merge public/protected routers in `api::router()`; protected routes go through
  `route_layer(auth_middleware)`.

### Comments & docs

- The codebase is **heavily documented** — `//!` module docs and `///` item docs
  explain *why*, not just *what*. Match this style: when you add non-obvious
  logic, add a short comment explaining the reason. Do not add noise comments
  restating the code.

### Naming

- Modules: lowercase, one per resource. Files: `mod.rs`, `dto.rs`, `handlers.rs`,
  `repo.rs`, `runner.rs`.
- Types: `PascalCase` (`BulbState`, `CreateScheduleRequest`, `ScheduleRunner`).
- Functions: `snake_case`, verb-first (`find`, `set`, `create_schedule`,
  `list_enabled`, `validate_cron`).

## Domain rules to preserve

- **Bulb is a singleton row** keyed `id = 1` (`BULB_ID`). `set` updates in place
  with `RETURNING`.
- **`GET /bulb` shape is frozen** (see above). Do not touch its path or fields.
- **Cron expressions have SIX fields, seconds first** (`0 53 13 * * *` = 13:53:00
  daily). Five-field crontab syntax is rejected with 400. Validated via
  `ScheduleRunner::validate_cron` before any DB write.
- **Timezone:** cron fields are read in `SCHEDULE_TZ` (default `Asia/Jakarta`).
  An invalid IANA name aborts at startup. Stored timestamps remain UTC.
  Caveat: the scheduler resolves the zone to a fixed offset when a job is built,
  so DST zones drift until restart; `Asia/Jakarta` (no DST) is exact.
- **Crash recovery:** jobs live only in memory. On startup `load_from_db`
  rebuilds every `enabled` schedule's job. Updating/deleting always replaces or
  removes the running job.
- **Auth:** JWT access + refresh tokens in HTTP-only `access_token` /
  `refresh_token` cookies (`SameSite=Lax`; `Secure` when `COOKIE_SECURE`).
  Bearer header is a fallback for the access token. Passwords hashed with
  argon2. Registration/login restricted to `ALLOWED_USERS` (comma-separated).
- **CORS:** mirror origin/methods/headers with `allow_credentials(true)` so
  cookie auth works from browsers and ESP32.

## Database & migrations

- Schema is managed by refinery migrations in `migrations/V{n}__{name}.sql`,
  embedded into the `migrate` binary at compile time.
- **Migrations are never applied automatically by the server** — run
  `cargo run --bin migrate` yourself.
- To change the schema, add a new `migrations/V{n}__{name}.sql`. **Never edit an
  already-applied migration** — refinery checksums and will refuse to run.
- Tables: `bulb_state` (singleton, `id = 1`), `schedules` (`id UUID` with
  `gen_random_uuid()`, `action CHECK IN ('on','off')`), `users` (`id UUID`,
  `username`, `password_hash`).

## Environment variables

See `.env.example`. Loaded via `dotenvy`.

| Variable | Required | Default | Purpose |
|---|---|---|---|
| `PG_HOST` | yes | — | Postgres host |
| `PG_PORT` | no | `5432` | Postgres port |
| `PG_USER` | yes | — | Postgres user |
| `PG_PASSWORD` | no | — | Postgres password |
| `PG_DBNAME` | yes | — | Database name |
| `PG_POOL_MAX_SIZE` | no | deadpool's | Max pooled connections |
| `SCHEDULE_TZ` | no | `Asia/Jakarta` | IANA tz for cron fields |
| `JWT_SECRET` | prod | built-in dev default | HS256 signing key |
| `JWT_ACCESS_EXPIRY_SECS` | no | `900` | Access token TTL |
| `JWT_REFRESH_EXPIRY_SECS` | no | `604800` | Refresh token TTL |
| `COOKIE_SECURE` | no | `false` | Set `Secure` on cookies |
| `ALLOWED_USERS` | yes | empty | Comma-separated allow-list for register/login |

Missing required vars (or a bad `SCHEDULE_TZ`) stop the process at startup on
purpose — fail fast rather than run misconfigured.

## Tests

- Unit tests live inline in the module under `#[cfg(test)] mod tests`.
- `tower` (`ServiceExt::oneshot`) is a dev-dependency for driving routers in
  tests (see `auth/middleware.rs` tests). Add `tower` tests for new middleware
  or handler behavior.
- End-to-end coverage lives in the CI `smoke` job (docker compose + curl).

## Git

- Commit messages follow Conventional Commits-ish style seen in history:
  `feat: ...`, `fix: ...`, `chore: ...`, `refactor: ...`.
- Do not commit unless asked. Do not commit secrets (`JWT_SECRET`,
  `PG_PASSWORD`, etc.) — production values come from repository secrets in
  `deploy.yml`.
