# Pulse — Physical PostgreSQL Data Model

- **Status:** Approved implementation design baseline
- **Version:** 1.0
- **Date:** 2026-10-30
- **Authority:** Implements the approved baseline and ADR-0006/0009. This is a design specification, not executable migration code.

## 1. Database conventions

- PostgreSQL is the system of record.
- Use UUID primary keys for application entities.
- Store instants as `timestamptz` in UTC.
- Store reporting buckets as UTC `date` values.
- Use foreign keys and unique constraints for invariants that can be enforced in the database.
- Use migrations; never rely on Hibernate schema auto-update in deployed environments.
- Use parameterised queries and tenant-scoped repository methods.
- Do not use a client-provided workspace ID as proof of access.

## 2. Tables

### accounts
- `id uuid primary key`
- `email_normalised varchar(320) not null unique`
- `password_hash text not null`
- `status varchar(24) not null` — PENDING_VERIFICATION, ACTIVE, SUSPENDED, CLOSED
- `email_verified_at timestamptz null`
- `created_at timestamptz not null`
- `updated_at timestamptz not null`

Normalise email consistently in the application and enforce uniqueness on the normalised value. Never store plaintext passwords.

### workspaces
- `id uuid primary key`
- `name varchar(120) not null`
- `reporting_timezone varchar(64) not null default 'UTC'`
- `created_at timestamptz not null`
- `updated_at timestamptz not null`

The MVP creates one personal workspace per registering account. Reporting timezone is fixed to UTC in the first release; the column allows a future approved timezone feature but must not imply it is currently user-configurable.

### workspace_memberships
- `workspace_id uuid not null references workspaces(id)`
- `account_id uuid not null references accounts(id)`
- `role varchar(16) not null` — OWNER or MEMBER
- `created_at timestamptz not null`
- Primary key: (`workspace_id`, `account_id`)

Create a partial unique index to prevent more than one OWNER membership per workspace. The application must ensure every active workspace has an owner; this cross-row invariant also needs transactional service logic. MVP creates only the owner membership. Invitations and member management are deferred.

### sites
- `id uuid primary key`
- `workspace_id uuid not null references workspaces(id)`
- `public_site_id varchar(80) not null unique`
- `display_name varchar(120) not null`
- `canonical_origin varchar(255) not null`
- `status varchar(20) not null` — ACTIVE, DISABLED, DELETED
- `created_at timestamptz not null`
- `updated_at timestamptz not null`
- `deleted_at timestamptz null`

Index (`workspace_id`, `status`). The public site ID must be generated with a cryptographically secure random source. It is public and must not grant dashboard access.

### site_allowed_origins
- `site_id uuid not null references sites(id)`
- `origin varchar(255) not null`
- `created_at timestamptz not null`
- Primary key: (`site_id`, `origin`)

Store normalised origins only: scheme, host, and effective port; no path, query, or fragment. The canonical origin is included by default. Origin checks reduce casual misuse but are not authentication.

### raw_events
- `site_id uuid not null references sites(id)`
- `event_id uuid not null`
- `schema_version smallint not null`
- `event_type varchar(32) not null` — MVP allows only PAGE_VIEW
- `occurred_at timestamptz not null`
- `received_at timestamptz not null`
- `visitor_id uuid not null`
- `page_path varchar(1024) not null`
- `referrer_origin varchar(255) null`
- `device_category varchar(32) not null`
- `browser_category varchar(32) not null`
- Primary key: (`site_id`, `event_id`)

Indexes:
- (`site_id`, `occurred_at`)
- (`received_at`) for retention cleanup

Raw events are retained for 30 days. The unique key is scoped by site. Do not persist raw IP addresses, raw user-agent strings, URL query strings, or URL fragments. The worker must insert the raw event and update aggregates in one transaction.

### daily_site_metrics
- `site_id uuid not null references sites(id)`
- `bucket_date date not null`
- `page_views bigint not null default 0`
- `updated_at timestamptz not null`
- Primary key: (`site_id`, `bucket_date`)

### daily_page_metrics
- `site_id uuid not null references sites(id)`
- `bucket_date date not null`
- `page_path varchar(1024) not null`
- `page_views bigint not null default 0`
- Primary key: (`site_id`, `bucket_date`, `page_path`)

### daily_referrer_metrics
- `site_id uuid not null references sites(id)`
- `bucket_date date not null`
- `referrer_origin varchar(255) not null` — use explicit categories such as DIRECT_OR_UNKNOWN when absent
- `page_views bigint not null default 0`
- Primary key: (`site_id`, `bucket_date`, `referrer_origin`)

