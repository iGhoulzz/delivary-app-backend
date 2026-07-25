# Zone Management Slice 0 — Boundary-Point Fix Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace `ST_Contains` with `ST_Covers` at all five geo-resolution sites so a point lying exactly on a zone boundary resolves instead of falling through, add deterministic tie-breaking, fix `ReturnOfficeResolver`'s missing active-status filters, and provide an approval-gated corrective backfill for historical pickup snapshots.

**Architecture:** Five independent call sites each get `ST_Covers` plus, where a single row is selected, an `ORDER BY ST_Contains(...) DESC, id ASC` tie-break so an interior match always beats a shared-edge match and ties resolve by lowest id. `ReturnOfficeResolver` additionally gains the `regions.is_active` / `service_areas.is_active` filters it never had, and learns to prefer the order's snapshotted `pickup_office_id`. The corrective backfill ships as an artisan command, **not** a migration, so it cannot run unattended on deploy.

**Tech Stack:** Laravel 13.7, PostgreSQL + PostGIS, Pest (`uses(RefreshDatabase::class)`), Magellan geometry types.

---

## Why this slice must land before zone authoring

The §17.19 backfill used `ST_Contains`, so boundary-point pickups were left NULL. Once boundaries become editable, present geometry no longer reflects order-time geometry and that correction becomes **permanently unrecoverable**. This is a now-or-never window.

## Deviation from the spec, flagged for review

The design doc (§6) describes the corrective backfill as "an explicit, reviewed migration". This plan ships it as an **artisan command** instead. A migration runs automatically on `php artisan migrate` during deploy, which directly contradicts the locked requirement for a reviewed preflight report **and** explicit approval first. A command is the only vehicle that actually enforces that gate. Task 7 reflects this — raise it in review if you disagree.

**There is no production environment yet.** Wherever this plan says the backfill needs review and approval, the target is any **persistent database** — a shared dev, staging, or demo instance whose order history someone relies on. On a freshly migrated database the backfill is a **no-op**, and that is the expected result. The gate is retained because it costs nothing now and this command becomes irreversible the moment real order history exists.

## Verified facts this plan depends on

Confirmed empirically against the exact `TestWorld` polygon (ring lng 13.10–13.30, lat 32.80–32.95):

| Point | `ST_Contains` | `ST_Covers` |
|---|---|---|
| Edge `(13.20, 32.80)` | **false** | **true** |
| Corner `(13.10, 32.80)` | **false** | **true** |
| Interior `(13.20, 32.87)` | true | true |

- There is **no** `Region`/`ServiceArea`/`OfficeLocation` factory. Tests build zones through `Tests\Support\TestWorld::create()` (`tests/Support/TestWorld.php`), which returns `['region', 'office', 'pickup', 'dropoff']` and seeds roles + platform settings.
- Tests are Pest: `uses(RefreshDatabase::class);` then `it('...', function (): void { ... });`.
- `ReturnOfficeResolver::resolveForPickup()` has exactly **one** caller: `app/Services/Order/FailedDeliveryService.php:336`, which already holds `$order`.

## File Structure

| File | Responsibility | Change |
|---|---|---|
| `app/Services/Order/PricingService.php` | Region resolution for pricing | `ST_Covers` + tie-break (Task 1) |
| `app/Services/Driver/PresenceService.php` | Go-online service-area gate | `ST_Covers` (Task 2) |
| `app/Models/Region.php` | `scopeContaining` | `ST_Covers` (Task 3) |
| `app/Models/ServiceArea.php` | `scopeContaining` | `ST_Covers` (Task 3) |
| `app/Services/Order/ReturnOfficeResolver.php` | Return-office routing | active filters + `ST_Covers` + tie-break (Task 4), snapshot preference (Task 5) |
| `app/Services/Order/FailedDeliveryService.php` | Sole caller | signature update (Task 5) |
| `app/Console/Commands/ZonePreflightCommand.php` | **New** — read-only report | Task 6 |
| `app/Console/Commands/BackfillPickupSnapshotsCommand.php` | **New** — gated backfill | Task 7 |

---

### Task 1: Boundary-point pickups must price

**Files:**
- Modify: `app/Services/Order/PricingService.php:110-137`
- Test: `tests/Feature/Order/BoundaryPointResolutionTest.php` (create)

- [ ] **Step 1: Write the failing test**

Create `tests/Feature/Order/BoundaryPointResolutionTest.php`:

```php
<?php

declare(strict_types=1);

use App\Services\Order\PricingService;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\Support\TestWorld;

uses(RefreshDatabase::class);

it('prices a pickup lying exactly on the region boundary', function (): void {
    TestWorld::create();

    // (13.20, 32.80) sits exactly on the south edge of the TestWorld ring.
    // ST_Contains returns false here; ST_Covers returns true.
    $service = app(PricingService::class);
    $region = (new ReflectionClass($service))->getMethod('resolveRegion');
    $region->setAccessible(true);

    $resolved = $region->invoke($service, 13.20, 32.80);

    expect($resolved->name)->toBe('Test Region');
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php vendor/bin/pest tests/Feature/Order/BoundaryPointResolutionTest.php`
Expected: FAIL — `OrderDomainException` with `pickup_out_of_service_area`, because `ST_Contains` excludes the edge.

- [ ] **Step 3: Replace the query**

In `app/Services/Order/PricingService.php`, replace the `DB::selectOne(...)` call inside `resolveRegion()` with:

```php
        $row = DB::selectOne(
            'SELECT regions.id, regions.name, regions.office_id, regions.base_fee::text AS base_fee
               FROM regions
               JOIN service_areas ON service_areas.id = regions.service_area_id
              WHERE regions.is_active = true
                AND service_areas.is_active = true
                AND ST_Covers(regions.boundary::geometry, ST_SetSRID(ST_MakePoint(?, ?), 4326)::geometry)
              ORDER BY ST_Contains(regions.boundary::geometry, ST_SetSRID(ST_MakePoint(?, ?), 4326)::geometry) DESC,
                       regions.id ASC
              LIMIT 1',
            [$lng, $lat, $lng, $lat]
        );
```

