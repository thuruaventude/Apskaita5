# Apskaita5 → Flask + React: Migration Assessment and Architecture Plan

**Status:** assessment only — no code changes accompany this document.
**Scope:** the whole Apskaita5 product as it exists in this repository.
**Audience:** engineering leadership deciding whether, how and in what order to fund a rewrite.

All counts in this document were measured against the checked-in source. Where a figure is an
estimate or a judgement call it is labelled as such.

---

## 1. Executive summary

Apskaita5 is a Lithuanian double-entry accounting and ERP suite: a .NET Framework 2.0/3.5
VB.NET application built on the CSLA.NET business-object framework, with a WinForms desktop
client, a MySQL (or SQLite) database, 68 client-side RDLC reports and a substantial body of
Lithuanian statutory tax and filing logic.

**Size (measured):**

| Metric | Value |
| --- | --- |
| VB.NET lines, total | 523,441 |
| — hand-written | **346,019** |
| — generated (`*.Designer.vb`) | 177,422 |
| Projects / solutions | 14 / 5 |
| Database tables (company DB) | 68 |
| Named SQL statements | 770 (MySQL) / 761 (SQLite) |
| Report layouts (`.rdlc`) | 68 |
| Desktop screens (`F_*.vb`) | 129 (153 designer files) |
| Authorization roles | 117 |
| Localizable strings (single `.resx`) | 5,220 |
| Government e-form templates (`.mxfd`/`.ffdata`) | 24 / 24 |
| **Automated tests** | **0** |
| **CI configuration** | **none** |

**Headline conclusion.** A faithful rewrite is feasible but large: on the order of
**175–260 person-months (~15–22 person-years)**, i.e. roughly **2–3 calendar years for a team
of eight**, dominated by the React front end, the reporting stack, the Documents domain and
payroll. See §7 for the breakdown and the assumptions behind it.

**The single most important finding is not the size — it is that the system has zero automated
tests and encodes statutory tax law whose correctness is legally consequential.** The rewrite's
critical path is therefore not writing Python and TypeScript; it is establishing a
*differential-testing harness* that proves the new system reproduces the old one's numbers
before anything is cut over. §8 treats this as a first-class workstream, and it is the reason
the phasing in §7 front-loads a parallel-run capability.

**Two pieces of good news** materially reduce the risk:

1. **The UI is genuinely thin.** Only 2 files in the 257k-line business layer touch
   `System.Windows.Forms`. Screens are data-binding harnesses over CSLA objects. Business rules
   do not have to be excavated from the presentation layer.
2. **All SQL is already externalized** into two XML "depository" files, keyed by name and tagged
   with the owning business object. The data-access surface is fully inventoriable up front.

**The main structural blocker** is that the business objects cannot be ported — they *are* CSLA
objects. Their state management, validation, authorization and persistence lifecycle are CSLA
idioms invoked several hundred times. CSLA 2.1.4 has no Python equivalent. The old code is a
*specification*, not a migration source. Every line of business logic will be re-expressed.

---

## 2. What the system does

Apskaita5 covers the accounting needs of a small-to-medium Lithuanian company:

- **General ledger** — chart of accounts, journal entries, posting templates, period closing,
  opening balances, financial-statement structures.
- **Documents** — sales and purchase invoices, proforma invoices, bank operations and statement
  import, cash/till orders, advance reports, mutual set-offs, accumulative costs, VAT
  operations.
- **Inventory (Goods)** — acquisition, discard, transfer, production, inventorisation,
  price-cut, revaluation; FIFO/LIFO cost layers via consignments.
- **Long-term assets** — acquisition, depreciation, value change, transfer, discard, with a
  per-period amortization schedule.
- **Payroll (Workers)** — labour contracts, timesheets, wage sheets, holiday-pay reserves,
  imprests, and Lithuanian wage taxation (NPD/PNPD allowances, GPM income tax, SODRA social
  security employee/employer split).
- **Reporting and statutory filing** — balance sheet, P&L, turnover and debt reports, plus
  Lithuanian government submissions: SAF-T (2.0 and 2.01), i.SAF VAT invoice register, and 24
  ABBYY eForm declarations (FR0572/0573/0600/0671/0471, GPM312/313, SAM v01–v07, 13-SD).

