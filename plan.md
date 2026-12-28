# Dhaba Express Online — Implementation Plan

## Goal

Complete all 7 milestones of the starter kit so that all 67 tests pass and the
ready web page works end-to-end, following the specification in `spec.md` and
the checklist in `tasks.md`.

## Branching Strategy

No GitHub CLI or remote is configured yet (user chose local branches; push
later). Branches are stacked so each milestone branch contains all earlier
milestones and passes both its own tests and all previous ones:

```
main (starter + docs)
└── milestone-1-setup
    └── milestone-2-schemas
        └── milestone-3-menu
            └── milestone-4-auth
                └── milestone-5-orders
                    └── milestone-6-kitchen
                        └── milestone-7-live  (fast-forwarded into main at the end)
```

Each branch gets one focused commit implementing its milestone. Tests of later
milestones are expected to fail on earlier branches.

## Implementation Order & Key Decisions

1. **Milestone 1 — Foundation**
   - `config.py`: typed `Settings` with `Field` constraints matching
     `.env.example`; `secret_key` and `staff_password` required.
   - `database.py`: seed the 8 dishes only when the `Dish` table is empty;
     `get_session` is a generator dependency (`with Session(engine)`).
   - `main.py`: timing middleware, single `DhabaError` handler, `/health`.
   - Test hook: test imports `dhaba_error_handler` by name from `app.main`.

2. **Milestone 2 — Schemas**
   - Pure Pydantic, no DB needed. Use `mode="before"` validators to strip/
     lower-case username and strip address before constraints run.
   - `OrderCreate.no_repeated_dishes` raises `ValueError` containing "only
     once". `OrderPublic.item_count` is a `@computed_field`.
   - All public schemas that read ORM rows use `ConfigDict(from_attributes=True)`.

3. **Milestone 3 — Menu**
   - `Annotated[MenuFilter, Query()]` with `extra="forbid"` gives 422 on
     unknown filters. Filters apply only on `available == True` dishes, ordered
     by name, case-insensitive search via `col(Dish.name).icontains()`.
   - Response type `list[DishPublic]` strips `available`.

4. **Milestone 4 — Auth**
   - Argon2 hashing via `pwdlib`; `authenticate` always runs one verify
     (against `DUMMY_HASH` for unknown users) to keep timing uniform.
   - JWT payload `{"sub": username, "exp": ...}`; one shared 401 exception in
     `get_current_user`. `require_staff` returns 403.
   - `ensure_staff_account` opens its own session after `init_db` and creates
     the staff user from settings if missing.

5. **Milestone 5 — Orders**
   - `get_owned_order` loads the order; `None` or foreign owner (non-staff) ->
     `OrderNotFound` (404).
   - `POST /orders` loads all dishes in one `IN` query, validates existence and
     availability, builds `OrderItem` rows with DB prices, computes `total`
     server-side (client-sent price/total ignored).
   - Cancel uses one conditional `UPDATE ... WHERE status = 'placed'` and checks
     `rowcount`; `0` -> `CannotCancel` (409).

6. **Milestone 6 — Kitchen**
   - `weather_client` is an async generator lifespan dependency; tests override
     it with a mock transport client.
   - `delivery_minutes` catches `httpx2.HTTPError | KeyError | TypeError |
     ValueError` and returns 30; rain > 0 -> 50.
   - `take_payment` wraps `payment_company.charge` in `asyncio.timeout` and
     converts timeout/connection errors to `PaymentFailed`; retried 3x total.
   - `process_order` catches `PaymentFailed` per order (so the TaskGroup is not
     cancelled); `process_all` computes delivery minutes once, creates a
     `Semaphore(stoves)`, and runs all orders in one `TaskGroup`.

7. **Milestone 7 — SSE & Reports**
   - `order_events` polls `current_status()` (fresh session each read), yields a
     `ServerSentEvent(data=event, event="status")` on change, ends on final
     status or after `events_max_seconds`.
   - Sales report: `Counter` over statuses, revenue only from `delivered`,
     best seller by delivered quantity; staff only.

## Verification

- After each milestone: `uv run pytest tests/test_N_*.py -x`.
- Final: `uv run pytest` (all 67) plus a manual smoke test with `TestClient`
  covering health, menu, register/login, order, cook, events and report.
- Local `.env` created from `.env.example` with a fresh random `SECRET_KEY`
  (never committed).

## Risks / Notes

- Argon2 hashing is intentionally slow; test runtime will be a few seconds.
- SSE endpoint must use fresh DB sessions while streaming to observe
  background status changes.
- `asyncio.timeout` (Python 3.12+) raises builtin `TimeoutError`.
- Tests monkeypatch `payment_company.charge` and `kitchen.cook_dish`, so code
  must call them through module attributes (not `from ... import charge`).
- GitHub push is deferred until a remote URL and credentials are available;
  exact commands will be provided at the end.