`ST_Covers` admits boundary points. The `ORDER BY` puts an interior match ahead of a shared-edge match (booleans sort false-before-true, so `DESC` puts true first), then breaks remaining ties on lowest id so the result is stable rather than arbitrary.

- [ ] **Step 4: Run test to verify it passes**

Run: `php vendor/bin/pest tests/Feature/Order/BoundaryPointResolutionTest.php`
Expected: PASS

- [ ] **Step 5: Add the tie-break test**

Append to the same file:

```php
/** An active region spanning a lat band across TestWorld's full lng extent. */
function bandRegion(int $serviceAreaId, string $name, float $latSouth, float $latNorth): Region
{
    $ring = LineString::make([
        Point::makeGeodetic($latSouth, 13.10),
        Point::makeGeodetic($latSouth, 13.30),
        Point::makeGeodetic($latNorth, 13.30),
        Point::makeGeodetic($latNorth, 13.10),
        Point::makeGeodetic($latSouth, 13.10),
    ], 4326);

    return Region::create([
        'service_area_id' => $serviceAreaId,
        'name' => $name,
        'boundary' => Polygon::make([$ring], 4326),
        'is_active' => true,
        'base_fee' => '20.00',
    ]);
}

function resolveAt(float $lng, float $lat): object
{
    $service = app(PricingService::class);
    $method = (new ReflectionClass($service))->getMethod('resolveRegion');
    $method->setAccessible(true);

    return $method->invoke($service, $lng, $lat);
}

it('prefers an interior match over a shared-edge match', function (): void {
    $world = TestWorld::create();

    // TestWorld's region spans lat 32.80–32.95, so (13.20, 32.80) is on its SOUTH EDGE.
    // This band spans 32.75–32.85, so the SAME point is strictly INTERIOR to it. The band
    // is created second and therefore has the HIGHER id — so if the ST_Contains DESC term
    // were dropped, the lowest-id tie-break alone would wrongly return TestWorld's region.
    // That is what makes this test discriminating rather than incidental.
    $overlapping = bandRegion($world['region']->service_area_id, 'Overlapping Band', 32.75, 32.85);
    expect($overlapping->id)->toBeGreaterThan($world['region']->id);

    expect(resolveAt(13.20, 32.80)->id)->toBe($overlapping->id);
});

it('breaks a pure shared-edge tie by lowest id', function (): void {
    $world = TestWorld::create();

    // This band's NORTH edge is exactly TestWorld's SOUTH edge, so (13.20, 32.80) lies on
    // BOTH boundaries and is interior to neither. With no interior match to prefer, the
    // ST_Contains term ties and the lowest id must win deterministically.
    $south = bandRegion($world['region']->service_area_id, 'South Band', 32.70, 32.80);
    expect($south->id)->toBeGreaterThan($world['region']->id);

    expect(resolveAt(13.20, 32.80)->id)->toBe($world['region']->id);
});
```

Add the imports these helpers need at the top of the file:

```php
use App\Models\Region;
use Clickbar\Magellan\Data\Geometries\LineString;
use Clickbar\Magellan\Data\Geometries\Point;
use Clickbar\Magellan\Data\Geometries\Polygon;
```

- [ ] **Step 6: Run both tests**

Run: `php vendor/bin/pest tests/Feature/Order/BoundaryPointResolutionTest.php`
Expected: PASS (2 tests)

- [ ] **Step 7: Run the full suite to check nothing regressed**

Run: `php vendor/bin/pest`
Expected: all green. Pricing now accepts a strictly larger set of points, so no existing assertion should break; if one does, it was asserting the bug.

- [ ] **Step 8: Commit**

```bash
git add app/Services/Order/PricingService.php tests/Feature/Order/BoundaryPointResolutionTest.php
git commit -m "fix(pricing): resolve regions with ST_Covers and deterministic ordering"
```

---

### Task 2: Boundary-point drivers must be able to go online

**Files:**
- Modify: `app/Services/Driver/PresenceService.php:203-216`
- Test: `tests/Feature/Driver/BoundaryPointPresenceTest.php` (create)

- [ ] **Step 1: Write the failing test**

Create `tests/Feature/Driver/BoundaryPointPresenceTest.php`:

```php
<?php

declare(strict_types=1);

use App\Services\Driver\PresenceService;
use Clickbar\Magellan\Data\Geometries\Point;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\Support\TestWorld;

uses(RefreshDatabase::class);

it('treats a point on the service-area boundary as inside', function (): void {
    TestWorld::create();

    $service = app(PresenceService::class);
    $method = (new ReflectionClass($service))->getMethod('pointInsideActiveServiceArea');
    $method->setAccessible(true);

    expect($method->invoke($service, Point::makeGeodetic(32.80, 13.20)))->toBeTrue();
});

it('still rejects a point outside every active service area', function (): void {
    TestWorld::create();

    $service = app(PresenceService::class);
    $method = (new ReflectionClass($service))->getMethod('pointInsideActiveServiceArea');
    $method->setAccessible(true);

    expect($method->invoke($service, Point::makeGeodetic(30.00, 10.00)))->toBeFalse();
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php vendor/bin/pest tests/Feature/Driver/BoundaryPointPresenceTest.php`
Expected: first test FAILS (returns false), second PASSES.

- [ ] **Step 3: Replace the predicate**

In `app/Services/Driver/PresenceService.php`, change the SQL inside `pointInsideActiveServiceArea()` from `ST_Contains` to `ST_Covers`:

```php
        $row = DB::selectOne(
            'SELECT EXISTS (
                SELECT 1
                  FROM service_areas
                 WHERE is_active = true
                   AND ST_Covers(boundary::geometry, ST_SetSRID(ST_MakePoint(?, ?), 4326)::geometry)
            ) AS inside',
            [$point->getLongitude(), $point->getLatitude()],
        );
```

No ordering is needed — this is a boolean `EXISTS`, so overlap cannot change the answer.

- [ ] **Step 4: Run test to verify it passes**

Run: `php vendor/bin/pest tests/Feature/Driver/BoundaryPointPresenceTest.php`
Expected: PASS (2 tests)