---

## 3. Current architecture

```
┌──────────────────────────────────────────────────────────────────┐
│ Apskaita3 (EXE host, .NET 3.5)                                   │
│   MDI shell, login, backup, user/company admin, e-form templates │
├──────────────────────────────────────────────────────────────────┤
│ AccDataBindingsWinForms (129 screens)   AccControlsWinForms      │
│   thin CSLA data-binding                  ObjectListView grids,  │
│   PrintingMethods.vb (6,701 lines)        editors, print, Excel  │
├──────────────────────────────────────────────────────────────────┤
│ ApskaitaObjects  — 257,529 hand-written lines, CSLA 2.1.4        │
│   Documents · Goods · Assets · Workers · General · ActiveReports │
│   HelperLists · Settings · Attributes · CommonValidation         │
├──────────────────────────────────────────────────────────────────┤
│ AccDataAccessLayer — SQLCommand, .sqld query depositories,       │
│   schema-gauge diff engine, security DB, MySQL/SQLite generators │
├──────────────────────────────────────────────────────────────────┤
│ MySQL (one database per company) + separate security database    │
└──────────────────────────────────────────────────────────────────┘

Deployment modes (CSLA data portal): Local · Remoting (HTTP :8080) ·
WebService (ASMX, generic CSLA portal) · EnterpriseServices
```

### Notable characteristics

**Persistence.** No ORM. Business objects call `New SQLCommand("NamedKey")` and the SQL text is
looked up in `SqlDepositories/MySQL_Depository.sqld` / `SQLite_Depository.sqld` (XML DataSet
serializations despite the extension). `DataPortal_Fetch` bodies then read result columns **by
ordinal index** (`dr.Item(7)`), which couples the code tightly to column order.

**Schema.** 68 tables, ~896 fields, InnoDB, `utf8mb4`. Single `ID` primary keys. **No declared
foreign keys** — relationships are documented in prose `Description` attributes in the gauge XML
and enforced only in application code. Table and column names are Lithuanian (`bz`/`bzdata` =
journal header/lines, `saskaitupl` = chart of accounts, `imone` = company, `asmenys` = persons).

**Schema migration.** A home-grown DDL-diff engine compares the live database against
`DatabaseStructureGauge.xml` and emits `TableMissing`/`FieldMissing`/`IndexMissing` corrections
with a self-repair path.

**Multi-tenancy.** One physical database per company, selected per-session via a thread-scoped
identity (`ChangedDatabase`, an `IDisposable` that swaps and restores the active database). A
single separate security database holds users and roles across all companies.

**Authorization.** 117 roles named `<BusinessObjectType><Level>` (e.g. `Documents.InvoiceMade3`);
the level is the trailing digit 1–3 and access is granted when the user's level ≥ the required
level. Enforced in business objects via CSLA `CanGetObject`/`CanAddObject`/`CanEditObject`, and
optionally mirrored to MySQL `GRANT`s.

**Passwords.** Stored as **unsalted SHA-256** and compared by equality inside stored procedures.
This must not be carried forward (see §6, RISK-9).

**Reporting.** Split in two: `ActiveReports/` (57k lines of CSLA read-only objects that *compute*
report and declaration data) and 68 `.rdlc` layouts rendered by `Microsoft.Reporting.WinForms.
LocalReport` to screen/printer/PDF/TIFF, glued together by a 6,701-line `PrintingMethods.vb`
type-dispatch. A second, separate engine (My-FyiReporting `Rdl*.dll`) serves user-defined reports.

**Localization.** One `Resources.resx` with 5,220 entries, referenced 2,397 times — and crucially
it holds **both** UI captions and business-layer exception/validation messages. There are no
per-culture satellite resources: the app is single-language (Lithuanian values under English
keys). Identifiers and doc-comments, however, are English.

**Temporal integrity.** An `IChronologicValidator` hierarchy (`Simple`/`Complex`, ~1,150 lines)
is threaded through nearly every document and operation to prevent editing financial data in
locked or closed periods. This is a genuine cross-cutting invariant, not incidental plumbing.

