# CLAUDE.md — Delivery & Logistics Platform (Libya)

> Auto-loaded by Claude Code. Process: `docs/WORKFLOW.md`. State and locked decisions: `docs/PROJECT_STATE.md`. Full narrative: `docs/SYSTEM_SPECIFICATION.md`.

---

## Project TL;DR

**What:** Hybrid logistics + marketplace platform for Libya. Laravel + PostgreSQL + PostGIS.

**Core flows:**
- **Standard delivery** — sender pays
- **P2P sale** — seller→buyer, cash-on-delivery, platform takes commission
- **Merchant delivery** — shop→customer, similar to P2P

**Stack:** PHP 8.4 · Laravel · PostgreSQL + PostGIS · Redis · Laravel Reverb · Spatie Permission · Spatie Media · Bavix Wallet · Sanctum

> **Runtime floor: PHP 8.4** (`composer.json` `"php": "^8.4"`). Locked Symfony 8 / collision 8.9 require ≥8.4; dev + CI run 8.4.

**Currency:** LYD only. `decimal(12, 2)`. **Market:** Libya — phone-first, Arabic-primary, cash-dominated.

---

## 🚨 Critical Rules (Non-Negotiable)

### Financial
1. **Never recalculate stored financials** — commission rates/amounts are snapshotted at order creation. Immutable.
2. **Never pay out money the platform doesn't have** — sellers withdraw only after driver settles cash AND 48h clearance passes.
3. **Never update balances without locks** — always `DB::transaction()` + `lockForUpdate()`. Race conditions = lost money.
4. **Never mix driver buckets** — `cash_to_deposit`, `earnings_balance`, `debt_balance` are separate with distinct lifecycles.
5. **Never store negative balances** — debt goes to `debt_balance` (positive number = amount owed), not a negative `earnings_balance`.
6. **Always log every balance change** — every mutation creates a row in `wallet_transactions` or `driver_account_transactions`.

### Orders & State
7. **Atomic status transitions only** — `UPDATE ... WHERE status = currentStatus`. Prevents two drivers claiming the same order.
8. **Always append to `order_status_logs`** — every status change is logged. Powers dispute resolution.
9. **Never mark delivered without code verification** — pickup + delivery codes are mandatory. Geofence is fallback only. **Exception (incident-response override):** the `codes.enforce_pickup` and `codes.enforce_delivery` `platform_settings` flags can be flipped to `false` to bypass the code requirement system-wide for the duration of an incident (SMS provider outage, encrypted-codes bug, etc.). Bypasses are fully audited via `picked_up_method = bypassed` / `delivered_method = bypassed` on the order row plus `order_status_logs.metadata`. Defaults ON; flipping requires admin DB/Tinker action (no UI in MVP).
10. **Drivers cannot self-cancel mid-trip** — must call support after `assigned`. No cancel button in app.

### Identity & Privacy
11. **Never expose internal `id` in URLs or API responses** — use `public_id` (ULID). Internal IDs leak business data.
12. **Never expose raw phone numbers** — mask in API responses (v2, but design for it now).
13. **No driver self-registration** — face-to-face office onboarding only.

### Geographic
14. **Always use PostGIS `geography` type** (not `geometry`) for spherical accuracy.
15. **Always use SRID 4326** (WGS84).
16. **Validate orders are within active service area** before creation.

### Code Quality
17. **No hardcoded rates/fees/timeouts** — everything lives in `platform_settings` table or config files.
18. **PHP 8.1+ enums for all fixed value sets** — never magic strings.
19. **DB transactions for all multi-step writes** that must succeed atomically.
20. **Never migrate to retroactively change financial data** — historical records are sacred.

---

## Code Style

### Type Safety
- `declare(strict_types=1);` on every PHP file
- Type-hint all parameters and return types (`void` included)
- Property type declarations on every class; `readonly` where immutable
- Constructor property promotion for DI
- `final` by default on classes; favor composition over inheritance

### Architecture
- **Controllers handle HTTP. Services handle logic.** Controller = validate (FormRequest) → call service → return Resource. Nothing else.
- Services get dependencies via constructor injection — no `app()`, `resolve()`, or facades inside services
- One service per concern: `OrderCreationService` ≠ `OrderAssignmentService` ≠ `OrderStatusService`
- No static methods except pure utilities and enum factories
- Value Objects for domain concepts with invariants → `app/ValueObjects/` (Money, Coordinates, OrderCode)

### Validation & I/O
- `FormRequest` per endpoint — never inline validation in controllers
- `JsonResource` for every API response — never return raw models. Expose `public_id` as `id`, hide internal `id`
- DTOs / readonly classes for service inputs with >2 args
- Authorization via Policies, not inline `$user->can(...)` in controllers

### Eloquent & Database
- Eager-load relationships — never iterate a collection accessing relations without `with()` / `load()`
- Query Scopes for reusable `where()` chains
- Modern `Attribute` accessor syntax (PHP 8.1+), not `getXxxAttribute`
- Casts for enums, dates, JSON, geometries, money — never parse manually
- Raw SQL allowed for PostGIS/complex aggregates, but always parameterized, wrapped in scopes
- `down()` must actually undo `up()` — reversible migrations only