- [ ] **Step 5: Commit**

```bash
git add app/Services/Driver/PresenceService.php tests/Feature/Driver/BoundaryPointPresenceTest.php
git commit -m "fix(presence): admit boundary points to the go-online gate"
```

---

### Task 3: Model scopes must match boundary points

**Files:**
- Modify: `app/Models/Region.php:68-75`
- Modify: `app/Models/ServiceArea.php:43-50`
- Test: `tests/Unit/Models/ContainingScopeTest.php` (create)

- [ ] **Step 1: Write the failing test**

Create `tests/Unit/Models/ContainingScopeTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\Region;
use App\Models\ServiceArea;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\Support\TestWorld;

uses(RefreshDatabase::class);

it('matches a region whose boundary passes through the point', function (): void {
    TestWorld::create();

    expect(Region::query()->containing(32.80, 13.20)->count())->toBe(1);
});

it('matches a service area whose boundary passes through the point', function (): void {
    TestWorld::create();

    expect(ServiceArea::query()->containing(32.80, 13.20)->count())->toBe(1);
});
```

Note the scope signature is `containing(float $latitude, float $longitude)` — **latitude first**, unlike the services which take `(lng, lat)`.

- [ ] **Step 2: Run test to verify it fails**

Run: `php vendor/bin/pest tests/Unit/Models/ContainingScopeTest.php`
Expected: both FAIL with `0` instead of `1`.

- [ ] **Step 3: Update both scopes**

In `app/Models/Region.php`, replace the body of `scopeContaining`:

```php
    public function scopeContaining(Builder $query, float $latitude, float $longitude): Builder
    {
        return $query->whereRaw(
            'ST_Covers(boundary::geometry, ST_SetSRID(ST_MakePoint(?, ?), 4326))',
            [$longitude, $latitude]
        );
    }
```

Apply the identical change in `app/Models/ServiceArea.php`. Also update both docblocks from "contains the given lat/lng point" to "covers the given lat/lng point (boundary inclusive)".

- [ ] **Step 4: Run test to verify it passes**

Run: `php vendor/bin/pest tests/Unit/Models/ContainingScopeTest.php`
Expected: PASS (2 tests)

- [ ] **Step 5: Commit**

```bash
git add app/Models/Region.php app/Models/ServiceArea.php tests/Unit/Models/ContainingScopeTest.php
git commit -m "fix(models): make containing scopes boundary-inclusive"
```

---

### Task 4: Return routing must respect active status

**This task fixes a live bug beyond the boundary issue.** `ReturnOfficeResolver` filters only `o.is_active` — never `r.is_active` or `service_areas.is_active` — so a **deactivated region still routes returns** today.

**Files:**
- Modify: `app/Services/Order/ReturnOfficeResolver.php:20-33`
- Test: `tests/Feature/Order/ReturnOfficeResolutionTest.php` (create)

- [ ] **Step 1: Write the failing test**

Create `tests/Feature/Order/ReturnOfficeResolutionTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\OfficeLocation;
use App\Services\Order\ReturnOfficeResolver;
use Clickbar\Magellan\Data\Geometries\Point;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\Support\TestWorld;

uses(RefreshDatabase::class);

/**
 * TestWorld places its office ON the pickup point, so the nearest-office fallback would
 * return that very same office — masking any region-filter bug. Move the region's office
 * FAR away and put a separate active office AT the pickup, so the two code paths give
 * different answers: region routing → far office, fallback → near office.
 */
function splitOffices(array $world): array
{
    $world['office']->forceFill([
        'location' => Point::makeGeodetic(31.00, 12.00),
    ])->save();

    $near = OfficeLocation::create([
        'name' => 'Nearby Fallback Office',
        'address' => 'Beside the pickup',
        'location' => Point::makeGeodetic(32.8872, 13.1913),
        'is_active' => true,
    ]);

    return ['far' => $world['office']->fresh(), 'near' => $near];
}

it('routes through the region office while the region is active', function (): void {
    $world = TestWorld::create();
    $o = splitOffices($world);

    $office = app(ReturnOfficeResolver::class)
        ->resolveForPickup(Point::makeGeodetic(32.8872, 13.1913));

    // Region routing beats proximity — proves the region path ran, not the fallback.
    expect($office->id)->toBe($o['far']->id);
});

it('does not route returns through a deactivated region', function (): void {
    $world = TestWorld::create();
    $o = splitOffices($world);

    $world['region']->forceFill(['is_active' => false])->save();

    $office = app(ReturnOfficeResolver::class)
        ->resolveForPickup(Point::makeGeodetic(32.8872, 13.1913));

    expect($office->id)->toBe($o['near']->id);
});

it('does not route returns through a deactivated service area', function (): void {
    $world = TestWorld::create();
    $o = splitOffices($world);

    ServiceArea::query()
        ->whereKey($world['region']->service_area_id)
        ->update(['is_active' => false]);

    $office = app(ReturnOfficeResolver::class)
        ->resolveForPickup(Point::makeGeodetic(32.8872, 13.1913));

    expect($office->id)->toBe($o['near']->id);
});

it('routes a boundary-point pickup through its region office', function (): void {
    $world = TestWorld::create();
    $o = splitOffices($world);

    // On the region's south edge — ST_Contains misses this, ST_Covers does not.
    $office = app(ReturnOfficeResolver::class)
        ->resolveForPickup(Point::makeGeodetic(32.80, 13.20));

    expect($office->id)->toBe($o['far']->id);
});

it('ignores a soft-deleted office when routing', function (): void {
    $world = TestWorld::create();
    $o = splitOffices($world);

    // Soft-delete the region's office. The raw SQL must skip it rather than select its id
    // and hand it to findOrFail(), which applies the SoftDeletes scope and would throw.
    $o['far']->delete();

    $office = app(ReturnOfficeResolver::class)
        ->resolveForPickup(Point::makeGeodetic(32.8872, 13.1913));

    expect($office->id)->toBe($o['near']->id);
});
```

Add to the imports at the top of the file:

```php
use App\Models\ServiceArea;
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php vendor/bin/pest tests/Feature/Order/ReturnOfficeResolutionTest.php`
Expected: BOTH fail. The first returns the deactivated region's office (the bug). The second falls through to the nearest office because `ST_Contains` misses the edge.

- [ ] **Step 3: Rewrite the region query**

In `app/Services/Order/ReturnOfficeResolver.php`, replace the first `DB::selectOne(...)`:

```php
        $regionRow = DB::selectOne(
            'SELECT r.office_id
               FROM regions r
               JOIN service_areas sa ON sa.id = r.service_area_id
               JOIN office_locations o ON o.id = r.office_id
              WHERE r.office_id IS NOT NULL
                AND r.is_active = true
                AND sa.is_active = true
                AND o.is_active = true
                AND o.deleted_at IS NULL
                AND ST_Covers(r.boundary::geometry, ST_SetSRID(ST_MakePoint(?, ?), 4326)::geometry)
              ORDER BY ST_Contains(r.boundary::geometry, ST_SetSRID(ST_MakePoint(?, ?), 4326)::geometry) DESC,
                       r.id ASC
              LIMIT 1',
            [$longitude, $latitude, $longitude, $latitude],
        );
```

- [ ] **Step 4: Run test to verify it passes**

Run: `php vendor/bin/pest tests/Feature/Order/ReturnOfficeResolutionTest.php`
Expected: PASS (2 tests)

- [ ] **Step 5: Commit**

```bash
git add app/Services/Order/ReturnOfficeResolver.php tests/Feature/Order/ReturnOfficeResolutionTest.php
git commit -m "fix(returns): filter inactive regions and cover boundary points"
```

---

### Task 5: Prefer the snapshotted pickup office

Return routing should prefer the office the order was **attributed** to, while that office is still active, before re-deriving from present geometry. Keep the two concepts distinct: `pickup_office_id` is an immutable financial-attribution snapshot; routing merely uses it as a preference and must never be treated as authoritative for finance.

**Files:**
- Modify: `app/Services/Order/ReturnOfficeResolver.php`
- Modify: `app/Services/Order/FailedDeliveryService.php:336`
- Test: `tests/Feature/Order/ReturnOfficeResolutionTest.php` (append)

- [ ] **Step 1: Write the failing test**

Append to `tests/Feature/Order/ReturnOfficeResolutionTest.php`:

```php
it('prefers the snapshotted pickup office while it is still active', function (): void {
    $world = TestWorld::create();

    $snapshot = OfficeLocation::create([
        'name' => 'Snapshot Office',
        'address' => 'Snapshot address',
        'location' => Point::makeGeodetic(32.8900, 13.1900),
        'is_active' => true,
    ]);

    $office = app(ReturnOfficeResolver::class)->resolveForPickup(
        Point::makeGeodetic(32.8872, 13.1913),
        $snapshot->id,
    );

    expect($office->id)->toBe($snapshot->id);
});

it('falls back to geometry when the snapshotted office is inactive', function (): void {
    $world = TestWorld::create();

    $snapshot = OfficeLocation::create([
        'name' => 'Snapshot Office',
        'address' => 'Snapshot address',
        'location' => Point::makeGeodetic(32.8900, 13.1900),
        'is_active' => false,
    ]);

    $office = app(ReturnOfficeResolver::class)->resolveForPickup(
        Point::makeGeodetic(32.8872, 13.1913),
        $snapshot->id,
    );

    expect($office->id)->toBe($world['office']->id);
});
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php vendor/bin/pest tests/Feature/Order/ReturnOfficeResolutionTest.php`
Expected: FAIL — `resolveForPickup()` takes one argument.

- [ ] **Step 3: Add the preferred-office parameter**

In `app/Services/Order/ReturnOfficeResolver.php`, replace the whole method. This is the complete
post-Task-4, post-Task-5 body — do not reconstruct it from the earlier task:

```php
    public function resolveForPickup(Point $pickup, ?int $preferredOfficeId = null): OfficeLocation
    {
        $longitude = $pickup->getLongitude();
        $latitude = $pickup->getLatitude();

        // The order's snapshotted pickup office wins while it remains active. This is a
        // ROUTING preference only — pickup_office_id stays the immutable finance snapshot
        // and is never re-derived from routing.
        if ($preferredOfficeId !== null) {
            $preferred = OfficeLocation::query()
                ->where('id', $preferredOfficeId)
                ->where('is_active', true)
                ->first();

            if ($preferred !== null) {
                return $preferred;
            }
        }

        $regionRow = DB::selectOne(
            'SELECT r.office_id
               FROM regions r
               JOIN service_areas sa ON sa.id = r.service_area_id
               JOIN office_locations o ON o.id = r.office_id
              WHERE r.office_id IS NOT NULL
                AND r.is_active = true
                AND sa.is_active = true
                AND o.is_active = true
                AND o.deleted_at IS NULL
                AND ST_Covers(r.boundary::geometry, ST_SetSRID(ST_MakePoint(?, ?), 4326)::geometry)
              ORDER BY ST_Contains(r.boundary::geometry, ST_SetSRID(ST_MakePoint(?, ?), 4326)::geometry) DESC,
                       r.id ASC
              LIMIT 1',
            [$longitude, $latitude, $longitude, $latitude],
        );

        if ($regionRow !== null) {
            return OfficeLocation::query()->findOrFail((int) $regionRow->office_id);
        }

        $nearestRow = DB::selectOne(
            'SELECT id
               FROM office_locations
              WHERE is_active = true
                AND deleted_at IS NULL
                AND location IS NOT NULL
              ORDER BY ST_Distance(location, ST_SetSRID(ST_MakePoint(?, ?), 4326)::geography) ASC
              LIMIT 1',
            [$longitude, $latitude],
        );

        if ($nearestRow !== null) {
            return OfficeLocation::query()->findOrFail((int) $nearestRow->id);
        }

        throw new OrderDomainException(
            OrderErrorCode::NoReturnOfficeAvailable,
            trans('order_messages.no_return_office_available'),
        );
    }
```

- [ ] **Step 4: Update the sole caller**