---

## 4. Target architecture

The recommendation is a conventional layered Flask service with a React SPA, deliberately
unexciting so that the novelty budget is spent on the accounting domain rather than on
infrastructure.

```
React 18 + TypeScript (Vite)
  AG Grid (editable grids)  ·  react-hook-form + Zod  ·  TanStack Query
  react-i18next (5,220 keys)                    │ REST/JSON + OpenAPI
─────────────────────────────────────────────────────────────────────
Flask application factory
  Blueprints per domain (ledger, documents, goods, assets, payroll,
    reports, filings, admin)                    │
  Marshmallow/Pydantic schemas · JWT auth · RBAC decorator layer
─────────────────────────────────────────────────────────────────────
Domain/service layer  ← where the accounting logic lives
  Posting engine · validation rules · chronology guard · tax engines
  Framework-free, dependency-injected, unit-testable in isolation
─────────────────────────────────────────────────────────────────────
Repository layer — SQLAlchemy 2.x (ORM for CRUD, Core for reporting SQL)
Alembic migrations · Celery + Redis for long jobs (SAF-T, closing, reports)
─────────────────────────────────────────────────────────────────────
MySQL 8 (retain schema initially; see DEC-3)
```

### Architectural decisions to take before coding

These are the choices that will be expensive to reverse. Each is presented with a
recommendation, but each is a decision for the product owner, not for the implementing team.

**DEC-1 — Keep the CSLA object model, or move to a service/repository split?**
*Recommendation: service/repository split.* CSLA's active-record-with-embedded-persistence style
is what makes the current code hard to test. Separating pure domain services from SQLAlchemy
repositories is what makes the differential-testing harness in §8 possible at all. Cost: the
mapping from old class to new code is no longer 1:1, so reviewers cannot diff side by side.

**DEC-2 — One database per company, or a tenant column?**
*Recommendation: keep one database per company for the first release.* It preserves the existing
isolation guarantee, allows per-company restore, and avoids a data-migration risk on top of a
rewrite risk. Revisit once the rewrite is stable. Cost: connection-pool management across many
databases, and cross-company reporting stays awkward.

**DEC-3 — Keep the Lithuanian schema, or rename to English?**
*Recommendation: keep it, unchanged, for the first release.* Renaming `bz`/`saskaitupl`/`asmenys`
during a rewrite means the parallel-run comparison in §8 has to reconcile two schemas as well as
two implementations, which roughly doubles the cost of the one control that de-risks everything
else. Map ugly names to clean names at the ORM layer instead. Rename in a later, mechanical,
separately-verified step. Cost: developers live with opaque table names for a year or more.

**DEC-4 — Drop SQLite support?**
*Recommendation: drop it.* It is already second-class (`SQLServerTypeUnsafeObjects.txt`
enumerates MySQL-only code paths), and maintaining a second dialect costs a parallel query set
for the entire rewrite. If offline single-user operation is a real product requirement rather
than a historical artifact, that is a significant scope addition and must be funded explicitly.

**DEC-5 — Reuse the 770 existing SQL statements?**
*Recommendation: reuse them as reference, not as code.* They encode real, hard-won query logic
and should be read closely, but they must be re-parameterized and the ordinal-index coupling
removed. Treat the depositories as the authoritative inventory of what the data layer must do.

**DEC-6 — Replace the RDLC reporting stack with what?**
*Recommendation: HTML templates rendered to PDF via WeasyPrint*, with `xlsxwriter` for Excel
export. No Python equivalent of RDLC exists; all 68 layouts are rebuilt regardless of choice, so
choose the option with the best authoring ergonomics and browser-preview story.

**DEC-7 — Does the desktop client stay alive during the transition?**
This is a *product* decision with a large engineering consequence. If both clients must run
against the same database concurrently, the new system must preserve the old system's exact
write semantics — including the chronology guard and the `bz`/`bzdata` posting shape — which
constrains DEC-1 and DEC-3 severely. If instead companies are cut over one at a time with a hard
switch, the new implementation has far more freedom. *Recommendation: hard per-company cutover,
with the old client available read-only for a grace period.*

---

