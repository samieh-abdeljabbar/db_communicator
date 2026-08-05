# DB Communicator — Design

**Date:** 2026-08-05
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
- Editing and deleting rows (v1 forms are insert-only)
- Multiple users, authentication, and concurrent-write handling

## Decisions

| Question | Decision |
|---|---|
| Database engines | SQLite (local file) and PostgreSQL |
| Users | Single user; connection-agnostic underneath so a shared Postgres works later |
| Structure design | Deterministic rules with a review-and-edit UI. No AI in v1. |
| Sheet layout | Clean — header on row 1, data straight after. No range picker, no unpivoting. |
| Typical input | One workbook, many sheets; each sheet becomes a table |
| Re-import | Ask per table: append / replace / new table. No duplicate detection or upsert. |
| Primary keys | Surrogate `id` added by default; an existing column can be designated instead |
| Relationships | Declared during review, enforced as real FK constraints |
| Query layer | Both a visual filter builder and saved parameterized queries |
| Forms | Insert only, auto-generated from the schema |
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

### Application state

Connection profiles, saved queries, filter presets, import history, table and column
descriptions, and templates live in a **separate local SQLite file** in the application data
directory. This is never mixed into the user's business data.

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

## Import layer

A five-step wizard. Nothing is written to the target database until step 5.

### 1. Target and source

Pick a connection (or create one), then a folder or individual files. The scan accepts `.xlsx`,
`.xlsm`, `.xlsb`, `.xls`, and `.csv`.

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

- Include/skip toggle, and the target table name — sanitized, editable, with collisions flagged
  live
- A description field for the table, stored in application state and additionally written as a
  `COMMENT ON TABLE` when the target is Postgres (SQLite has no equivalent)
- A column grid: source header → column name, inferred type (overridable), nullable, primary key,
  and `references →` for declaring a relationship
- **Inference evidence per column** — "1,204 values, all integers, 0 blank", or "3 values aren't
  numeric: `N/A`, `-`, `pending` → widened to TEXT"
- A preview of the first ~20 rows **rendered as they would land in the database**, not as Excel
  displays them

That last item is the trust-builder: the user sees `01450` staying `01450`, or a date actually
parsing, before committing to anything.

### Inference

The governing rule is **never silently lose data**: on any conflict within a column, widen to
`TEXT` rather than guess. Conservative and boring beats clever.

Cases the rules engine must handle, each of which becomes a permanent regression test:

- **Text that looks numeric** — ZIP codes, phone numbers, part numbers, account numbers. Inferring
  `INTEGER` destroys leading zeros irrecoverably. Leading zeros force `TEXT`.
- **Dates** — Excel stores them as floats against a workbook-level epoch, and older Mac files use
  a different one. The cell's number format must be read, not just its value.
- **Mixed columns** — 900 numbers and three cells reading `N/A` or `-`.
- **Money** — floats accumulate rounding error, so `REAL` is never used for currency. Postgres gets
  native `NUMERIC(p,s)`. SQLite has no true decimal type, so a `Numeric` column is declared `TEXT`
  and stores the exact decimal string at a fixed scale. Storage stays exact and the file remains
  readable in any other SQLite tool. The cost is that ordering and aggregation on those columns
  need `CAST(x AS REAL)` in generated SQL — float error is then confined to transient sorts and
  sums, and never reaches a stored value.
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
- Type overrides that cannot succeed — `INTEGER` forced on a column holding `N/A`

Blockers must be resolved before Execute unlocks. Warnings can be acknowledged.

### 5. Execute

- Sheets sorted topologically by foreign-key dependency, so parent tables are created and
  populated before children
- One transaction per sheet, with batched inserts
- **Automatic CSV snapshot before any replace**, using the export module. This turns a destructive
  action into a recoverable one at almost no cost.
- A failing sheet rolls back to its own start; other sheets keep their results. A half-written
  table is never left behind.
- The final report names every table, rows inserted, rows skipped and why, and duration. It is
  saved to import history and can be exported.

## Query layer

### Filter builder

Pick a table, then add filter rows: column / operator / value.

**Operators offered depend on the column type** — this is where the typed schema model earns its
keep. Text gets contains / starts with / equals / is empty. Numbers and dates get `=`, `≠`, `<`,
`>`, between. Booleans get is true / is false. Every type gets is null / is not null. A
nonsensical filter cannot be constructed because the UI does not offer one.

The value input comes from the field spec: a date picker for dates, a checkbox for booleans, and
for a column with a declared `references`, a dropdown of real values from the parent table — the
user picks "Acme Corp", not customer ID 4471.

Boolean structure is deliberately shallow: conditions are `AND` by default, with one optional
level of `OR` grouping. Arbitrarily nested trees are a rabbit hole.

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
- Dropdown of parent rows from `references`
- The surrogate `id` and any column with a database default are hidden

Validation runs client-side from the field specs, but the database is the final authority.
Constraint violations are translated — "Customer must be one of the existing customers" rather
than a raw `23503` foreign-key violation. A short list of recent inserts sits below the form so
the user can see the record landed.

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
| **1** | `db`, `schema`, `excel`, `infer`, `import`, and the CSV half of `export`; connection manager, import wizard, review screen, pre-flight, execute, import history | Point at a folder → get a real database |
| **2** | Schema browser, filter builder, results grid, export UI entry points, `.xlsx` writer, saved filter presets | Find and extract the data |
| **3** | Field specs, insert forms, foreign-key dropdowns, error translation | Add records without SQL |
| **4** | Saved queries with parameters, read-only enforcement, promote-filter-to-query, templates | Repeatable reports and controlled intake |
