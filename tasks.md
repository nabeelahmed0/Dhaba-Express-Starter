# Dhaba Express Online — Task Breakdown

Each task is a checklist item. Every milestone has its own git branch and must
pass its test file before moving on.

## Setup (main branch)
- [x] Initialize git repo and commit the starter kit
- [x] Create `spec.md`
- [x] Create `tasks.md` and `plan.md`
- [x] Create local `.env` (gitignored) from `.env.example` with a generated `SECRET_KEY`

## Milestone 1 — Settings, database, start-up (`milestone-1-setup`)
Branch: `milestone-1-setup` from `main`
- [x] `app/config.py`: add all settings fields with validation rules
- [x] `app/database.py`: `init_db()` creates folder, tables and seeds `MENU`; `get_session()` yields a session
- [x] `app/main.py`: `X-Process-Time` middleware + logging
- [x] `app/main.py`: `dhaba_error_handler` for `DhabaError`
- [x] `app/main.py`: `GET /health` -> `{"status": "ok", "app": app_name}`
- [x] Run `uv run pytest tests/test_1_setup.py -x` (green)
- [x] Commit

## Milestone 2 — Pydantic schemas (`milestone-2-schemas`)
Branch: `milestone-2-schemas` from `milestone-1-setup`
- [x] `UserCreate` (cleaning validator), `UserPublic`, `Token`
- [x] `DishPublic`, `MenuFilter` (extra forbid)
- [x] `OrderItemIn`, `OrderCreate` (strip address, unique dish validator)
- [x] `OrderItemPublic`, `OrderPublic` (computed `item_count`)
- [x] `StatusEvent`, `CookStarted`, `SalesReport`
- [x] Run `uv run pytest tests/test_2_schemas.py -x` (green)
- [x] Commit

## Milestone 3 — Menu (`milestone-3-menu`)
Branch: `milestone-3-menu` from `milestone-2-schemas`
- [x] `GET /menu` with `MenuFilter` query model and dynamic `.where()` filters
- [x] `GET /menu/{dish_id}` with `Path(ge=1)` and 404 for missing/unavailable
- [x] Run `uv run pytest tests/test_3_menu.py -x` (green)
- [x] Commit

## Milestone 4 — Accounts & login (`milestone-4-auth`)
Branch: `milestone-4-auth` from `milestone-3-menu`
- [x] `security.py`: `hash_password`, `verify_password`, `authenticate` (DUMMY_HASH)
- [x] `security.py`: `create_access_token`, `get_current_user`, `require_staff`
- [x] `security.py`: `ensure_staff_account` lifespan dependency
- [x] `routers/auth.py`: `POST /auth/register`, `POST /auth/token`, `GET /auth/me`
- [x] Run `uv run pytest tests/test_4_auth.py -x` (green)
- [x] Commit

## Milestone 5 — Orders (`milestone-5-orders`)
Branch: `milestone-5-orders` from `milestone-4-auth`
- [x] `get_owned_order` dependency (404 for strangers, staff may see all)
- [x] `POST /orders` (DB prices, one dish query, BadOrder rules, totals)
- [x] `GET /orders` (own orders, newest first, status/limit/offset)
- [x] `GET /orders/{order_id}`
- [x] `POST /orders/{order_id}/cancel` (conditional UPDATE, 409)
- [x] Run `uv run pytest tests/test_5_orders.py -x` (green)
- [x] Commit

## Milestone 6 — Payment, weather, kitchen (`milestone-6-kitchen`)
Branch: `milestone-6-kitchen` from `milestone-5-orders`
- [x] `services.py`: `weather_client` lifespan dependency
- [x] `services.py`: `delivery_minutes` (rain -> 50 else 30, fallback 30)
- [x] `services.py`: `take_payment` with timeout + `@retry(times=3, on=PaymentFailed)`
- [x] `kitchen.py`: `process_order` (catch PaymentFailed, paid, semaphore stove, delivered)
- [x] `kitchen.py`: `process_all` (delivery minutes once, Semaphore(stoves), TaskGroup)
- [x] `routers/kitchen.py`: `POST /kitchen/cook` (staff, 202, background task)
- [x] Run `uv run pytest tests/test_6_kitchen.py -x` (green)
- [x] Commit

## Milestone 7 — Live status & reports (`milestone-7-live`)
Branch: `milestone-7-live` from `milestone-6-kitchen`
- [x] `routers/orders.py`: `GET /orders/{order_id}/events` SSE stream
- [x] `routers/reports.py`: `GET /reports/sales`
- [x] Run `uv run pytest tests/test_7_live.py -x` (green)
- [x] Commit

## Final verification
- [x] Run full suite `uv run pytest` -> all 67 pass
- [x] Smoke-test the app (`uv run fastapi dev` / TestClient) and endpoints
- [x] Merge `milestone-7-live` into `main` (fast-forward)
- [x] Confirm `.env`, `db/`, `logs/` are untracked
- [x] Show push/branch instructions for GitHub