## 5. Domain mapping and dependency order

Dependencies flow downward; nothing may be built before what it depends on.

| # | Workstream | Source (hand-written LOC) | Depends on |
| --- | --- | --- | --- |
| 0 | Platform: app factory, auth, RBAC, tenancy, migrations, CI, test harness | `AccDataAccessLayer` (16k) | — |
| 1 | Reference data: chart of accounts, persons, lookup lists, company settings, tax rates | `HelperLists` (13k), `Settings` (5k), part of `General` | 0 |
| 2 | **Ledger core**: journal entries, book entries, posting engine, templates, closing, opening balances | `General` (17k), `BookEntry*.vb` | 1 |
| 3 | Documents: invoices, bank, till, advance reports, offsets, VAT operations | `Documents` (65.7k) | 2 |
| 4 | Goods/inventory incl. FIFO/LIFO consignments | `Goods` (38.2k) | 2, 3 |
| 5 | Long-term assets and depreciation | `Assets` (30k) | 2 |
| 6 | Payroll | `Workers` (19.7k) | 2, 1 |
| 7 | Reporting: computation objects + 68 layouts + render pipeline | `ActiveReports` (57.2k), `PrintingMethods.vb` (6.7k) | 2–6 |
| 8 | Statutory filing: SAF-T 2.0/2.01, i.SAF, 24 FFData forms | `ActiveReports/Declarations` (~15k) | 2–6 |
| 9 | React front end: 129 screens, editable grids, i18n | `AccDataBindingsWinForms` (47.7k), `AccControlsWinForms` (12.9k) | 1–8 (incrementally) |
| 10 | Admin: users, 117 roles, backup/restore, plugin & invoice-adapter surface | `Apskaita3` (5.5k), `Extensibility`, `InvoiceInfo` (3.1k) | 0 |
| 11 | Data migration and parallel-run reconciliation | — | 2–8 |

### The posting engine deserves special attention

Double entry is modelled cleanly: `JournalEntry` holds a `DebetList` and a `CreditList`, both of
`BookEntry`. Documents do **not** write to the ledger directly — each item or operation object
implements `GetBookEntryInternalList(...)` returning its own debit/credit lines, the parent
aggregates and nets them, and the result is loaded into a `JournalEntry`, which is the single
choke-point that writes `bz`/`bzdata`.

This is a good design and should be preserved verbatim in concept: a `PostingRule` protocol per
document type, an aggregation step, and one `JournalEntry` writer. But note that
`BookEntryInternalList` is referenced in **64 files** — the posting rules themselves are
distributed across essentially every document, goods and asset operation. Extracting and
cataloguing all `GetBookEntryInternalList` implementations is a discrete, high-value task that
should happen early (it is effectively the specification for workstreams 3–5) and is a
prerequisite for the reconciliation harness.

---

## 6. Risk register

Ordered by expected cost of getting it wrong.

**RISK-1 — Zero tests, zero CI, and legally consequential arithmetic. (Critical)**
There is no regression safety net of any kind, and the behaviour to be preserved includes tax
computations. Nothing else on this list can be mitigated without first solving this one.
*Mitigation:* the differential-testing harness in §8, built in Phase 0, before domain work.

**RISK-2 — Payroll is year-versioned Lithuanian tax law. (Critical)**
`Workers/WageItem.vb` (2,346 lines) computes GPM, SODRA employee/employer and the NPD/PNPD
allowance, with the law branching by year in code (e.g. `If parentYear < 2009 Then …`). Every
historical branch must be preserved to recompute prior periods. A single year-boundary or
allowance-formula error changes people's net pay.
*Mitigation:* extract every historical branch into a dated rate/rule table; property-based tests
comparing against the old engine across a matrix of years × gross amounts × allowance settings.

**RISK-3 — Reporting stack has no like-for-like replacement. (High)**
68 RDLC layouts, a 6,701-line object→report mapping layer, and a Microsoft render pipeline, none
of which has a Python equivalent. All of it is rebuilt from scratch.
*Mitigation:* treat as its own workstream; pick the stack (DEC-6) in Phase 0 and prove it end to
end on two hard reports (an invoice and the balance sheet) before committing.