In `app/Services/Order/FailedDeliveryService.php:336`, change:

```php
            $office = $this->officeResolver->resolveForPickup(
                $order->pickup_location,
                $order->pickup_office_id,
            );
```

- [ ] **Step 5: Prove the caller actually passes it**

The new parameter is **optional**, so every test in Task 5 Step 1 would still pass if
`FailedDeliveryService` forgot to supply it. Only a workflow-level test catches that.

Append to `tests/Feature/Smoke/OrdersReturnFlowTest.php` (which already provides the
`$this->createOrder` / `$this->orderToPostPickup` / `$this->driver` / `$this->admin` fixtures):

```php
it('returns to the snapshotted pickup office, not the current region office', function (): void {
    $order = ($this->orderToPostPickup)('+218910000399', 'receiver');

    // A distinct active office that is NOT the region's office.
    $snapshot = \App\Models\OfficeLocation::create([
        'name' => 'Snapshot Attribution Office',
        'address' => 'Snapshot address',
        'location' => \Clickbar\Magellan\Data\Geometries\Point::makeGeodetic(32.8900, 13.1900),
        'is_active' => true,
    ]);
    DB::table('orders')->where('id', $order->id)->update(['pickup_office_id' => $snapshot->id]);

    $failed = app(FailedDeliveryService::class)
        ->markDeliveryFailedByDriver($this->driver, $order->refresh(), ReturnReason::AddressInvalid);

    expect($failed->return_office_id)->toBe($snapshot->id);
});

it('falls back to region routing when the snapshotted office is inactive', function (): void {
    $order = ($this->orderToPostPickup)('+218910000398', 'receiver');

    $snapshot = \App\Models\OfficeLocation::create([
        'name' => 'Retired Attribution Office',
        'address' => 'Retired address',
        'location' => \Clickbar\Magellan\Data\Geometries\Point::makeGeodetic(32.8900, 13.1900),
        'is_active' => false,
    ]);
    DB::table('orders')->where('id', $order->id)->update(['pickup_office_id' => $snapshot->id]);

    $failed = app(FailedDeliveryService::class)
        ->markDeliveryFailedByDriver($this->driver, $order->refresh(), ReturnReason::AddressInvalid);

    expect($failed->return_office_id)->not->toBe($snapshot->id);
});
```

- [ ] **Step 6: Run test to verify it passes**

Run: `php vendor/bin/pest tests/Feature/Order/ReturnOfficeResolutionTest.php tests/Feature/Smoke/OrdersReturnFlowTest.php`
Expected: PASS. If the workflow test fails while the resolver tests pass, Step 4's caller
change was not applied — that is exactly the gap this step exists to catch.

- [ ] **Step 7: Run the full suite**

Run: `php vendor/bin/pest`
Expected: all green **except** possibly `Tests\Feature\Admin\Users\UserDirectoryTest`, which is
a known pre-existing flake (random faker names colliding with a `?search=` term) tracked
separately. It is unrelated to this slice — do not "fix" it here.

- [ ] **Step 8: Commit**

```bash
git add app/Services/Order/ReturnOfficeResolver.php app/Services/Order/FailedDeliveryService.php tests/Feature/Order/ReturnOfficeResolutionTest.php tests/Feature/Smoke/OrdersReturnFlowTest.php
git commit -m "feat(returns): prefer the snapshotted pickup office when still active"
```

---

### Task 6: Read-only preflight report

One command reporting **both** what the corrective backfill would change **and** every zone invariant Slice 1A will enforce. Running it against the persistent target database is the gate for Task 7 and for Slice 1A's strict migration.

It must cover **all** of 1A's invariants, not a convenient subset — a preflight that reports "clean" while 1A's migration then fails is worse than no preflight. The checks below are: region overlap, region-outside-parent, active region with no office, active region under an inactive service area, active region pointing at an inactive/deleted office, and offices whose `service_area_id` cannot be deterministically derived.

**Files:**
- Create: `app/Console/Commands/ZonePreflightCommand.php`
- Test: `tests/Feature/Console/ZonePreflightCommandTest.php` (create)

- [ ] **Step 1: Write the failing test**

Create `tests/Feature/Console/ZonePreflightCommandTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\Region;
use Clickbar\Magellan\Data\Geometries\LineString;
use Clickbar\Magellan\Data\Geometries\Point;
use Clickbar\Magellan\Data\Geometries\Polygon;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\Support\TestWorld;

uses(RefreshDatabase::class);

it('reports a clean world with no violations', function (): void {
    TestWorld::create();

    $this->artisan('zones:preflight')
        ->expectsOutputToContain('overlapping active region pairs: 0')
        ->expectsOutputToContain('active regions outside their service area: 0')
        ->assertExitCode(0);
});

it('reports an overlapping active region pair', function (): void {
    $world = TestWorld::create();

    // Duplicate the same boundary in a second active region → total containment.
    $ring = LineString::make([
        Point::makeGeodetic(32.80, 13.10),
        Point::makeGeodetic(32.80, 13.30),
        Point::makeGeodetic(32.95, 13.30),
        Point::makeGeodetic(32.95, 13.10),
        Point::makeGeodetic(32.80, 13.10),
    ], 4326);

    Region::create([
        'service_area_id' => $world['region']->service_area_id,
        'name' => 'Overlapping Region',
        'boundary' => Polygon::make([$ring], 4326),
        'is_active' => true,
        'base_fee' => '15.00',
    ]);

    $this->artisan('zones:preflight')
        ->expectsOutputToContain('overlapping active region pairs: 1')
        ->assertExitCode(1);
});

it('reports an active region under an inactive service area', function (): void {
    $world = TestWorld::create();

    ServiceArea::query()
        ->whereKey($world['region']->service_area_id)
        ->update(['is_active' => false]);

    $this->artisan('zones:preflight')
        ->expectsOutputToContain('active regions under an INACTIVE service area: 1')
        ->assertExitCode(1);
});

it('reports an active region pointing at a deactivated office', function (): void {
    $world = TestWorld::create();

    $world['office']->forceFill(['is_active' => false])->save();

    $this->artisan('zones:preflight')
        ->expectsOutputToContain('active regions referencing an inactive/deleted office: 1')
        ->assertExitCode(1);
});

it('reports an office whose service area cannot be derived', function (): void {
    TestWorld::create();

    // No region_id and no region references it → Slice 1A's backfill cannot resolve it.
    OfficeLocation::create([
        'name' => 'Orphan Office',
        'address' => 'Nowhere',
        'location' => Point::makeGeodetic(32.8872, 13.1913),
        'is_active' => true,
    ]);

    $this->artisan('zones:preflight')
        ->expectsOutputToContain('offices with no derivable service area (blocks Slice 1A): 1')
        ->assertExitCode(1);
});
```