### Naming
- PSR-12 + Laravel Pint (`vendor/bin/pint` before every commit)
- Methods are verbs: `assignDriver()`. Properties are nouns. Booleans read as questions: `isActive()`, `canAcceptOrders()`
- No abbreviations: `customer` not `cust`, `address` not `addr`

### Testing
- Pest framework: `it('...', fn () => ...)` style
- Services get unit tests. Controllers get feature tests via `actingAs()` + JSON assertions
- `RefreshDatabase` or `DatabaseTransactions` in all tests
- Test behavior, not trivial getters/setters
- **Test DB:** `phpunit.xml` defaults to `delivary_app_testing` (safe — tests never touch dev DB `delivary_app`; enforced by `tests/Feature/Smoke/TestEnvironmentTest`). **Per-worktree isolation:** export `DB_DATABASE` before running Pest (the `<env force="false">` default lets the OS var win), e.g. `DB_DATABASE=delivary_app_testing_claude vendor/bin/pest`; `createdb` that DB once. `.env.testing` does NOT work for the DB name (phpunit sets it before Laravel loads `.env.testing`).
- **End-to-end smoke scenarios** live in `tests/Feature/Smoke/` (Pest, source of truth, run in CI) and are also kept as `scripts/*-e2e.php` Tinker scripts for manual debugging against the dev DB.

### Anti-Patterns — Reject These
- ❌ Logic in controllers → move to service
- ❌ `Model::all()` in production → always paginate or scope
- ❌ Mass assignment without `$fillable` / `#[Fillable]`
- ❌ Magic strings → use enums
- ❌ Swallowing exceptions with `catch { return null; }` → at minimum log, ideally let propagate
- ❌ `optional($x)->y()` → use `$x?->y()` (PHP 8+)

---

## Key Conventions

### Public IDs
All user-facing tables use auto-increment internal `id` (for FK joins) + ULID `public_id` (for URLs/APIs).

```php
// Migration
$table->id();
$table->ulid('public_id')->unique();

// Model boot
static::creating(fn($m) => $m->public_id ??= (string) Str::ulid());

public function getRouteKeyName(): string { return 'public_id'; }

// Resource — always expose public_id as 'id', never expose $this->id
'id' => $this->public_id,
```

**Exception — reference/lookup tables:** `regions` and `service_areas` intentionally have **no** `public_id`. They are stable, non-sensitive geographic reference data (not user/business records), so exposing or accepting their numeric `id` is an accepted, deliberate exception to Critical Rule 11. Do not add `public_id` to these tables. (Established during the 2026-05-31 internal-id exposure remediation.)

### Money Fields
Always `decimal(12, 2)`. Use `bcmath` for calculations — never floats.

### PostGIS Columns
Always `geography` type, SRID 4326:
```php
DB::statement('ALTER TABLE orders ADD COLUMN pickup_location geography(POINT, 4326) NOT NULL');
DB::statement('CREATE INDEX orders_pickup_location_idx ON orders USING GIST (pickup_location)');
```

### DB Naming
| Element | Convention | Example |
|---|---|---|
| Tables | snake_case, plural | `driver_profiles` |
| Pivots | alphabetical singular | `driver_region` |
| Foreign keys | `{singular}_id` | `user_id` |
| Booleans | `is_*` / `has_*` | `is_active` |
| Timestamps | `*_at` | `delivered_at` |
| Money | `*_amount` or descriptive | `commission_amount` |
| Coordinates | `*_location` | `pickup_location` |

---

## File Structure

```
app/
├── Enums/               # All PHP enums
├── Http/
│   ├── Controllers/Api/{Admin,Auth,Driver,Me,Office,Order,Profile,Tracking}/
│   ├── Requests/        # FormRequests
│   └── Resources/       # JsonResources
├── Models/
├── Policies/
├── Services/{Auth,Driver,Merchant,Moderation,Order,Reporting,Settlement,Sms,Staff,User}/
├── Support/             # Generic helpers/traits
└── ValueObjects/        # Immutable value objects

database/
├── factories/
├── migrations/
└── seeders/
```

---

## Key Code Patterns

### Atomic Order Claim
```php
$claimed = Order::where('id', $order->id)
    ->where('status', OrderStatus::AwaitingDriver)
    ->update(['driver_id' => $driver->id, 'status' => OrderStatus::Assigned, 'assigned_at' => now()]);

// $claimed === 1 means success; 0 means another driver got it first
```

### Driver Bucket Update (always locked)
```php
DB::transaction(function () use ($account, $amount, $bucket, $reason, $order) {
    $account = DriverAccount::where('driver_id', $id)->lockForUpdate()->firstOrFail();
    $account->{$bucket} += $amount;
    $account->save();

    DriverAccountTransaction::create([
        'driver_id' => $account->driver_id,
        'bucket'    => $bucket,
        'amount'    => $amount, // positive = credit, negative = debit
        'reason'    => $reason,
        'balance_after' => $account->{$bucket},
    ]);
});
```