**RISK-4 — SAF-T / i.SAF fidelity. (High)**
~15k lines of schema-bound XML generation, two SAF-T versions maintained in parallel, validated
against checked-in XSDs. Rejected filings are a visible, regulator-facing failure.
*Mitigation:* this is the *best-specified* risk on the list — the XSDs are the contract. Generate
with `lxml`, validate against the same XSDs in CI, and byte-compare output against the old system
for a corpus of real historical periods.

**RISK-5 — Editable grid UX parity. (High)**
The desktop client relies on ObjectListView grids with in-cell combo editors, column aggregates
and keyboard-driven entry. Accountants enter data fast, by keyboard, all day. A web grid that is
merely functional will be experienced as a serious regression regardless of correctness.
*Mitigation:* prototype the hardest grid (invoice line entry) in AG Grid with real users in
Phase 0; treat keyboard parity as an acceptance criterion, not a polish item.

**RISK-6 — Business rules are distributed, not centralized. (High)**
Posting logic lives in 64 files' worth of `GetBookEntryInternalList`; validation lives in ~17
shared delegates driven by ~37 custom metadata attributes. There is no single place to read "the
rules".
*Mitigation:* the extraction/cataloguing task in §5, done before workstreams 3–5 start.

**RISK-7 — VAT rules live partly in customer data, not code. (Medium-High)**
`VatDeclarationSchema` is a configurable mapping from invoice items to declaration boxes, stored
per company. Migrating code without faithfully migrating and re-validating this configuration
produces silently wrong VAT returns.
*Mitigation:* treat VAT schemas as migrated data with their own reconciliation report.

**RISK-8 — Chronology/period-lock invariant. (Medium-High)**
The `IChronologicValidator` guard is threaded through nearly every operation. If it is
reimplemented as scattered checks rather than a single enforced invariant, gaps will appear only
as corrupted historical periods, long after release.
*Mitigation:* implement once, at the service boundary, and test it adversarially.

**RISK-9 — Inherited security weaknesses must not be carried forward. (Medium-High)**
Unsalted SHA-256 passwords compared by equality in stored procedures; SQL built by string
concatenation in the security/admin paths; a `**`-prefixed token-substitution mechanism that
interpolates database and identity names directly into SQL text. These are pre-existing
characteristics of the current system, noted here because a rewrite is the opportunity — and the
obligation — not to reproduce them.
*Mitigation:* Argon2id or bcrypt with per-user salts and a forced credential reset at cutover;
parameterized queries with no exceptions; identifier allow-listing wherever a table or database
name must be interpolated.

**RISK-10 — Ordinal-index result reading. (Medium)**
`DataPortal_Fetch` bodies read columns by position. Any misreading of column order while porting
a query silently swaps two values of the same type — the kind of defect that passes review and
surfaces as wrong money.
*Mitigation:* port to named-column access; never transcribe ordinals.

**RISK-11 — Desktop-only integrations. (Medium)**
MAPI email, Excel/EPPlus interop, the auto-updater, print-spooler access and offline SQLite
operation have no browser equivalent. Each needs a product decision, not just an engineering one.

**RISK-12 — Knowledge concentration. (Medium)**
The domain is Lithuanian statutory accounting; the schema is in Lithuanian; there is no
specification other than the code and a Lithuanian user manual (`Documentation/`). The project
requires continuous access to a qualified Lithuanian accountant as a domain authority. Without
one, the team cannot distinguish a bug from a rule. *This is a staffing precondition, not a
mitigation.*

---

## 7. Phasing and effort

### Assumptions behind the numbers

These estimates assume: a team of 6–8 engineers plus a product owner and a dedicated accounting
domain expert; that the old code is the only specification and must be read to be understood;
that Python/TypeScript expresses equivalent logic in roughly 40–50% of the VB.NET line count; and
that every domain workstream includes building its own reconciliation tests. They exclude
infrastructure/hosting, training, support, and any new features. They are planning-grade ranges,
not commitments — the honest confidence interval on a rewrite of this shape is wide, and the
Documents and front-end numbers are the least certain.