Add to the imports at the top of the file:

```php
use App\Models\OfficeLocation;
use App\Models\ServiceArea;
```

- [ ] **Step 2: Run test to verify it fails**

Run: `php vendor/bin/pest tests/Feature/Console/ZonePreflightCommandTest.php`
Expected: FAIL — command `zones:preflight` does not exist.

- [ ] **Step 3: Write the command**

Create `app/Console/Commands/ZonePreflightCommand.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\DB;

/**
 * Read-only. Reports (a) what the corrective pickup-snapshot backfill would change and
 * (b) the zone invariants Slice 1A will enforce. Exit code 1 when any violation exists,
 * so CI or a deploy gate can block on it. Writes nothing.
 */
final class ZonePreflightCommand extends Command
{
    protected $signature = 'zones:preflight';

    protected $description = 'Report zone-invariant violations and pending pickup-snapshot corrections (read-only)';

    public function handle(): int
    {
        $violations = 0;

        $this->info('== zone invariants ==');

        $overlaps = DB::select(
            "SELECT a.id ida, a.name na, b.id idb, b.name nb
               FROM regions a
               JOIN regions b ON a.id < b.id
              WHERE a.is_active AND b.is_active
                AND a.boundary && b.boundary
                AND ST_Relate(a.boundary::geometry, b.boundary::geometry, 'T********')"
        );
        $this->line('overlapping active region pairs: '.count($overlaps));
        foreach ($overlaps as $row) {
            $this->warn("  - {$row->ida} '{$row->na}' <-> {$row->idb} '{$row->nb}'");
        }
        $violations += count($overlaps);

        $outside = DB::select(
            'SELECT r.id, r.name
               FROM regions r
               JOIN service_areas s ON s.id = r.service_area_id
              WHERE r.is_active
                AND NOT ST_CoveredBy(r.boundary::geometry, s.boundary::geometry)'
        );
        $this->line('active regions outside their service area: '.count($outside));
        foreach ($outside as $row) {
            $this->warn("  - region {$row->id} '{$row->name}'");
        }
        $violations += count($outside);

        $noOffice = DB::select('SELECT id, name FROM regions WHERE is_active AND office_id IS NULL');
        $this->line('active regions with no office: '.count($noOffice));
        foreach ($noOffice as $row) {
            $this->warn("  - region {$row->id} '{$row->name}'");
        }
        $violations += count($noOffice);

        $inactiveParent = DB::select(
            'SELECT r.id, r.name, s.name sa
               FROM regions r
               JOIN service_areas s ON s.id = r.service_area_id
              WHERE r.is_active AND NOT s.is_active'
        );
        $this->line('active regions under an INACTIVE service area: '.count($inactiveParent));
        foreach ($inactiveParent as $row) {
            $this->warn("  - region {$row->id} '{$row->name}' under '{$row->sa}'");
        }
        $violations += count($inactiveParent);

        $inactiveOffice = DB::select(
            'SELECT r.id, r.name, o.name office
               FROM regions r
               JOIN office_locations o ON o.id = r.office_id
              WHERE r.is_active
                AND (NOT o.is_active OR o.deleted_at IS NOT NULL)'
        );
        $this->line('active regions referencing an inactive/deleted office: '.count($inactiveOffice));
        foreach ($inactiveOffice as $row) {
            $this->warn("  - region {$row->id} '{$row->name}' -> office '{$row->office}'");
        }
        $violations += count($inactiveOffice);

        // Slice 1A makes office_locations.service_area_id required. Backfill derives it from
        // region_id first, else from the regions referencing the office — but only when those
        // all agree on ONE service area. Anything else must be mapped by hand before 1A.
        $unresolved = DB::select(
            'SELECT o.id, o.name, o.is_active, count(DISTINCT r.service_area_id) n
               FROM office_locations o
               LEFT JOIN regions r ON r.office_id = o.id
              WHERE o.region_id IS NULL
                AND o.deleted_at IS NULL
              GROUP BY o.id, o.name, o.is_active
             HAVING count(DISTINCT r.service_area_id) <> 1'
        );
        $this->line('offices with no derivable service area (blocks Slice 1A): '.count($unresolved));
        foreach ($unresolved as $row) {
            $this->warn("  - office {$row->id} '{$row->name}' active=".($row->is_active ? 'y' : 'n')." distinct_service_areas={$row->n}");
        }
        $violations += count($unresolved);

        $this->newLine();
        $this->info('== pending pickup-snapshot corrections ==');

        $resolvable = DB::selectOne(
            "SELECT count(*) c
               FROM orders o
              WHERE o.pickup_region_id IS NULL
                AND o.pickup_office_id IS NULL
                AND o.pickup_location IS NOT NULL
                AND EXISTS (
                    SELECT 1 FROM regions r
                     JOIN service_areas sa ON sa.id = r.service_area_id
                    WHERE r.is_active AND sa.is_active
                      AND ST_Covers(r.boundary::geometry, o.pickup_location::geometry)
                )"
        )->c;

        $stillNull = DB::selectOne('SELECT count(*) c FROM orders WHERE pickup_region_id IS NULL')->c;

        $this->line("orders with NULL pickup_region_id: {$stillNull}");
        $this->line("  ...of which ST_Covers would now resolve: {$resolvable}");
        $this->line('These shift historical finance attribution from unassigned to a real office.');
        $this->line('Run `php artisan zones:backfill-pickup-snapshots --confirm` only after review.');

        $this->newLine();
        $this->info($violations === 0 ? 'No invariant violations.' : "TOTAL VIOLATIONS: {$violations}");

        return $violations === 0 ? self::SUCCESS : self::FAILURE;
    }
}
```