### daily_device_metrics
- `site_id uuid not null references sites(id)`
- `bucket_date date not null`
- `device_category varchar(32) not null`
- `page_views bigint not null default 0`
- Primary key: (`site_id`, `bucket_date`, `device_category`)

### daily_browser_metrics
- `site_id uuid not null references sites(id)`
- `bucket_date date not null`
- `browser_category varchar(32) not null`
- `page_views bigint not null default 0`
- Primary key: (`site_id`, `bucket_date`, `browser_category`)

### daily_unique_visitors
- `site_id uuid not null references sites(id)`
- `bucket_date date not null`
- `visitor_id uuid not null`
- Primary key: (`site_id`, `bucket_date`, `visitor_id`)

This membership table allows exact distinct visitor counts across multiple retained dates. Do not calculate a multi-day unique count by summing daily unique counts.

### email_action_tokens
- `id uuid primary key`
- `account_id uuid not null references accounts(id)`
- `token_hash bytea not null unique`
- `purpose varchar(24) not null` — EMAIL_VERIFY or PASSWORD_RESET
- `expires_at timestamptz not null`
- `consumed_at timestamptz null`
- `created_at timestamptz not null`

Store only a cryptographic hash of the one-time token. Tokens must be single-use, expire, and be invalidated after successful use. Consider separate tables if operational or indexing needs justify them.

### site_deletion_jobs
- `id uuid primary key`
- `site_id uuid not null`
- `workspace_id uuid not null`
- `requested_by_account_id uuid not null`
- `status varchar(20) not null` — PENDING, RUNNING, COMPLETED, FAILED
- `requested_at timestamptz not null`
- `completed_at timestamptz null`
- `last_error_code varchar(64) null`

The job records the deletion request after the site is disabled/deleted. Deletion must cover raw events, aggregates, visitor membership, and related derived data. Keep the job record/audit evidence without retaining analytics payloads.

### Spring Session JDBC tables
Use Spring Session JDBC's supported schema for session persistence. Do not hand-design or casually modify its internal tables. Apply the vendor-provided schema migration and indexes for the selected Spring Session version.

## 3. Event processing transaction

For each event in a queue batch:

1. Resolve the site from the trusted site ID and verify that it is active.
2. Attempt to insert (`site_id`, `event_id`) into `raw_events`.
3. If the unique key already exists, classify as duplicate and do not change aggregates.
4. If inserted, increment the site's daily page-view row.
5. Increment the matching page, referrer, device, and browser aggregate rows.
6. Insert (`site_id`, UTC event date, `visitor_id`) into `daily_unique_visitors` with conflict-ignore semantics.
7. Commit the transaction.

If any aggregate update fails, the transaction rolls back, including the raw event insert. A redelivered message can safely retry. Do not acknowledge the queue message until all events in the message have either committed or been safely classified as duplicates/invalid according to the poison-message policy.

## 4. Time and validation rules

- Persist event, receipt, and processing times as UTC instants.
- Bucket analytics by UTC date in MVP.
- Accept event timestamps no more than 24 hours in the past and no more than 5 minutes in the future relative to server receipt time. Reject out-of-window events rather than allowing arbitrary historical injection.
- The tracker strips query strings and fragments. The server independently parses and sanitises URLs, verifies the origin against the site's allowlist, and stores only the path.
- Set explicit maximum lengths and reject overlong paths/origins; never silently truncate identifiers into collisions.

## 5. Retention jobs

- Delete raw events with `received_at` older than 30 days.
- Delete daily aggregate and visitor-membership rows older than 13 months.
- Run deletion in bounded batches to avoid long locks and database pressure.
- Site deletion overrides normal retention and removes all associated analytics rows.
- Document backup retention and restore/deletion implications before production.
- Monitor job success, duration, rows deleted, and failures.

## 6. Indexing, partitioning, and growth

Do not partition tables at the outset. Measure row counts, query plans, vacuum behaviour, index size, and retention-job duration first. If raw event volume makes maintenance expensive, introduce time partitioning through a reviewed migration. The aggregate tables and visitor membership table need workload-driven indexes; avoid speculative indexes on every column.

## 7. Required tests

- Duplicate event delivered twice increments no aggregate more than once.
- Two workers concurrently receive the same event without double counting.
- A failed aggregate update rolls back the raw event insert.
- Unique visitors across a multi-day range are distinct across all days, not summed daily totals.
- Events at UTC day boundaries land in the correct bucket.
- Retention removes only records beyond the configured cutoff.
- Deleting a site removes all associated raw and aggregate analytics.
- Cross-workspace queries cannot access another workspace's sites or analytics.
