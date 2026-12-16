# SQL

## Case and Layout

- Write SQL keywords in UPPERCASE in queries inside code and docs: `SELECT * FROM drafts WHERE id = ?`.
- Write SQL keywords in lowercase in `.sql` migration files: `create table accounts (`.
- Write identifiers in lowercase snake_case. Never quote an identifier unless a reserved word forces it, such as `"order"`.
- Keep a query on one line while it fits the project's line limit.
- When it does not fit, open a multi-line string on a new line and put each clause on its own line, indented 2 spaces: `SELECT`, `FROM`, `LEFT JOIN`, `WHERE`, `ORDER BY`.
- Indent column definitions 2 spaces in a migration, one column per line.
- End each statement in a migration file with a semicolon. Do not end a query string in code with one.
- Write `AS` for every alias, and qualify every column with its table or alias in a join.

## Tables and Columns

- Name a table in plural snake_case: `accounts`, `api_keys`. Prefix a child table with its parent in the singular: `draft_versions`, `draft_pages`.
- Name the primary key `id`.
- Name a foreign key `<singular table>_id`: `account_id`, `draft_version_id`. Prefix a role when the name alone is unclear: `created_by_account_id`.
- Give every table `created_at` and `updated_at`, both `NOT NULL`. Set `updated_at` on every update.
- Mark a column `NOT NULL` unless a missing value means something.
- Record a state change as a nullable `<event>_at` timestamp, not a boolean: `deleted_at`, `revoked_at`, `disabled_at`, `favorited_at`, `last_used_at`.
- Constrain enums and ranges with `CHECK`: `check (role in ('admin', 'member'))`, `check (file_size >= 0)`.
- Give a JSON column a default of `'{}'` or `'[]'` and `NOT NULL`.
- Declare a foreign key inline: `account_id text not null references accounts(id)`. Write `ON DELETE` only when rows are hard deleted.

## Keys and Timestamps by Engine

- SQLite and D1: store the id as `text primary key`, generated in the application with `nanoid(12)`. Store timestamps as `text` in ISO 8601, set by the application. Store booleans as `integer` with `check (column in (0, 1))`. Store JSON as `text` with `check (json_valid(column))`.
- Postgres: store the id as `uuid primary key` with a database default. Store timestamps as `timestamptz not null default now()`. Store JSON as `jsonb not null default '{}'::jsonb`.

## Soft Delete

- Soft delete with `deleted_at`. Filter `deleted_at IS NULL` in every read that serves users.
- Keep a value unique among live rows with a partial unique index: `CREATE UNIQUE INDEX ... WHERE deleted_at IS NULL`.

## Indexes and Uniqueness

- Name an index `idx_<table>_<columns or purpose>`, without the `_id` suffix: `idx_api_keys_account`, `idx_drafts_account_active`.
- Declare a single-column unique inline with `unique`, and a composite one as a table constraint: `unique (draft_id, version_number)`.
- Use a unique index for a column added later, since SQLite cannot add a unique constraint with `alter table`.
- Order composite index columns to match the filter, then the sort: `(account_id, deleted_at, updated_at)`.
- Mark a case-insensitive text column `collate nocase`, and repeat `COLLATE NOCASE` in the query that compares it.

## Migrations

- Name and number migrations the way the tool orders them: `0001_create_accounts.sql` for Wrangler, `V0.0.1__create_vector_extension.sql` for Flyway.
- Name a migration verb first: `create_<table>`, `alter_<table>_with_<column>`, `create_indexes_on_<table>`.
- Put one change in a migration: one table with its indexes, or one added column.
- Never edit a migration after you commit it. Add a new one.
- Do not write down migrations.
- When the migration does not run under a tool that records applied versions, guard each statement with `IF NOT EXISTS` or `IF EXISTS`.
- Never drop a table or database in a migration to make it rerunnable.
- Write no comments in migration files.

## Schema Changes

- Change the schema only when the task needs it.
- Add, do not rewrite. Do not rename, retype, or drop a column or table that holds data unless the user asks.
- Store the facts, and derive the rest. Before you add a column, check whether the existing columns already answer the question. Do not store a value the code can compute, such as a duration or whether a user can edit a row.
- Never store one fact twice, such as `confirmed` next to `confirmed_at`. One write will update only one of them.
- Store states that exclude each other in one `status` column, with a `CHECK` on its values, not one boolean or one timestamp per state. Record when the work ran with `started_at` and `finished_at`, and derive the rest: a failure time is `finished_at` with `status = 'failed'`.
- Keep the columns that explain a row: the source system's IDs, who or what created it, and the `<event>_at` timestamps. Do not drop one because the code no longer reads it.
- When a row fails or is rejected, store why: `failure_reason`, the source's error code, or the payload that caused it.

## Let the Database Do the Work

Prefer a database feature over the same logic written in code.

- Filter, sort, group, count, and paginate in the query, not on rows loaded into code.
- Join in one query instead of looping over rows and querying each one.
- Enforce rules with constraints: `NOT NULL`, `UNIQUE`, `CHECK`, foreign keys, and partial unique indexes. Do not check them in code before a write.
- Write an upsert with `ON CONFLICT ... DO UPDATE` or `DO NOTHING`, not a read followed by an insert or an update.
- Read the written row back with `RETURNING`, not with a second query.
- Set defaults and derived values in the schema or in the statement: column defaults, `COALESCE`, generated columns.
- Use window functions, common table expressions, and the engine's JSON functions where they replace a loop in code.
- Run writes that must succeed together in one transaction or batch.
- Add an index for every filter and sort a frequent query uses, and check the plan with `EXPLAIN QUERY PLAN` or `EXPLAIN ANALYZE`.

## Queries in Code

- Bind every value: `?` in SQLite and D1, `$1` in Postgres.
- Interpolate only identifiers that come from code, such as a table name passed to a repository. Escape any identifier that comes from input.
- Select `*` to read a whole entity in its repository. List the columns for summaries, joins, and any table that holds secrets.
- Give every query that returns a list an `ORDER BY`.
- Use `RETURNING` to update and read the changed row in one statement.
- Compute a derived value in the same statement as the write, not in a read before it: `(SELECT COALESCE(MAX(version_number), 0) + 1 FROM draft_versions WHERE draft_id = ?)`.
- Insert many rows in one statement: `FROM json_each(?)` in D1, multi-row `VALUES` in Postgres.
- In Postgres, run work in an explicit transaction, and set `SET LOCAL statement_timeout` and `SET LOCAL lock_timeout` inside it. Open reads with `BEGIN READ ONLY`.
