# DB Communicator

A Tauri desktop app that moves a small business off spreadsheets and onto a real database, then
gives them a front-end so nobody has to write SQL: **import** Excel → **query** with a visual
filter builder → **enter** new records through generated forms.

The full design is at
[`docs/superpowers/specs/2026-08-05-db-communicator-design.md`](docs/superpowers/specs/2026-08-05-db-communicator-design.md).
Read it before making architectural decisions — this file is the working summary, that file is the
source of truth.

## Status

Design approved, nothing scaffolded yet. Phase 1 is the next work.

## Stack

- **Shell:** Tauri v2
- **Frontend:** React + TypeScript + Vite
- **Rust:** `calamine` (read Excel), `rust_xlsxwriter` (write Excel), `csv`, `sqlx`
  (SQLite + Postgres), `keyring`, `thiserror`, `tracing`, `serde`
- **Targets:** SQLite (local file) and PostgreSQL. No other engines.

## Architecture

### The schema model is the spine

`SchemaModel { tables: Vec<Table> }`, where a `Column` carries name, type, nullability,
uniqueness, primary key, an optional foreign key, and an optional description. Foreign keys can
only point at unique columns, so declaring a relationship auto-suggests unique on its target.

It has **two producers** — the inference engine reading Excel, and live introspection reading a
database — and **three consumers** — the import planner, the query builder, and the form
generator. This is what keeps the three layers independent: the filter builder never knows an
Excel file existed.

The model is **introspected live, never cached**, so the app works against databases it did not
create.

### Modules (`src-tauri/src/`)

| Module | Responsibility |
|---|---|
| `db` | Connection profiles, pooling, dialect differences |
| `schema` | Model types, live introspection, DDL generation |
| `excel` | Read workbooks into raw sheets |
| `infer` | Raw sheet → proposed `Table` |
| `import` | Execute an approved plan |
| `query` | `QuerySpec` → parameterized SQL; saved queries |
| `forms` | Column → field spec; insert statements |
| `export` | Stream statement results to CSV / `.xlsx` |
| `commands` | Tauri command surface |

Business logic lives in Rust. The frontend is presentation — it renders what the commands return
and sends back user intent. If you find yourself building SQL or inferring types in TypeScript,
it belongs in a module above.

## Rules that are not negotiable

These are structural. Breaking one is a bug even if the feature works.

1. **Values are bound as parameters. Identifiers are never interpolated from frontend input.**
   Table and column names are validated against the live introspected schema, then quoted by the
   dialect. The filter builder passes column names constantly — this cannot rely on remembering.

2. **Saved queries are read-only by construction.** A single `SELECT`, validated on save,
   executed inside a read-only transaction (`SET TRANSACTION READ ONLY` on Postgres, a read-only
   connection on SQLite).

3. **Inference never silently loses data.** On any conflict within a column, widen to `TEXT`.
   Leading zeros always force `TEXT` — inferring `INTEGER` on a ZIP code destroys it
   irrecoverably. Money is never `REAL`: Postgres gets native `NUMERIC(p,s)`, SQLite gets a
   `NUMERIC_TEXT(p,s)`-declared column holding the exact decimal at a fixed scale — the declared
   name survives introspection — with `CAST(x AS REAL)` applied for filtering, sorting, and
   aggregation, never storage. Every automatic decision must be visible and overridable in the
   review grid.

4. **`query` returns a statement, not rows.** The grid paginates it; the exporter streams it.
   Filtered export falls out for free, and a large export never passes through the frontend.

5. **Dialect differences stay inside `db`.** A `Dialect` trait owns identifier quoting and
   `ColumnType` → SQL type mapping. `AUTOINCREMENT` versus `SERIAL` must never leak upward.

6. **`infer` is a trait.** The rules engine is the only implementation. AI is a planned second
   implementation — do not couple anything to the concrete type.

7. **Nothing is written to the target database before the Execute step.** Read, review, and
   pre-flight are all non-destructive.

8. **Replace always snapshots first**, via the export module, before it wipes anything. Replace
   is delete-then-insert in one transaction with deferred FK checks, never drop-and-recreate, and
   pre-flight blocks a replace that would orphan existing rows in referencing tables.

9. **No raw driver errors reach the UI.** Map them to a `kind` / `message` / `detail` / `hint`
   shape naming the offending table and column. "The workbook is open in Excel" must say that,
   not "IO error 32".

10. **App state and user data never mix.** Connection profiles, saved queries, presets, import
    history, descriptions, and templates live in a separate SQLite file in the app data
    directory. Passwords live in the OS keychain, never on disk.

## Testing

`infer` is the highest-value suite in the project — table-driven, input cells in, expected `Table`
out. Every messy-Excel case that surfaces becomes a permanent regression test with a fixture in
`tests/fixtures/`.

`query` gets golden tests per dialect: `QuerySpec` in, expected SQL and bound parameters out.
`import` gets integration tests against temp SQLite and containerized Postgres. `export` gets a
round-trip test. Frontend testing stays light — component tests for the review grid and filter
logic, no end-to-end in v1.

## Phases

1. **Foundation + import** — `db`, `schema`, `excel`, `infer`, `import`, and the CSV half of
   `export` (the pre-replace snapshot depends on it); connections, wizard, review screen,
   pre-flight, execute, history
2. **Browse, filter, export** — schema browser, filter builder, results grid, export UI entry
   points, `.xlsx` writer, saved presets, wide-sheet lint (optional)
3. **Forms** — field specs, insert forms, FK dropdowns, error translation, session-scoped insert
   undo
4. **Saved queries + templates** — parameters, read-only enforcement, promote-filter-to-query,
   template generate and match

Deliberately deferred, and recorded so the design does not preclude them: a join builder (v1 ships
single-hop lookup display, but implemented as a real join so the generator already handles them),
AI inference, editing and deleting rows (beyond the session-scoped insert undo), sheet reshaping
and unpivoting (clean sheets are an explicit contract — data is reshaped upstream in Excel),
multi-user.

## Conventions

- Scope is the deliverable. YAGNI applies hard — this design has already had features cut from it
  on purpose. Do not add them back without asking.
- Prefer small, focused files. When one grows large it is usually doing too much.
- Windows is the primary development platform. Paths, file locking, and keychain behavior should
  be verified there first.