| Phase | Workstream | Person-months |
| --- | --- | --- |
| **0** | Platform foundation, CI, auth/RBAC, tenancy, Alembic baseline | 6–9 |
| **0** | **Differential-testing harness + parallel-run capability** | 8–12 |
| **0** | Spikes: reporting stack (DEC-6), AG Grid parity (RISK-5), posting-rule extraction | 4–6 |
| **1** | Data layer: 68 tables modelled, 770 queries triaged | 8–12 |
| **1** | Reference data + settings + tax rates | 5–7 |
| **2** | **Ledger core**: posting engine, journal, closing, balances | 10–14 |
| **3** | Documents (invoices, bank, till, advance reports, offsets, VAT) | 24–36 |
| **4** | Goods/inventory incl. FIFO/LIFO consignments | 14–20 |
| **4** | Long-term assets and depreciation | 10–14 |
| **5** | Payroll | 14–20 |
| **6** | Reporting: 68 layouts + computation objects + render pipeline | 20–30 |
| **6** | Statutory filing: SAF-T ×2, i.SAF, 24 FFData forms | 12–18 |
| **7** | React front end: 129 screens, grids, i18n (5,220 keys) | 30–45 |
| **7** | Admin: users, 117 roles, backup, plugin/adapter surface | 8–12 |
| **8** | Data migration + reconciliation runs | 8–12 |
| **8** | Hardening, UAT, performance, cutover | 10–15 |
| | **Total** | **175–260** |

**≈ 15–22 person-years; ≈ 2–3 calendar years with a team of eight**, allowing for ramp-up,
sequencing constraints and the fact that phases 3–5 parallelize well but phase 2 does not.

### Recommended sequencing

Phase 0 is non-negotiable and must complete before domain work begins: without the harness there
is no way to know whether any subsequent phase is correct. Phase 2 (ledger core) is the critical
path — everything else posts through it, and it cannot be parallelized away. Phases 3, 4 and 5
can then run concurrently on separate teams. Phase 7 (front end) should *not* be deferred to the
end despite its position in the table; it should track each domain as that domain lands, so that
the domain expert can exercise real screens against real data continuously.

### A cheaper alternative worth considering

If the driver for this work is "the technology is obsolete" rather than "the product must be on
the web", note that a **.NET modernization** — porting to modern .NET, replacing CSLA
incrementally, keeping the schema, the reports and the statutory code — would likely cost a
third to a half as much and carries far less statutory risk, because the tax and filing logic
would be *moved* rather than *reinterpreted*. That path forgoes the web UI. It is worth pricing
explicitly before committing to the full rewrite, and the choice should be made on the actual
business driver.

---

## 8. Verification strategy (the critical path)

Because there are no existing tests and the output is legally consequential, correctness cannot
be established by writing unit tests against the new code alone — that only proves the new system
matches the new team's understanding. It must be established *differentially*, against the
current system's actual behaviour.

**1. Golden-master corpus.** Take anonymized production databases from several real companies
across several fiscal years. Run the existing application to produce, for each: full trial
balance, general ledger, every report, every declaration file, and every payroll run. This corpus
is the specification. Capturing it requires the old system running — so it must happen early,
while that expertise and environment are still available.

**2. Reconciliation harness.** For each corpus database, run the new system over the same inputs
and compare: ledger postings line by line (account, person, amount, sign, date), report totals,
and generated XML/FFData files byte-for-byte after normalization. Any divergence fails the build.
This harness is Phase 0 work and is the highest-value artifact of the entire project.

**3. Property-based tests for the tax engines.** Payroll and VAT should additionally be tested
across generated matrices (year × gross × allowances × rates; VAT rate × traded type × schema)
comparing new against old, rather than against a handful of hand-picked examples.

**4. Parallel run.** Before any company is cut over, run both systems on live data for at least
one full reporting cycle — ideally one that includes a VAT return, a payroll month and a period
close — and reconcile daily.

**5. Cutover.** Per company, not big-bang, with the old client available read-only for a grace
period and a tested rollback path.

Any divergence found in steps 2–4 must be resolved by *understanding* it, never by adjusting the
expectation to match the new output. Where the old system turns out to be wrong, that is a
product decision to be recorded explicitly — not a test to be relaxed.