### Order Status Transition
```php
DB::transaction(function () use ($order, $newStatus, $actor) {
    if (!in_array($newStatus, $order->status->allowedTransitions())) {
        throw new InvalidOrderTransitionException();
    }
    $order->update(['status' => $newStatus, 'status_changed_at' => now()]);
    OrderStatusLog::create(['order_id' => $order->id, 'from_status' => $oldStatus, 'to_status' => $newStatus, 'actor_id' => $actor->id]);
    event(new OrderStatusChanged($order, $oldStatus, $newStatus));
});
```

### Enum (Template)
```php
enum OrderStatus: string
{
    case AwaitingDriver = 'awaiting_driver';
    case Assigned       = 'assigned';
    // ... 14 more cases

    public function isTerminal(): bool { ... }

    public function allowedTransitions(): array
    {
        return match($this) {
            self::AwaitingDriver => [self::Assigned, self::NoDriverAvailable, self::CancelledByUser],
            // ...
            default => [],
        };
    }
}
```

### PostGIS Nearby Query
```php
Driver::join('driver_profiles', ...)
    ->whereRaw('ST_DWithin(current_location, ST_MakePoint(?, ?)::geography, ?)', [$lng, $lat, $radius])
    ->orderByRaw('ST_Distance(current_location, ST_MakePoint(?, ?)::geography)', [$lng, $lat])
    ->limit(20)->get();
```

---

## Glossary

| Term | Meaning |
|---|---|
| `cash_to_deposit` | Driver bucket: cash from buyers, owed to platform |
| `earnings_balance` | Driver bucket: delivery fees owed by platform to driver |
| `debt_balance` | Driver bucket: money driver owes platform |
| Settlement | Driver hands cash to office, balances are reconciled |
| Snapshot | Rates stored on the order at creation — never recalculated |
| Atomic Claim | Race-safe order acceptance via conditional `UPDATE WHERE status = ?` |
| Public ID | ULID exposed in URLs/APIs — never expose internal auto-increment `id` |
| Type 1 Receiver | Registered app user |
| Type 2 Receiver | Guest — no account, gets SMS + web tracking link |
| Tracking Token | ULID in public URLs for guest tracking |
| Strike | Driver penalty (3 in 30 days → admin review) |

---

## Rejected Decisions (Do Not Propose These)

| Idea | Why Rejected |
|---|---|
| Single driver balance | 3 buckets have distinct lifecycles — one number loses that info |
| Runtime commission recalculation | Rate changes would alter historical order records |
| UUIDs for all PKs | Index fragmentation in PostgreSQL; use int PK + ULID public_id |
| Auto-increment IDs in URLs | Leaks order volume, enables enumeration attacks |
| Driver self-cancel mid-trip | Fraud vector; support must handle it |
| Skip `order_status_logs` | Disputes require audit trail — table is non-negotiable |
| Force receiver registration | Kills most delivery use cases; guest model is required |
| Floats for money | `0.1 + 0.2 ≠ 0.3` — use `decimal` + `bcmath` |
| Partial settlement records on disagreement | Half-committed financial state is confusing; no record = come back fresh |
| Bank transfers for payouts (MVP) | Cash-at-office only for MVP; wallet-ready architecture for v2 |

---

## Packages

| Package | Version | Used For |
|---|---|---|
| `spatie/laravel-permission` | latest | Roles & permissions |
| `spatie/laravel-medialibrary` | latest | File uploads |
| `bavix/laravel-wallet` | ^12.0 | **User wallets only** — not drivers |
| `laravel/sanctum` | latest | API auth |
| `laravel/reverb` | latest | WebSockets |
| `clickbar/laravel-magellan` | ^2.1 | PostGIS (chosen over mstaack for Laravel 13 compat) |

**Bavix** is for users only. Drivers use a custom 3-bucket `driver_accounts` implementation.

---

## Current state and locked decisions

Built and merged through Dashboard Operations UX Support (2026-07-19). **Next milestone: Zone Management** ([design](docs/superpowers/specs/2026-07-19-zone-management-design.md), approved). The admin dashboard is a separate repo, `../delivary-dashboard` (React).

**Before changing an area, read its section in [docs/PROJECT_STATE.md](docs/PROJECT_STATE.md).** It holds the locked decisions, the services that are sole writers of a table, the gotchas, next steps and open questions, milestone by milestone. For the exact routes run `php artisan route:list --path=api`; the endpoint tables there describe each milestone as it shipped.

---

## Agent Instructions

**When conflicting with a rule:** Refuse, cite the rule, suggest the correct alternative.

**On edge cases:** Apply closest rule conservatively → flag it → suggest updating this file.

**When adding code:** Ask "Are there existing patterns for [task]?" before writing new implementations.

**On schema changes:** Never retroactively alter financial data. Add new columns forward only.

Update this file only when a rule, convention or structure here changes. Milestone history goes in `docs/PROJECT_STATE.md`.
