# Dhaba Express Online — Specification

## 1. Overview

Dhaba Express Online is a FastAPI web API (plus a ready static web page) for a
small restaurant. Customers register, log in, browse the menu, place orders and
cancel them while still `placed`. Staff trigger the kitchen, which charges a
pretend payment company, cooks orders on a limited number of "stoves", computes
the delivery time from live weather, and updates statuses in the background.
Customers watch their order change **live** over Server-Sent Events (SSE).
Staff can read a sales report.

The starter kit ships the database tables, custom errors, logging, retry
helper, pretend payment company, static front end and **67 tests**. The API
implementation is split into 7 milestones; a milestone is complete when its
test file passes.

## 2. Technology Stack

| Concern | Choice |
|---|---|
| Web framework | FastAPI 0.169.1 (Starlette, Uvicorn) |
| Validation / settings | Pydantic 2.14, pydantic-settings |
| Database | SQLModel 0.0.53 on SQLite (`db/dhaba.db`) |
| Auth | PyJWT (HS256), pwdlib Argon2 password hashes, OAuth2 password flow |
| HTTP client | httpx2 |
| Tests | pytest + TestClient |
| Packaging | uv (`pyproject.toml`, `uv.lock`) |

## 3. Configuration (`app/config.py`)

All settings are read from environment variables / `.env` via `Settings`
(`@lru_cache` so `.env` is read once).

| Setting | Type | Rule | Default |
|---|---|---|---|
| `app_name` | str | — | `Dhaba Express Online` |
| `database_url` | str | — | `sqlite:///./db/dhaba.db` |
| `secret_key` | str | required, min length 32 | — |
| `algorithm` | str | — | `HS256` |
| `token_minutes` | int | 1..1440 | 30 |
| `staff_username` | str | — | `owner` |
| `staff_password` | str | required, min length 8 | — |
| `stoves` | int | 1..10 | 2 |
| `cook_seconds` | float | >= 0 | 2 |
| `payment_timeout` | float | > 0 | 2 |
| `payment_fail_rate` | float | 0..1 | 0.2 |
| `payment_max_delay` | float | >= 0 | 3 |
| `weather_url` | str | — | `https://api.open-meteo.com/v1/forecast` |
| `city_lat` | float | — | 24.86 |
| `city_lon` | float | — | 67.01 |
| `poll_seconds` | float | > 0 | 0.5 |
| `events_max_seconds` | float | > 0 | 300 |

## 4. Data Model (`app/models.py` — READY)

- **User**: `id`, `username` (unique, indexed), `password_hash`, `role`
  (`customer` | `staff`), `created_at`.
- **Dish**: `id`, `name` (unique), `price` (rupees), `spicy`, `available`.
- **Order**: `id`, `user_id`, `status` (default `placed`), `total`, `address`,
  `note`, `delivery_minutes`, `created_at`, `items` (list of `OrderItem`).
- **OrderItem**: `id`, `order_id`, `dish_id`, `dish_name`, `quantity`,
  `unit_price` (price on the day of the order), `line_total`.

On first start, if no dish exists, the 8 seeded dishes (`MENU`) are inserted
(Nihari is `available=False`, sold out today).

## 5. Public Schemas (`app/schemas.py`)

Table models are never returned directly.

- **UserCreate**: `username` (3–20 chars, `^[a-z0-9_]+$`, stripped and
  lower-cased *before* validation), `password` (8–64 chars).
- **UserPublic** (from attributes): `id`, `username`, `role` — never the hash.
- **Token**: `access_token`, `token_type` (default `bearer`).
- **DishPublic** (from attributes): `id`, `name`, `price`, `spicy`.
- **MenuFilter** (extra fields forbidden): optional `max_price` (>= 1),
  `spicy` (bool), `search` (max 30 chars).
- **OrderItemIn**: `dish_id` (>= 1), `quantity` (1–20, default 1).
- **OrderCreate**: `items` list of 1–10 `OrderItemIn` with no duplicate
  `dish_id` (error message contains "only once"); `address` stripped then
  10–200 chars; optional `note` <= 200 chars.
- **OrderItemPublic** (from attributes): `dish_id`, `dish_name`, `quantity`,
  `unit_price`, `line_total`.
- **OrderPublic** (from attributes): `id`, `status` (`OrderStatus`), `total`,
  `address`, `note`, `delivery_minutes`, `created_at`, `items`, plus computed
  `item_count` = sum of quantities.
- **StatusEvent**: `order_id`, `status` (`OrderStatus`), `delivery_minutes`.
- **CookStarted**: `waiting`.
- **SalesReport**: `orders`, `by_status` (dict str->int), `revenue`,
  `best_seller` (str | None).

`OrderStatus` = `placed | paying | paid | cooking | delivered | failed |
cancelled`; final statuses = `delivered`, `failed`, `cancelled`.

