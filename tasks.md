# Dhaba Express Online — Task Breakdown

Each task is a checklist item. Every milestone has its own git branch and must
pass its test file before moving on.

## Setup (main branch)
- [x] Initialize git repo and commit the starter kit
- [x] Create `spec.md`
- [x] Create `tasks.md` and `plan.md`
- [ ] Create local `.env` (gitignored) from `.env.example` with a generated `SECRET_KEY`

## Milestone 1 — Settings, database, start-up (`milestone-1-setup`)
Branch: `milestone-1-setup` from `main`
- [ ] `app/config.py`: add all settings fields with validation rules
- [ ] `app/database.py`: `init_db()` creates folder, tables and seeds `MENU`; `get_session()` yields a session
- [ ] `app/main.py`: `X-Process-Time` middleware + logging
- [ ] `app/main.py`: `dhaba_error_handler` for `DhabaError`
- [ ] `app/main.py`: `GET /health` -> `{"status": "ok", "app": app_name}`
- [ ] Run `uv run pytest tests/test_1_setup.py -x` (green)
- [ ] Commit

## Milestone 2 — Pydantic schemas (`milestone-2-schemas`)
Branch: `milestone-2-schemas` from `milestone-1-setup`
- [ ] `UserCreate` (cleaning validator), `UserPublic`, `Token`
- [ ] `DishPublic`, `MenuFilter` (extra forbid)
- [ ] `OrderItemIn`, `OrderCreate` (strip address, unique dish validator)
- [ ] `OrderItemPublic`, `OrderPublic` (computed `item_count`)
- [ ] `StatusEvent`, `CookStarted`, `SalesReport`
- [ ] Run `uv run pytest tests/test_2_schemas.py -x` (green)
- [ ] Commit

## Milestone 3 — Menu (`milestone-3-menu`)
Branch: `milestone-3-menu` from `milestone-2-schemas`
- [ ] `GET /menu` with `MenuFilter` query model and dynamic `.where()` filters
- [ ] `GET /menu/{dish_id}` with `Path(ge=1)` and 404 for missing/unavailable
- [ ] Run `uv run pytest tests/test_3_menu.py -x` (green)
- [ ] Commit

## Milestone 4 — Accounts & login (`milestone-4-auth`)
Branch: `milestone-4-auth` from `milestone-3-menu`
- [ ] `security.py`: `hash_password`, `verify_password`, `authenticate` (DUMMY_HASH)
- [ ] `security.py`: `create_access_token`, `get_current_user`, `require_staff`
- [ ] `security.py`: `ensure_staff_account` lifespan dependency
- [ ] `routers/auth.py`: `POST /auth/register`, `POST /auth/token`, `GET /auth/me`
- [ ] Run `uv run pytest tests/test_4_auth.py -x` (green)
- [ ] Commit

## Milestone 5 — Orders (`milestone-5-orders`)
Branch: `milestone-5-orders` from `milestone-4-auth`
- [ ] `get_owned_order` dependency (404 for strangers, staff may see all)
- [ ] `POST /orders` (DB prices, one dish query, BadOrder rules, totals)
- [ ] `GET /orders` (own orders, newest first, status/limit/offset)
- [ ] `GET /orders/{order_id}`
- [ ] `POST /orders/{order_id}/cancel` (conditional UPDATE, 409)
- [ ] Run `uv run pytest tests/test_5_orders.py -x` (green)
- [ ] Commit

## Milestone 6 — Payment, weather, kitchen (`milestone-6-kitchen`)
Branch: `milestone-6-kitchen` from `milestone-5-orders`
- [ ] `services.py`: `weather_client` lifespan dependency
- [ ] `services.py`: `delivery_minutes` (rain -> 50 else 30, fallback 30)
- [ ] `services.py`: `take_payment` with timeout + `@retry(times=3, on=PaymentFailed)`
- [ ] `kitchen.py`: `process_order` (catch PaymentFailed, paid, semaphore stove, delivered)
- [ ] `kitchen.py`: `process_all` (delivery minutes once, Semaphore(stoves), TaskGroup)
- [ ] `routers/kitchen.py`: `POST /kitchen/cook` (staff, 202, background task)
- [ ] Run `uv run pytest tests/test_6_kitchen.py -x` (green)
- [ ] Commit

## Milestone 7 — Live status & reports (`milestone-7-live`)
Branch: `milestone-7-live` from `milestone-6-kitchen`
- [ ] `routers/orders.py`: `GET /orders/{order_id}/events` SSE stream
- [ ] `routers/reports.py`: `GET /reports/sales`
- [ ] Run `uv run pytest tests/test_7_live.py -x` (green)
- [ ] Commit

## Final verification
- [ ] Run full suite `uv run pytest` -> all 67 pass
- [ ] Smoke-test the app (`uv run fastapi dev` / TestClient) and endpoints
- [ ] Merge `milestone-7-live` into `main` (fast-forward)
- [ ] Confirm `.env`, `db/`, `logs/` are untracked
- [ ] Show push/branch instructions for GitHub