- [ ] **Step 4: Run test to verify it passes**

Run: `php vendor/bin/pest tests/Feature/Console/ZonePreflightCommandTest.php`
Expected: PASS (2 tests)

- [ ] **Step 5: Commit**

```bash
git add app/Console/Commands/ZonePreflightCommand.php tests/Feature/Console/ZonePreflightCommandTest.php
git commit -m "feat(zones): add read-only preflight report command"
```

---

### Task 7: Approval-gated corrective backfill

**Files:**
- Create: `app/Console/Commands/BackfillPickupSnapshotsCommand.php`
- Test: `tests/Feature/Console/BackfillPickupSnapshotsCommandTest.php` (create)

- [ ] **Step 1: Write the failing test**

Create `tests/Feature/Console/BackfillPickupSnapshotsCommandTest.php`:

```php
<?php

declare(strict_types=1);

use App\Models\Order;
use Clickbar\Magellan\Data\Geometries\Point;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\DB;
use Tests\Support\TestWorld;

uses(RefreshDatabase::class);

/**
 * An order whose pickup sits exactly on the region edge with NULL snapshots — precisely
 * what the §17.19 ST_Contains backfill left behind. `orders` has 21 NOT NULL columns
 * (including the sender_user_id FK), so build it with the factory rather than a raw
 * insert; the factory does not populate pickup_region_id/pickup_office_id, so they stay
 * NULL, which is exactly the state under test.
 */
function boundaryOrder(): Order
{
    return Order::factory()->create([
        'pickup_location' => Point::makeGeodetic(32.80, 13.20),
    ]);
}

it('refuses to write without --confirm', function (): void {
    TestWorld::create();
    $order = boundaryOrder();
    expect($order->pickup_region_id)->toBeNull();

    $this->artisan('zones:backfill-pickup-snapshots')
        ->expectsOutputToContain('DRY RUN')
        ->assertExitCode(0);

    expect(DB::table('orders')->where('id', $order->id)->value('pickup_region_id'))->toBeNull();
});

it('backfills boundary-point orders when confirmed', function (): void {
    $world = TestWorld::create();
    $order = boundaryOrder();

    $this->artisan('zones:backfill-pickup-snapshots --confirm')
        ->assertExitCode(0);

    $row = DB::table('orders')->where('id', $order->id)->first();
    expect($row->pickup_region_id)->toBe($world['region']->id)
        ->and($row->pickup_office_id)->toBe($world['office']->id);
});

it('leaves orders outside every active region untouched', function (): void {
    TestWorld::create();
    $far = Order::factory()->create([
        'pickup_location' => Point::makeGeodetic(30.00, 10.00),
    ]);

    $this->artisan('zones:backfill-pickup-snapshots --confirm')->assertExitCode(0);

    expect(DB::table('orders')->where('id', $far->id)->value('pickup_region_id'))->toBeNull();
});

it('never overwrites a surviving office snapshot on a partially populated order', function (): void {
    $world = TestWorld::create();

    // regions.office_id and orders.pickup_office_id are independent nullOnDelete FKs, so a
    // deleted region leaves the region snapshot NULL while the office snapshot survives.
    // That office is preserved finance attribution — the backfill must leave it alone.
    $preserved = OfficeLocation::create([
        'name' => 'Preserved Attribution Office',
        'address' => 'Historic',
        'location' => Point::makeGeodetic(32.8900, 13.1900),
        'is_active' => true,
    ]);

    $order = Order::factory()->create([
        'pickup_location' => Point::makeGeodetic(32.80, 13.20), // (lat, lng) — on the south edge
    ]);
    DB::table('orders')->where('id', $order->id)->update([
        'pickup_region_id' => null,
        'pickup_office_id' => $preserved->id,
    ]);

    $this->artisan('zones:backfill-pickup-snapshots --confirm')
        ->expectsOutputToContain('partially populated')
        ->assertExitCode(0);

    $row = DB::table('orders')->where('id', $order->id)->first();
    expect($row->pickup_office_id)->toBe($preserved->id)
        ->and($row->pickup_region_id)->toBeNull();
});
```

> **Careful with argument order:** `Point::makeGeodetic()` takes **(lat, lng)**, so the
> boundary point is `Point::makeGeodetic(32.80, 13.20)`. The raw SQL in this plan uses
> `ST_MakePoint(lng, lat)` — the opposite order. Getting these backwards silently produces a
> point in the wrong hemisphere and a confusingly passing/failing test.

- [ ] **Step 2: Run test to verify it fails**

Run: `php vendor/bin/pest tests/Feature/Console/BackfillPickupSnapshotsCommandTest.php`
Expected: FAIL — command does not exist.

- [ ] **Step 3: Write the command**

Create `app/Console/Commands/BackfillPickupSnapshotsCommand.php`:

```php
<?php

declare(strict_types=1);

namespace App\Console\Commands;

use Illuminate\Console\Command;
use Illuminate\Support\Facades\DB;

/**
 * Corrects pickup snapshots the §17.19 ST_Contains backfill left NULL because the pickup
 * lay exactly on a region boundary.
 *
 * Deliberately a COMMAND, not a migration: it shifts historical finance attribution from
 * "unassigned" to real offices, so it must never run unattended on deploy. Requires an
 * explicit --confirm after `zones:preflight` has been reviewed.
 *
 * MUST run before zone boundaries become editable — afterwards present geometry no longer
 * reflects order-time geometry and the correction is unrecoverable.
 */
final class BackfillPickupSnapshotsCommand extends Command
{
    protected $signature = 'zones:backfill-pickup-snapshots {--confirm : Actually write. Without it, dry run.}';

    protected $description = 'Backfill NULL pickup_region_id/pickup_office_id using ST_Covers (approval-gated)';

    public function handle(): int
    {
        $before = DB::selectOne('SELECT count(*) c FROM orders WHERE pickup_region_id IS NULL')->c;

        $candidates = DB::selectOne(
            "SELECT count(*) c
               FROM orders o
              WHERE o.pickup_region_id IS NULL
                AND o.pickup_office_id IS NULL
                AND o.pickup_location IS NOT NULL
                AND EXISTS (
                    SELECT 1 FROM regions r
                     JOIN service_areas sa ON sa.id = r.service_area_id
                    WHERE r.is_active AND sa.is_active
                      AND ST_Covers(r.boundary::geometry, o.pickup_location::geometry)
                )"
        )->c;

        // An order can hold a NULL region but a SURVIVING office: regions.office_id and
        // orders.pickup_office_id are separate nullOnDelete FKs, so deleting a region nulls
        // the region snapshot while leaving the office snapshot intact. That office is
        // preserved finance attribution and must never be overwritten — report and skip.
        $partial = DB::select(
            'SELECT id, public_id, pickup_office_id
               FROM orders
              WHERE pickup_region_id IS NULL
                AND pickup_office_id IS NOT NULL'
        );

        $this->info("orders with NULL pickup_region_id (before): {$before}");
        $this->info("resolvable via ST_Covers (both snapshots null): {$candidates}");
        $this->line('partially populated (region null, office SET) — SKIPPED: '.count($partial));
        foreach ($partial as $row) {
            $this->warn("  - order {$row->public_id} retains pickup_office_id={$row->pickup_office_id}");
        }

        if (! $this->option('confirm')) {
            $this->warn('DRY RUN — nothing written. Re-run with --confirm once zones:preflight is reviewed.');

            return self::SUCCESS;
        }

        $updated = DB::update(
            "UPDATE orders o
                SET pickup_region_id = sub.region_id,
                    pickup_office_id = sub.office_id
               FROM (
                    SELECT DISTINCT ON (o2.id)
                           o2.id AS order_id, r.id AS region_id, r.office_id AS office_id
                      FROM orders o2
                      JOIN regions r ON r.is_active
                      JOIN service_areas sa ON sa.id = r.service_area_id AND sa.is_active
                     WHERE o2.pickup_region_id IS NULL
                       AND o2.pickup_office_id IS NULL
                       AND o2.pickup_location IS NOT NULL
                       AND ST_Covers(r.boundary::geometry, o2.pickup_location::geometry)
                     ORDER BY o2.id,
                              ST_Contains(r.boundary::geometry, o2.pickup_location::geometry) DESC,
                              r.id ASC
               ) sub
              WHERE o.id = sub.order_id"
        );

        $after = DB::selectOne('SELECT count(*) c FROM orders WHERE pickup_region_id IS NULL')->c;

        $this->info("rows updated: {$updated}");
        $this->info("orders with NULL pickup_region_id (after): {$after}");

        return self::SUCCESS;
    }
}
```

`DISTINCT ON` with the same `ST_Contains DESC, id ASC` ordering as Task 1 keeps the backfill's region choice **identical** to what `PricingService` would now resolve, so history and live pricing cannot disagree.

- [ ] **Step 4: Run test to verify it passes**

Run: `php vendor/bin/pest tests/Feature/Console/BackfillPickupSnapshotsCommandTest.php`
Expected: PASS (2 tests)

- [ ] **Step 5: Run the full suite + linter**

Run: `php vendor/bin/pint && php vendor/bin/pest`
Expected: all green.

- [ ] **Step 6: Commit**

```bash
git add app/Console/Commands/BackfillPickupSnapshotsCommand.php tests/Feature/Console/BackfillPickupSnapshotsCommandTest.php
git commit -m "feat(zones): add approval-gated pickup-snapshot backfill command"
```

---

### Task 8: Documentation

**Files:**
- Modify: `docs/SYSTEM_SPECIFICATION.md` (append §17.21)
- Modify: `docs/CLAUDE.md` (Current Project State)

- [ ] **Step 1: Append the spec section**

Add `### 17.21 Zone Management Slice 0 — boundary-point fix (2026-07-25) ✅` documenting: all five `ST_Contains` → `ST_Covers` sites; the `ST_Contains DESC, id ASC` tie-break and why (interior beats shared edge, then stable id); the `ReturnOfficeResolver` active-status bug that let deactivated regions route returns; the snapshot-preference rule **and** the finance/routing separation; and that the backfill is a gated command, not a migration.

- [ ] **Step 2: Update CLAUDE.md**

Set Current Project State to: Zone Management Slice 0 complete, Slice 1A next.

- [ ] **Step 3: Commit**

```bash
git add docs/SYSTEM_SPECIFICATION.md docs/CLAUDE.md
git commit -m "docs: record Zone Management Slice 0"
```

---

## Deployment runbook

Run against the **persistent target database** — any shared dev, staging, or demo instance whose
order history someone relies on. There is no production environment yet, so on a freshly migrated
database steps 3–5 are expected to be a **no-op**; that is a pass, not a problem.

1. Merge Slice 0.
2. Run `php artisan zones:preflight`. Review both sections.
3. Run `php artisan zones:backfill-pickup-snapshots` (dry run) and confirm the counts match the preflight.
4. Get explicit sign-off on the finance-attribution shift **if the dry run reports a non-zero count**.
5. Run `php artisan zones:backfill-pickup-snapshots --confirm`.
6. Re-run `zones:preflight`; the pending-corrections count should be 0.
7. Only then begin Slice 1A.

Any invariant violations reported in step 2 must be resolved — fix the **seeders** and the affected
rows — **before** Slice 1A's strict migration, per the locked decision. The local dev database is
already known to carry one: two active regions in total containment (see the spec's preflight notes).

Any orders listed as **partially populated** (region null, office set) are preserved finance
attribution. The backfill deliberately skips them; resolving them is a separate, manual decision
and must not be folded into this command.

## Out of scope

Zone authoring (Slice 1A/1B); the editor (Slice 2); `resolveRegion`'s lack of service-area scoping when regions overlap — Slice 1A's non-overlap invariant removes the ambiguity at its source; the unimplemented §7.3 same-region driver matching.