## 6. API Contract

| Method & path | Access | Behaviour |
|---|---|---|
| `GET /health` | public | `{"status": "ok", "app": <app_name>}` |
| `GET /menu` | public | Available dishes sorted by name, filtered by `MenuFilter` query model (`max_price`, `spicy`, `search` case-insensitive substring). Unknown filter → 422. |
| `GET /menu/{dish_id}` | public | `DishPublic`; unknown or unavailable → 404 `Dish not found`; id < 1 → 422. |
| `POST /auth/register` | public | 201 `UserPublic`; duplicate username → 409 `Username already taken`. |
| `POST /auth/token` | public | OAuth2 form (`username`, `password`) → `Token`. Wrong name or password → 401 `Incorrect username or password` (same message/timing for both). |
| `GET /auth/me` | logged in | `UserPublic` of the token owner; any bad/missing/expired/forged token → 401. |
| `POST /orders` | logged in | 201 `OrderPublic`. Prices/totals always read from the database; unknown dish → 400 `We do not sell dish {id}`; unavailable → 400 `{name} is sold out today`. |
| `GET /orders` | logged in | Own orders only, newest first; filters: optional `status`, `limit` 1..50 (default 20), `offset` >= 0 (default 0). |
| `GET /orders/{id}` | owner or staff | `OrderPublic`; missing or someone else's order → 404 `Order not found` (never 403). |
| `POST /orders/{id}/cancel` | owner or staff | Cancels only if still `placed` (single conditional UPDATE); otherwise 409 `Only placed orders can be cancelled`. |
| `POST /kitchen/cook` | staff | 202 `{"waiting": n}`; atomically moves all `placed` orders to `paying` and schedules background processing. |
| `GET /orders/{id}/events` | owner or staff | SSE stream of `StatusEvent` (`event: status`); emits each status change, ends at a final status or `events_max_seconds`. |
| `GET /reports/sales` | staff | `SalesReport`: order count, count by status (sorted keys), revenue from `delivered` orders only, best-selling dish name by delivered quantity (or `None`). |
| `GET /` and static files | public | Ready web page from `app/static`. |

## 7. Security Requirements

- Passwords stored only as Argon2 hashes (`$argon2...`).
- Login compares against a `DUMMY_HASH` when the username is unknown so
  unknown-user and wrong-password attempts take the same time.
- JWTs are HS256-signed with `secret_key`, contain `sub` (username) and `exp`.
- All token failures (missing, malformed, bad signature, expired, unknown user)
  return the same 401 response.
- `require_staff` returns 403 `Staff only` for customers.
- Other users' orders answer 404, never 403.
- The staff account is created at start-up from `STAFF_USERNAME` /
  `STAFF_PASSWORD` if it does not exist.
- `.env`, `db/`, `logs/`, `*.db` stay out of version control.

## 8. Order Lifecycle

`placed` → `paying` (claimed atomically) → `paid` → `cooking` (holds a stove)
→ `delivered` (with `delivery_minutes`). A customer may cancel only while
`placed` (`cancelled`). If payment fails after retries the order becomes
`failed` and only that order stops.

## 9. Kitchen & External Services

- **Weather** (`services.delivery_minutes`): one shared `httpx2.AsyncClient`
  as a lifespan dependency; asks Open-Meteo for current `rain` at the
  configured city; rain > 0 → 50 minutes, otherwise 30; any HTTP/parse error
  logs a warning and falls back to 30.
- **Payment** (`services.take_payment`): calls `payment_company.charge` inside
  `asyncio.timeout(payment_timeout)`, retried up to 3 times total via
  `@retry(times=3, on=PaymentFailed)`; `TimeoutError`/`ConnectionError` become
  `PaymentFailed`.
- **Kitchen** (`kitchen.process_order`, `process_all`, `routers.kitchen`):
  background task started by `POST /kitchen/cook`; delivery time computed once
  for all orders; an `asyncio.Semaphore(STOVES)` limits concurrent cooking to
  `stoves`; all orders run together in one `asyncio.TaskGroup`; a
  `PaymentFailed` is caught per order so it never cancels other orders.

## 10. Cross-cutting Behaviour

- HTTP middleware adds `X-Process-Time` (milliseconds) to every response and
  logs method, path, status and duration.
- One exception handler converts any `DhabaError` to
  `JSONResponse(status_code=exc.status_code, content={"detail": exc.message})`.
- Lifespan dependencies run `init_db` (create tables + seed menu) and
  `ensure_staff_account` once at start-up.
- Logging writes to console and `logs/dhaba.log`.

## 11. Acceptance Criteria

1. `uv run pytest` passes all 67 tests.
2. Each milestone's test file passes on its own milestone branch.
3. The web page at `/` works end-to-end: register → order → staff cooks →
   live status → delivered, plus sales report.
4. No secrets or database/log files are committed to git.
