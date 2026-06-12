# Schema Design Decisions — Boundless Supply

This document explains every point where the specification required interpretation
or where a design choice was made between equally valid approaches.

---

## 1. AlertOriginAudit — Separate Restricted Table

**Decision:** `Alert.originated_by_business_id` is moved out of the `alerts` table
and stored in a separate `alert_origin_audits` table.

**Rationale:** The spec noted this possibility and it is the right call. Keeping
the field on `alerts` creates a class of query bugs where a developer accidentally
selects `*` and leaks the originating business. Isolating it to its own table
means Row-Level Security (RLS) can restrict SELECT access to `platform_admin` role
only — access control enforced at the database layer, not just convention.

**Required migration steps:**
```sql
ALTER TABLE alert_origin_audits ENABLE ROW LEVEL SECURITY;
CREATE POLICY admin_only ON alert_origin_audits
  USING (current_setting('app.role', true) = 'platform_admin');
```

---

## 2. geo_coordinates — PostGIS Unsupported Type

**Decision:** `Business.geo_coordinates` is stored as `geometry(Point,4326)` using
the PostGIS extension, declared as `Unsupported(...)` in the Prisma schema.

**Rationale:** The spec explicitly said "point/geometry — lat/lng." PostGIS is the
industry-standard approach for this in PostgreSQL and enables spatial queries
(e.g., distance-based alert routing). The `Unsupported` declaration means Prisma
Client does not generate typed accessors for this field; all reads/writes go
through `$queryRaw`.

**Alternative if PostGIS is unavailable:** Store as two separate Decimal columns
`geo_lat DECIMAL(10,7)` and `geo_lng DECIMAL(10,7)`. Proximity queries then use
the Haversine formula in application code or a raw SQL expression.

**Required migration prerequisite:**
```sql
CREATE EXTENSION IF NOT EXISTS postgis;
```

---

## 3. Business.subscription_tier Denormalization

**Decision:** `subscription_tier` and `subscription_status` are kept as direct
fields on `Business` even though `Subscription` holds the canonical history.

**Rationale:** Tier-gating happens on nearly every platform action (project
creation, alert delivery, cohort matching). A join to `Subscription` on every
such check would degrade performance substantially. The `Business` fields hold
live state; `Subscription` holds history. On every tier change, both must be
updated transactionally.

---

## 4. Project.cohort_id Denormalization

**Decision:** `Project` has both a `cohort_id` FK (direct denormalized reference)
and a `CohortMembership` junction record.

**Rationale:** `CohortMembership` is the authoritative junction and holds the
`quantity_contribution`. `Project.cohort_id` is a convenience denormalization that
allows fast single-table lookups like "find all projects in cohort X" without a
join. Both must be kept in sync at the application layer whenever a project joins
or leaves a cohort.

---

## 5. ON DELETE Behavior Choices

| Relationship | Behavior | Reason |
|---|---|---|
| `OrderLineItem` → `Order` | CASCADE | Line items are meaningless without their parent order. |
| `RFQSupplierTarget` → `RFQ` | CASCADE | Targets don't have independent existence. |
| `AlertDelivery` → `Alert` | CASCADE | Delivery records belong to the alert lifecycle. |
| `AlertEngagementSummary` → `Alert` | CASCADE | Aggregate counts are moot without the alert. |
| `AlertOriginAudit` → `Alert` | CASCADE | Audit record is tied to the alert. |
| `VolumePriceTier` → `SupplierProductListing` | CASCADE | Price tiers have no meaning without their listing. |
| `CohortMembership` → `Cohort` | CASCADE | Membership records belong to the cohort. |
| `AgentActionLog` → `Project/Cohort/RFQ` | SET NULL | Audit logs survive entity deletion. The log is the record of what happened, not a dependent child. |
| All other business-critical FKs | RESTRICT | Prevents accidental cascading deletion of transactional data. |

---

## 6. Free-Tier Project Limit (Max 3 Active)

**Decision:** Enforced at the application layer, not the database.

**Rationale:** The constraint "a business on Free tier may not have more than 3
active projects simultaneously" is a row-count aggregate check across the `projects`
table. Standard `CHECK` constraints cannot reference other rows in the same table
in PostgreSQL. Enforcement options:

- **Application layer** (chosen): Before `INSERT`, count active projects for the
  business and reject if count ≥ 3 and `subscription_tier = 0`.
- **PostgreSQL trigger**: A `BEFORE INSERT` trigger on `projects` that performs the
  count check. More reliable but harder to test and maintain.

The schema comment on `Project` documents this enforcement requirement clearly.

---

## 7. CohortMembership Active-Project Uniqueness

**Decision:** The partial uniqueness constraint ("a project can belong to only one
active cohort") is enforced via a PostgreSQL partial index, not a standard UNIQUE
constraint.

**Rationale:** Standard `@@unique([project_id])` would prevent a project from
ever joining a second cohort after the first one closes, which is wrong. A partial
unique index scoped to non-closed cohorts is the correct tool.

**Required migration SQL:**
```sql
CREATE UNIQUE INDEX cohort_membership_active_project_unique
  ON cohort_memberships (project_id)
  WHERE cohort_id IN (
    SELECT id FROM cohorts WHERE status != 'closed'
  );
```

---

## 8. VolumePriceTier Non-Overlapping Constraint

**Decision:** Enforced at the application layer.

**Rationale:** Ensuring tiers are non-overlapping and collectively exhaustive
(starting from `min_quantity = 1` with the top tier having `max_quantity = NULL`)
requires comparing multiple rows for the same `supplier_product_listing_id`. This
cannot be expressed as a column-level `CHECK` constraint. Application code must
validate tier ranges on every insert/update.

---

## 9. Alert.is_anonymous CHECK Constraint

**Decision:** `is_anonymous` defaults to `true` in the Prisma schema AND a DB-level
`CHECK` constraint is added in the migration to make it immutable.

**Required migration SQL:**
```sql
ALTER TABLE alerts
  ADD CONSTRAINT alerts_is_anonymous_must_be_true
  CHECK (is_anonymous = TRUE);
```

This makes it structurally impossible to create a non-anonymous alert, preventing
any future code path from accidentally leaking sender identity.

---

## 10. Order Table Name Mapping

**Decision:** The `Order` model maps to the `orders` table via `@@map("orders")`.

**Rationale:** `ORDER` is a reserved keyword in SQL. While PostgreSQL handles
quoted identifiers, mapping to `orders` avoids escaping requirements in raw SQL
queries and is the conventional plural table-naming pattern.

---

## 11. Subscription History vs. Live State

**Decision:** `Business` holds denormalized `subscription_tier` and
`subscription_status` for fast live lookups. `Subscription` is an append-only
history table — on upgrade/downgrade, insert a new record rather than mutating
the existing one.

**Invariant:** Only one `Subscription` record per business should have
`status = 'active'` at any given time. Enforce at application layer when
processing Stripe webhook events.

---

## 12. price_data JSON Structure on Alert

**Decision:** `price_data` is stored as `Json` (untyped in the schema).

**Rationale:** Alert price data varies by alert type. A `deal_found` alert may
include `{"price": 0.38, "unit": "lb", "savings_pct": 22}` while a `co_buy_request`
may include `{"target_price": 4.50, "min_participants": 5}`. Defining a rigid
typed column would require either multiple nullable columns or a union type, both
worse than JSON for this use case.

**Required application-layer validation:** Each `alert_type` must have a documented
JSON schema and the API must validate `price_data` against it before inserting.

---

## 13. PostGIS Extension and Prisma Limitations

Prisma's `Unsupported()` type means:
- The field is excluded from auto-generated TypeScript types.
- All reads/writes for `geo_coordinates` must use `prisma.$queryRaw` or
  `prisma.$executeRaw`.
- `prisma db push` will preserve the column but Prisma Client won't touch it.

Example write:
```typescript
await prisma.$executeRaw`
  UPDATE businesses
  SET geo_coordinates = ST_SetSRID(ST_MakePoint(${lng}, ${lat}), 4326)
  WHERE id = ${id}::uuid
`;
```

Example proximity query for alert routing:
```typescript
const nearby = await prisma.$queryRaw`
  SELECT id FROM businesses
  WHERE ST_DWithin(
    geo_coordinates,
    ST_SetSRID(ST_MakePoint(${lng}, ${lat}), 4326)::geography,
    ${radiusMeters}
  )
  AND is_active = TRUE
`;
```
