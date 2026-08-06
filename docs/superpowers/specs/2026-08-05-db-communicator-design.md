# DB Communicator — Design

**Date:** 2026-08-05
**Revised:** 2026-08-06 — post-review amendments (type fidelity, re-import semantics, FK ergonomics)
**Status:** Approved

## Purpose

A Tauri desktop application that takes a small business off spreadsheets and onto a real
database, then gives them a front-end simple enough that nobody needs to write SQL again.

Three layers on one foundation:

1. **Import** — scan a folder of workbooks, infer a structure, review it, write it to a database.
2. **Query** — a visual filter builder and saved parameterized queries, with CSV and Excel export.
3. **Entry** — pick a table, get an auto-generated form, add a record.

The import runs a handful of times. Layers 2 and 3 are the daily use.

## Scope

**In scope for v1 (phases 1–4):** everything in the phase table below.

**Explicitly out of scope, recorded so the design does not preclude them:**

- A multi-table join builder (v1 ships single-hop lookup display; see [Query layer](#query-layer))
- AI-assisted inference (slots in behind the `Inferrer` trait; see [Inference](#inference))
- Editing and deleting rows (v1 forms are insert-only, with one narrow exception: a
  session-scoped undo of this session's inserts; see [Entry layer](#entry-layer))
- Reshaping and unpivoting sheets — by deliberate choice, the clean-data contract (see
  [What the import expects](#what-the-import-expects)) puts reshaping upstream in Excel
- Multiple users, authentication, and concurrent-write handling

## Decisions

| Question | Decision |
|---|---|
| Database engines | SQLite (local file) and PostgreSQL |
| Users | Single user; connection-agnostic underneath so a shared Postgres works later |
| Structure design | Deterministic rules with a review-and-edit UI. No AI in v1. |
| Sheet layout | Clean by contract — see [What the import expects](#what-the-import-expects). No range picker, no unpivoting. |
| Typical input | One workbook, many sheets; each sheet becomes a table |
| Re-import | Ask per table: append / replace / new table. Append is compatibility-checked; replace is delete-then-insert. No duplicate-row detection or upsert. |
| Primary keys | Surrogate `id` added by default; an existing column can be designated instead |
| Unique constraints | Declarable per column in review; required — and auto-suggested — on any column a relationship points at |
| Relationships | Declared during review, enforced as real FK constraints |
| Label columns | Every table designates a display column, consumed by all foreign-key UI |
| Login / identity | No app login — identity is the database connection. Startup reopens the last-used connection. |
| Query layer | Both a visual filter builder and saved parameterized queries |
| Forms | Insert only, auto-generated from the schema, plus session-scoped undo of this session's inserts |
| Export | CSV and `.xlsx`; filter results, whole tables, and saved-query results |
| Templates | Phase 4 |
| Per-column exclusion during review | Not included |

## Architecture

### The schema model

The spine of the application is one shared type:

```rust
enum ColumnType {
    Text,
    Integer,
    Real,
    Boolean,
    Date,
    Timestamp,
    Numeric { precision: u8, scale: u8 },
}

struct Column {
    name: String,
    ty: ColumnType,
    nullable: bool,
    is_unique: bool,
    is_primary_key: bool,
    references: Option<ForeignKey>,
    description: Option<String>,
}

struct Table {
    name: String,
    columns: Vec<Column>,
    description: Option<String>,
}

struct SchemaModel {
    tables: Vec<Table>,
}
```

It has **two producers** — the inference engine reading Excel, and live introspection reading a
real database — and **three consumers** — the import planner, the query builder, and the form
generator.

This is what keeps the layers independent. The filter builder never knows an Excel file existed;
it reads a `SchemaModel`. And because the model is introspected live rather than cached, the
application works against databases it did not create.

`is_unique` earns its place in the model because foreign keys demand it: a relationship can only
point at a unique column, so declaring one auto-suggests uniqueness on its target, and
introspection reads unique constraints and indexes back so the model round-trips.

### Type fidelity on SQLite

SQLite has no native boolean, date, timestamp, or decimal types — and because the model is
introspected live, anything the DDL fails to preserve is lost by the next session. The rule:
**logical types are encoded in the declared column type name**, which SQLite stores verbatim in
its schema and introspection parses back.

- `Boolean` → declared `BOOLEAN`, stored as 0/1
- `Date` / `Timestamp` → declared `DATE` / `TIMESTAMP`, stored as ISO-8601 text
- `Numeric { p, s }` → declared `NUMERIC_TEXT(p,s)` — the name contains `TEXT`, so SQLite gives
  the column TEXT affinity and the exact decimal string is stored unmodified

No metadata sidecar. A sidecar would quietly reintroduce caching and break the property that the
application works against databases it did not create. A database this application created
round-trips its types perfectly; a foreign database presents whatever its declared types say,
which is the honest answer.

Generated SQL applies `CAST(x AS REAL)` to `NUMERIC_TEXT` columns in **filter comparisons,
sorting, and aggregation** — a `>` on a raw TEXT column would compare strings, where
`"99" > "100"`. Float error stays confined to transient computation and never reaches a stored
value.

### Modules

Rust, under `src-tauri/src/`. Each module has one responsibility.

| Module | Responsibility | Depends on |
|---|---|---|
| `db` | Connection profiles, pooling, dialect differences | — |
| `schema` | Model types, live introspection, DDL generation | `db` |
| `excel` | Read workbooks into raw sheets | — |
| `infer` | Raw sheet → proposed `Table` (behind a trait) | `schema`, `excel` |
| `import` | Execute an approved plan: create tables, batch-insert | `schema`, `db` |
| `query` | `QuerySpec` → parameterized SQL; saved queries | `schema`, `db` |
| `forms` | Column → field spec; build insert statements | `schema`, `db` |
| `export` | Stream a statement's results to CSV or `.xlsx` | `query`, `db` |
| `commands` | Tauri command surface — thin wrappers, zero logic | all |

Three structural rules:

- **`infer` is a trait, not a function.** The rules engine is the only implementation in v1. AI
  slots in later as a second implementation without touching any other module.
- **Dialect differences are confined to `db`.** A `Dialect` trait handles identifier quoting and
  the `ColumnType` → SQL type mapping, so `AUTOINCREMENT` versus `SERIAL` never leaks upward.
- **`query` returns a statement, not rows.** It produces a prepared statement plus bound
  parameters. Two consumers execute it: the results grid wraps it in `LIMIT`/`OFFSET` for one
  page, and the exporter streams every row to a file. Filtered export therefore costs nothing
  extra, and a million-row export never passes through the frontend.

### The field spec

A second shared abstraction, smaller than the schema model but the same idea: how a `Column`
becomes an input widget. One module, three consumers — insert forms, saved-query parameter
forms, and filter builder value inputs.

### Label columns

Every table designates a **label column** — the human-readable value that stands in for its
rows. Set in the review screen, defaulting heuristically to the first unique text column, stored
in application state. Three consumers, the same three surfaces the foreign-key machinery touches:
lookup display in the results grid, foreign-key dropdowns in forms, and foreign-key value pickers
in the filter builder. All of them show "Acme Corp", never customer ID 4471.

Foreign-key dropdowns are typeahead-searchable everywhere they appear — a plain dropdown is
unusable at real-world cardinalities.

### Application state

Connection profiles, saved queries, filter presets, import history, table and column
descriptions, label columns, and templates live in a **separate local SQLite file** in the
application data directory. This is never mixed into the user's business data.

Database passwords go to the OS keychain via `keyring`, never into that file.

### Security

Values are always bound as parameters. Identifiers — table and column names — are **never**
interpolated from frontend input; they are validated against the live introspected schema first,
then quoted by the dialect.

The filter builder passes column names around constantly, so this has to be structural rather
than remembered.

Saved queries must be a single `SELECT`, validated on save and executed inside a read-only
transaction (`SET TRANSACTION READ ONLY` on Postgres, a read-only connection on SQLite). A saved
query must never be able to drop a table, and that guarantee is enforced by the runtime, not by
convention.

### Stack

- **Shell:** Tauri v2
- **Frontend:** React + TypeScript + Vite
- **Rust:** `calamine` (read Excel), `rust_xlsxwriter` (write Excel), `csv`, `sqlx` (both
  engines), `keyring` (credentials), `thiserror` (errors), `tracing` (logging), `serde`

## Application shell

A left sidebar frames the whole application. At its top sits the **active connection** — a
switcher naming the database everything below operates on. Switching connections switches the
entire app's context: Browse, Enter data, and Saved queries all re-introspect against the new
target. Beneath it, the work areas: **Import**, **Browse**, **Enter data**, **Saved queries**,
and **History**, with **Connections** anchored at the bottom. Sections appear as their phase
ships — phase 1 is Connections, Import, and History.

On launch the app reopens the last-used connection and the last-used work area. A first-ever
launch opens Connections.

### Connections and identity

**There is no app login.** The application is single-user and local; identity lives at the
database-connection level, and a connection profile is the unit of identity:

- **SQLite** — a profile is just a file path. No credentials exist anywhere. The "create a new
  local database for me" default (see [Target and source](#1-target-and-source)) means most
  users never see a password at all.
- **PostgreSQL** — host, port, database, user, password. The password goes to the OS keychain
  (Windows Credential Manager, via `keyring`) and never to disk; everything else lives in the
  profile row in application state. The app does not manage database users — accounts and
  permissions belong to whoever administers the server, which is the right boundary for a
  single-user v1.

The connection manager lists profiles (name, engine, target, last used) and creates new ones,
engine choice first. **Test connection** validates before saving and reports mapped errors —
"host unreachable", "wrong password", and "database does not exist" are distinct hints, per the
error-handling rules. Removing a profile forgets the connection; it never touches the database
itself.

## Import layer

A five-step wizard. Nothing is written to the target database until step 5.

### What the import expects

The import contract is **clean, normalized sheets** — a deliberate philosophy, not a limitation
waiting to be fixed: reshaping happens upstream in Excel, before data reaches the application.
Clean means:

- The header is row 1 and data starts on row 2
- One entity per sheet — a sheet of stations, a sheet of knowledge items
- No repeating column groups (`Knowledge 1`, `Knowledge 2`, …) — that shape is a junction table
  lying on its side, and it should arrive already stood up
- Many-to-many relationships arrive as an explicit junction sheet, one row per pair

The application never reshapes data. An optional phase-2 lint may *flag* a wide-looking sheet
(numbered repeating headers) and suggest reshaping, but it will never transform one.

### 1. Target and source

Pick a connection (or create one), then a folder or individual files. The scan accepts `.xlsx`,
`.xlsm`, `.xlsb`, `.xls`, and `.csv`.

For first-time users the connection step offers a **"create a new local database for me"**
default — an app-managed SQLite file in Documents — so the wizard's scariest question becomes
its easiest. Creating or opening a SQLite file under a known sync directory (OneDrive, Dropbox,
Google Drive) warns that live file sync can corrupt a database.

### 2. Read

Each sheet becomes a `RawSheet`: the header row, then every data row.

**Every row is inspected, never a sample.** Sampling produces the classic failure where a column
looks like an integer for 500 rows and hits `N/A` on row 900 — after the user has already approved
it. Above roughly 250,000 rows in a sheet the application warns that the scan will take a while and
accumulates type evidence row by row rather than materializing the whole sheet in memory; the
coverage is identical either way.

Empty sheets, header-only sheets, and hidden sheets are listed but unchecked by default.

### 3. Review

The most important screen in the application. One card per sheet:

- **An exceptions-first summary at the top of each card** — "3 columns need attention" — so
  twenty sheets do not demand six hundred decisions to find the one that matters. The full grid
  stays a click away.
- Include/skip toggle, and the target table name — sanitized, editable, with collisions flagged
  live
- A description field for the table, stored in application state and additionally written as a
  `COMMENT ON TABLE` when the target is Postgres (SQLite has no equivalent)
- The table's label column (see [Label columns](#label-columns)), defaulted heuristically
- A column grid: source header → column name, inferred type (overridable), nullable, unique,
  primary key, and `references →` for declaring a relationship. Declaring a relationship
  auto-suggests unique on the column it points at.
- **Inference evidence per column** — "1,204 values, all integers, 0 blank", or "3 values aren't
  numeric: `N/A`, `-`, `pending` → widened to TEXT"
- A preview of the first ~20 rows **rendered as they would land in the database**, not as Excel
  displays them

That last item is the trust-builder: the user sees `01450` staying `01450`, or a date actually
parsing, before committing to anything.

Review state — overrides, descriptions, relationships, everything — persists as a draft. Closing
the application mid-wizard loses nothing.

### Inference

The governing rule is **never silently lose data**: on any conflict within a column, widen to
`TEXT` rather than guess. Conservative and boring beats clever.

Cases the rules engine must handle, each of which becomes a permanent regression test:

- **Text that looks numeric** — ZIP codes, phone numbers, part numbers, account numbers. Inferring
  `INTEGER` destroys leading zeros irrecoverably. Leading zeros force `TEXT`.
- **Dates** — Excel stores them as floats against a workbook-level epoch, and older Mac files use
  a different one. The cell's number format must be read, not just its value. CSV files have no
  number format, so string dates infer only when unambiguous across the whole column — a column
  where `01/02/2026` could be day-first or month-first widens to `TEXT` with a warning rather
  than guessing.
- **Mixed columns** — 900 numbers and three cells reading `N/A` or `-`.
- **Money** — floats accumulate rounding error, so `REAL` is never used for currency. Postgres gets
  native `NUMERIC(p,s)`. SQLite has no true decimal type, so a `Numeric` column is declared
  `NUMERIC_TEXT(p,s)` — TEXT affinity, storing the exact decimal string at a fixed scale, with
  the declared name surviving introspection (see
  [Type fidelity on SQLite](#type-fidelity-on-sqlite)). Storage stays exact and the file remains
  readable in any other SQLite tool. The cost is that filter comparisons, ordering, and
  aggregation on those columns need `CAST(x AS REAL)` in generated SQL — float error is then
  confined to transient computation and never reaches a stored value.
- Currency symbols, thousands separators, percentages, scientific notation.
- Booleans written as `Yes` / `Y` / `TRUE` / `1`.
- **Naming** — sheet names allow spaces and `&` and cap at 31 characters; Postgres caps
  identifiers at 63 bytes and folds unquoted names to lowercase, so `Q1 Sales` and `q1_sales`
  collide there but not in SQLite. Duplicate and blank column headers within a sheet need the same
  treatment. Reserved words (`order`, `user`, `group`) are quoted or renamed.

Every automatic decision is visible and overridable in the review grid.

### 4. Pre-flight

Runs against the live database, still writing nothing:

- Table-name collisions, both between sheets and against existing tables
- For each existing table: append / replace / new, with its import history shown ("from
  `Sales.xlsx`, 3 Mar 2026, 12,400 rows")
- **Orphan check on every declared relationship**, with the offending values listed — for example
  "`Orders.customer_id`: 14 values with no match in `Customers`". The user then fixes the sheet,
  keeps the relationship without the constraint, or lets those rows through as nulls. Without this
  check, enforced foreign keys turn a two-minute import into a debugging session, because legacy
  spreadsheets have orphans constantly.
- **Duplicate check on the referenced side of every relationship** — a foreign key needs a unique
  target, so "`stations.station_code`: `PACK-04` appears 2×" is a blocker exactly the way an
  orphan is
- **For append targets, a schema-compatibility diff** against the existing table: added columns,
  missing columns, and values that no longer fit the existing column types, listed the way
  orphans are. Append never alters the existing schema — incompatibilities are fixed in the sheet
  or routed to a new table.
- **For replace targets, existing rows in referencing tables that the replace would orphan** —
  "replacing `stations` would orphan 230 rows in `station_knowledge`". Resolved by including the
  child table in the import, or not replacing.
- Self-referential and circular foreign-key dependencies, detected here so Execute can defer
  constraint checking for those tables instead of failing mid-insert
- Type overrides that cannot succeed — `INTEGER` forced on a column holding `N/A`

Blockers must be resolved before Execute unlocks. Warnings can be acknowledged.

### 5. Execute

- Sheets sorted topologically by foreign-key dependency, so parent tables are created and
  populated before children
- One transaction per sheet, with batched inserts
- **Automatic CSV snapshot before any replace**, using the export module. This turns a destructive
  action into a recoverable one at almost no cost.
- **Replace is delete-then-insert inside one transaction**, never drop-and-recreate — constraints,
  surrogate ids, and dependent objects survive. Foreign-key checking is deferred within the
  transaction (`DEFERRABLE INITIALLY DEFERRED` on Postgres, `PRAGMA defer_foreign_keys` on
  SQLite); the same mechanism carries self-referential tables through their own inserts.
- A failing sheet rolls back to its own start; other sheets keep their results. A half-written
  table is never left behind.
- The final report names every table, rows inserted, rows skipped and why, and duration. It is
  saved to import history and can be exported.

## Query layer

### Schema browser

The Browse area opens with a read-only view of the connected database: every table with its
columns, types, nullability, relationships, and the descriptions captured during import — all
from live introspection, so it is equally at home in a database the app did not create. Picking
a table from it is the entry point to the filter builder.

### Filter builder

Pick a table, then add filter rows: column / operator / value.

**Operators offered depend on the column type** — this is where the typed schema model earns its
keep. Text gets contains / starts with / equals / is empty. Numbers and dates get `=`, `≠`, `<`,
`>`, between. Booleans get is true / is false. Every type gets is null / is not null. A
nonsensical filter cannot be constructed because the UI does not offer one.

The value input comes from the field spec: a date picker for dates, a checkbox for booleans, and
for a column with a declared `references`, a typeahead dropdown of real rows from the parent
table, shown by its label column — the user picks "Acme Corp", not customer ID 4471.

Boolean structure is deliberately shallow: **groups of `AND`-ed conditions joined by `OR`** —
"match all of these, or all of these". One level, no nesting; arbitrarily nested trees are a
rabbit hole. Most of the appetite for nesting disappears anyway with the **"is one of"**
operator — a multi-select compiling to SQL `IN`, so "region is East or West" is one condition,
not a group.

**Single-hop lookup display instead of a join builder.** Declared relationships let the grid show
`customer_name` where the table holds `customer_id`, resolved automatically from the foreign key.

**This is implemented as a real join.** The query module takes a `QuerySpec` with a `from`, a
`joins` list, conditions, selected columns, and sort. In v1 the UI only ever emits the single-hop
joins that lookup display needs, but the SQL generator handles joins generally and is tested from
day one. Adding a join builder later is a UI change, not a rewrite of SQL generation.

Results are paginated at 200 rows per page with a separate count query. Any configured filter can
be saved as a named preset.

### Saved queries

Stored as SQL with named parameters (`:start_date`, `:customer_id`). On save the application
extracts the parameters and asks for a type and label for each; running one renders a small form
from those specs, using the same field-spec code as everywhere else.

Two things keep this from being "here is a blank SQL editor":

- **Promote a filter to a query.** Build it visually, save it as a query, and the generated SQL
  becomes the starting point to edit and parameterize.
- **Read-only enforcement**, as described under [Security](#security).

### Export

One engine, three entry points: current filter results (the full result set, not the visible
page), a whole table, and saved-query results. Both CSV and `.xlsx` are supported. The exporter
consumes the statement produced by `query` and streams rows straight to the file.

**The CSV half of this module ships in phase 1**, because the automatic pre-replace snapshot in the
import step depends on it. Phase 2 adds the `.xlsx` writer and the user-facing export entry points.

## Entry layer

Pick a table, and `forms` turns each column into a field:

- Widget from the column type
- Required from `NOT NULL`
- Label from the column description if one was set during import; otherwise the column name,
  prettified
- Typeahead dropdown of parent rows from `references`, shown by the parent's label column
- The surrogate `id` and any column with a database default are hidden

Validation runs client-side from the field specs, but the database is the final authority.
Constraint violations are translated — "Customer must be one of the existing customers" rather
than a raw `23503` foreign-key violation. A short list of recent inserts sits below the form so
the user can see the record landed.

Each recent-insert row carries a **Remove** action, valid only for rows inserted this session and
deleted by their known id. This is deliberately not row editing — that stays deferred to v2. It
exists because the form shows the user their mistake seconds after they make it, and "picked the
wrong station" must not require another tool.

## Templates (phase 4)

A template is a persisted `Table` plus its source-header mapping. Saved from any imported sheet or
existing table. It does two jobs:

- **Generate a blank workbook** — correct headers, correct types, one sheet per table, foreign-key
  columns as validated dropdowns of current values. Hand it to whoever collects the data, and what
  comes back imports cleanly.
- **Fast-path an import** — a file matching a template skips the review screen and goes straight to
  pre-flight. If headers drifted, the user gets a diff (`added: Region`, `missing: Territory`)
  rather than a silent guess.

Templates reuse the schema model and the `.xlsx` writer, so they are mostly plumbing.

The intended division of labor: **open import is for bootstrapping and new tables; templates are
the path for recurring intake.** There is no hard template-only gate — a one-off migration must
always be possible — but a templated import is the structurally safe one, and the UI treats it as
the default for tables that have a template.

This closes the loop: the initial import bootstraps the database, forms handle one-off entry, and
templates handle whatever still arrives as a spreadsheet.

## Error handling

Typed errors per module via `thiserror`. Commands return a stable shape — `kind`, `message`,
`detail`, `hint` — so the frontend never parses strings. Three classes, three treatments:

- **User-fixable** — a bad file, orphan foreign-key values, an impossible type override. Shown
  inline where it happened, with what to do about it. Never a toast that vanishes before it has
  been read.
- **Environmental** — database unreachable, folder permission denied, and the one that will
  actually come up: **the workbook is open in Excel**, which Windows refuses to read. That must be
  named explicitly, not reported as "IO error 32".
- **Bugs** — logged with full context via `tracing` to a rotating file in the application data
  directory. Generic message in the UI with a "copy diagnostics" button.

No raw driver error reaches the screen. `sqlx` failures are mapped to messages naming the
offending table and column.

## Testing

Putting the logic in Rust is what makes the interesting parts testable without a UI.

- **`infer` is the highest-value suite in the project.** Table-driven: input cells in, expected
  `Table` out. Every case listed under [Inference](#inference) becomes a permanent regression test.
  The fixture corpus in `tests/fixtures/` grows as real problems surface.
- **`query` gets golden tests** — a `QuerySpec` in, expected SQL and bound parameters out, per
  dialect. Catches dialect drift, and demonstrates structurally that no user string reaches SQL
  uninterpolated.
- **`import` gets integration tests** against a temporary SQLite file and a containerized Postgres:
  a failing sheet rolls back that sheet and no other, foreign-key ordering holds, replace snapshots
  before it wipes.
- **`export` gets a round-trip test** — import a fixture, export it, re-import, assert identical.
- **Frontend testing stays light.** Component tests for the review grid and filter logic. No
  end-to-end tests in v1; the cost-to-value ratio is poor at this size.

## Phases

Each phase ends with something usable.

| Phase | Contains | Ends with |
|---|---|---|
| **1** | `db`, `schema`, `excel`, `infer`, `import`, and the CSV half of `export`; app shell, connection manager, import wizard, review screen, pre-flight, execute, import history | Point at a folder → get a real database |
| **2** | Schema browser, filter builder, results grid, export UI entry points, `.xlsx` writer, saved filter presets, wide-sheet lint (optional) | Find and extract the data |
| **3** | Field specs, insert forms, foreign-key dropdowns, error translation, session-scoped insert undo | Add records without SQL |
| **4** | Saved queries with parameters, read-only enforcement, promote-filter-to-query, templates | Repeatable reports and controlled intake |