---

## 9. What can be reused

| Asset | Reuse | Notes |
| --- | --- | --- |
| `DatabaseStructureGauge.xml` | **High** | 68 tables with descriptions and documented relationships; can seed the Alembic baseline. |
| `*.sqld` (770 queries) | **High, as reference** | Complete inventory of the data layer's behaviour; re-parameterize, drop ordinal access (DEC-5). |
| `RoleDatabaseAccessGauge.xml` | **High** | 117 roles with Lithuanian display names and table-access lists; maps to an RBAC seed. |
| SAF-T / i.SAF XSDs | **High** | The filing contract, directly usable for generation and CI validation. |
| `Resources.resx` (5,220 strings) | **High** | Mechanical extraction to i18n JSON; audit for the hardcoded Lithuanian strings that remain inline. |
| `.mxfd` / `.ffdata` templates | **High** | 24 government e-form templates, reusable as-is. |
| Posting logic (`GetBookEntryInternalList`) | **Medium, as spec** | Clean design, but distributed across 64 files; must be catalogued first. |
| Validation rules + attributes | **Medium, as spec** | ~17 delegates + ~37 metadata attributes translate well to declarative Python validators. |
| Statutory formulas (payroll, FIFO/LIFO, VAT) | **Medium, as spec** | Must be re-expressed and differentially tested; highest risk. |
| CSLA business objects | **None** | Hard runtime dependency on CSLA 2.1.4; no Python equivalent. |
| WinForms screens | **None, as spec only** | 129 screens define required fields and workflows. |
| `.rdlc` layouts | **None, as spec only** | 68 layouts define required content; all rebuilt (DEC-6). |
| CSLA data portal / Remoting / ASMX | **None** | Replaced by the REST API. |
| Schema-gauge diff engine | **None** | Replaced by Alembic. |
| Password storage / auth SPs | **None — must not be reused** | See RISK-9. |

---

## 10. Recommended next steps

1. **Decide the actual driver** (web delivery vs. de-obsolescence) and price the .NET
   modernization alternative in §7 against the full rewrite. This decision governs everything
   else and should not be skipped.
2. **Secure the domain expert** (RISK-12). The project should not start without one.
3. **Take the decisions in §4** (DEC-1 … DEC-7), particularly DEC-7, which constrains the others.
4. **Capture the golden-master corpus now**, while the current system and the knowledge to run it
   are readily available.
5. **Fund Phase 0 alone** — harness, platform, and the three spikes — and re-estimate the
   remainder at its conclusion. The Phase 0 spikes exist precisely to shrink the wide confidence
   interval on phases 3, 6 and 7 before the large money is committed.

---

## Appendix — findings noted but not acted on

Observations made during this assessment that concern the *existing* system. They are recorded
for completeness; none were changed as part of this work.

- **Unsalted SHA-256 passwords** compared by equality in stored procedures
  (`MySQL_accsecurity.sql`; hashing at `User.vb:593`, `UserProfile.vb:284`).
- **String-concatenated SQL** in security and admin paths (`MySqlCommandManager.vb:264–268, 469`;
  `MySqlGenerator.vb:771`; `SQLiteCommandManager.vb:376, 579`). The interpolated values are
  hashes and system-derived names rather than raw user input, but the pattern is present.
- **`**`-token substitution** interpolates database/identity names directly into SQL text
  (`SQLParam.vb:44–48`; `MySqlCommandManager.vb:457, 728`).
- **No declared foreign keys** anywhere in the 68-table schema; referential integrity is
  application-enforced only.
- **Incomplete SQLite abstraction** — `Info/SQLServerTypeUnsafeObjects.txt` catalogues known
  MySQL-only code paths that the SQLite build silently does not support.
- **Two SAF-T versions maintained in parallel** (2.0 and 2.01, ~7.5k lines each of generated
  binding code), indicating ongoing regulatory format churn that the rewrite will inherit.
- **`ExternalReferencedLibraries/Csla.dll` is a locally modified build** of CSLA (per the
  accompanying attribution notes), so upstream CSLA behaviour is not an exact reference.
