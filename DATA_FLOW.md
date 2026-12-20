# CenterManager Data Flow Reference

> Baseline: source commit `b10c5857d0979d1d7eb979c30fad091c314c4199`. Diagrams describe intended/observed architecture at a stable level; inspect the current implementation before relying on exact method names or ordering.

## 1. Application composition and startup

```mermaid
flowchart TD
  A[run.py] --> B[Qt application and app.py]
  B --> C[Paths, config, logging, single-instance]
  C --> D[Platform bootstrap]
  D --> E[Resolve DB Git repository and configured branch]
  E --> F[Authenticate and verify remote MAIN]
  F --> G[Protect prior local artifacts]
  G --> H[Materialize accepted runtime DB]
  H --> I[SQLCipher and schema verification]
  I --> J[Migration / compatibility gate]
  J --> K[Login and user context]
  K --> L[Compose services and workspaces]
```

**Important:** source-code branch and private database Git branch are independent. Configured authoritative-sync failure must not silently become stale local READ/WRITE. Explicit verified offline READ is a separate guarded path. Review notices do not become startup gates; integrity and security checks remain independent.

## 2. Read path

```mermaid
sequenceDiagram
  actor U as User
  participant UI as Workspace UI
  participant S as Application Service
  participant RP as RepositoryProvider
  participant R as Repository
  participant DB as SQLAlchemy Session / DB
  U->>UI: Search / open / filter
  UI->>S: Read request + criteria
  S->>RP: Resolve repository boundary
  RP->>R: Query operation
  R->>DB: Query
  DB-->>R: ORM rows / aggregates
  R-->>S: Domain/read data
  S-->>UI: DTO / projection
  UI-->>U: Render results
```

- Query filtering, paging, sorting and complete totals belong in repository/service read contracts.
- UI should not loop over a partial page to calculate authoritative totals.
- Events can trigger refresh after a write, but the database/read service remains the source for the projection.

## 3. Write path and transaction boundary

```mermaid
sequenceDiagram
  actor U as User
  participant UI as UI
  participant P as Platform authority
  participant S as Service
  participant R as Repository
  participant DB as Session / DB
  participant E as Event / Projection
  U->>UI: Save command
  UI->>P: Confirm WRITE session state
  UI->>S: Command + user context
  S->>S: Capability + domain-state validation
  S->>P: Verify mutation authority as required
  S->>DB: Begin/use caller-owned transaction
  S->>R: Add/update/query
  R->>DB: Flush / persistence
  S->>DB: Commit at use-case boundary
  S->>E: Publish best-effort refresh event
  E-->>UI: Refresh projection
```

- WRITE ownership is necessary but not sufficient. Every mutation still checks capability and domain-state validity.
- Repositories participate in the caller-owned Session/transaction; they should not independently commit.
- A failed post-commit UI refresh/event must not be misreported as a rolled-back business transaction.
- Idempotency is required for selected financial commands to prevent duplicate postings on retry.

## 4. Tuition and finance data flow

```mermaid
flowchart TD
  C[Class course contract] --> EN[Enrollment snapshot]
  EN --> S[Eligible teaching Sessions]
  A[Attendance] --> P[Versioned attendance/billing policy]
  S --> P
  EN --> P
  P --> T[TuitionAccrualService]
  T --> O[Tuition obligation / Outstanding projection]
  O --> F[Finance settlement and reporting]
  F --> L[Accounting transactions / ledger]
```

**Boundary:** Enrollment snapshots and billable sessions define tuition obligation. FinancePeriod groups accounting/settlement activity; it does not set tuition price or accrual cadence. Payment posting is an accounting event and must not reprice tuition.

## 5. Git data synchronization and runtime lifecycle

```mermaid
flowchart TD
  MAIN[Remote database Git MAIN] --> V[Authenticate repository identity + verify OID/artifacts]
  V --> P[Preserve old runtime DB/WAL/attachments]
  P --> M[Materialize one accepted runtime DB]
  M --> Q[SQLCipher + schema verification]
  Q --> R[READ runtime]
  R --> W[Request exclusive remote WRITE lease]
  W --> X{Lease + base OID + permission valid?}
  X -- No --> R
  X -- Yes --> Y[WRITE edit session]
  Y --> Z[Service transactions]
  Z --> C[Finish / quiesce / capture evidence]
  C --> CAS[Git compare-and-swap publication]
  CAS --> A{Remote commit verified?}
  A -- No --> HOLD[Preserve evidence; report uncertain/failure]
  A -- Yes --> MAIN2[New accepted MAIN OID]
  MAIN2 --> R2[Other clients refresh in READ]
```

- No free-form multi-writer database merge.
- Do not push arbitrary DB state outside the established collaboration/CAS flow.
- Recovery evidence is advisory and manually reviewed; it is not auto-replayed or published.
- A Recovery log failure is a diagnostic/evidence-completeness issue, not an independent WRITE veto. Git identity, OID, lease, SQLCipher/schema and data-preservation checks remain authoritative.

## 6. Attachment and export flow

- Attachment metadata is persisted in the database while file bytes are managed through the configured runtime/document storage lifecycle. Confirm exact service and path policy before changing file handling.
- Do not assume a DB transaction alone makes a file operation atomic. Check orphan cleanup, rollback compensation, backup inclusion, access control and long-path behavior.
- PDF/Excel exports are generated from authorized service/read data; they must use complete query scope and protect personal data.

## 7. Failure handling principles

| Failure point | Correct response |
|---|---|
| Git remote identity/OID cannot be verified | Do not accept stale runtime as authoritative; preserve artifacts and fail safe |
| SQLCipher key or schema verification fails | Do not open an untrusted DB for normal mutation |
| WRITE lease is unknown/expired/lost | Do not grant/continue mutation on a guess |
| Capability denied | Reject at service boundary even if UI exposed a control |
| DB transaction fails | Roll back according to transaction owner; report no business success |
| Event/refresh fails after commit | Preserve committed result; report refresh/diagnostic issue separately |
| Recovery capture/log fails | Surface evidence warning; do not silently claim capture success or use Recovery status as independent admission veto |
| Git publication is uncertain | Preserve evidence; do not claim published success or auto-replay |

## 8. Trace a feature end to end

For any feature, write down:
1. UI entry point and user command.
2. Owning service method and input/output DTO.
3. Permission/capability guard.
4. WRITE authority requirement.
5. Repository method(s), Session and transaction owner.
6. Model and migration impact.
7. Events/projections refreshed.
8. Tests for success, validation, permission, transaction and failure.
