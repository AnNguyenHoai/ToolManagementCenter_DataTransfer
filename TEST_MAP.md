# CenterManager Test Map & Regression Strategy

> Baseline: source snapshot `b10c5857d0979d1d7eb979c30fad091c314c4199`. This map describes how to navigate and select tests; it is not a statement that all tests pass at current HEAD or on every Windows deployment.

## 1. Test stack and execution

- pytest is the primary runner.
- pytest-qt supports Qt/UI behavior; pytest-timeout bounds slow/hanging tests.
- CI reference: `.github/workflows/pytest-suite.yml`, Windows runner, Python 3.10, sharding/JUnit/timeout.
- Run from `CenterManager/`:

```bash
python -m pytest tests/test_<target>.py -q
python -m pytest
```

For headless UI tests on Windows:

```bat
set QT_QPA_PLATFORM=offscreen
python -m pytest
```

Inspect the exact workflow run and target commit before describing a change as CI-verified. A historical test count is not evidence of current green status.

## 2. Test layers

| Layer | What it should prove | Typical target |
|---|---|---|
| Unit | Pure policy, validation, arithmetic, state transition and DTO mapping | Domain policy and service tests |
| Service | Use-case orchestration, permissions, transaction behavior, idempotency | `services/*` tests |
| Repository / DB integration | Query filters, complete totals, uniqueness, relationships, migration compatibility | Repository tests with isolated DB |
| Platform integration | Git identity/OID, runtime materialization, SQLCipher, WRITE lease/CAS, recovery | `platform/`, `database/` tests |
| UI / Qt | Navigation, rendering, filters, dialogs, enabled/disabled states and signal wiring | pytest-qt tests |
| Architecture | Dependency direction, no forbidden UI→DB coupling, provider/transaction contracts | Architecture guard tests |
| Windows acceptance | Real packaged EXE, filesystem, DPAPI, SQLCipher, locks, long paths, network and Git | UAT/release evidence |

## 3. Domain-to-test selection

### Student
Cover:
- Active default filters and explicit All/Archived behavior.
- Search, sorting, pagination and count scope consistency.
- Archive/restore without losing historical enrollment, attendance or financial inclusion.
- Student/Parent relationship and permission boundaries.

### Class / Enrollment / Session / Attendance
Cover:
- Course contract validation and Decimal unit fee.
- Enrollment snapshot immutability when Class price/discount changes.
- Active canonical enrollment count and duplicate reconciliation.
- Session-range eligibility boundaries and withdrawal/transfer/freeze lifecycle.
- Attendance status and session status interaction with billability.
- Attendance writes against ineligible enrollment or non-writable session.

### Tuition
Cover:
- Billable-session policy for each attendance/session status combination.
- Enrollment snapshot, discount and policy-version usage.
- Accrual idempotency and duplicate session handling.
- Prepaid credit and outstanding balance arithmetic.
- Archived students and historical enrollments.
- Missing legacy snapshots must not be backfilled from current Class price without an explicit migration rule.

### Finance
Cover:
- Full-scope totals beyond visible page/pagination.
- Income/expense posting, idempotency and rollback.
- FinancePeriod boundaries and settlement.
- Tuition-to-finance separation (period does not define tuition price/accrual).
- Attachment lifecycle and audit provenance.
- Historical rows with unresolved attribution remain unchanged absent reconciliation approval.

### Security / permissions
Cover:
- Capability allow/deny at service boundary.
- Role changes and permission revocation.
- READ user cannot mutate even if UI control is invoked directly.
- WRITE holder without domain capability is still denied.
- Sensitive values are redacted from logs and exports.

### Platform / collaboration / recovery
Cover:
- Correct remote identity, branch and MAIN OID.
- Startup materialization and preservation of old DB/WAL/SHM/attachments.
- SQLCipher key failure, physical schema mismatch and Alembic gate.
- Exclusive lease, heartbeat, lease expiry and ambiguous timeout.
- Git CAS success, base-OID drift and uncertain publication.
- Recovery capture/log failure is advisory and not an independent admission veto.
- Reviewed vs deferred notice semantics; no automatic replay/publish.
- Long Windows paths and Vietnamese filenames, including the MAX_PATH recovery capture handling present in the baseline commit.

## 4. Minimum regression matrix for a write feature

| Scenario | Expected assertion |
|---|---|
| Valid user + capability + WRITE + valid domain state | Mutation committed exactly once |
| Missing capability | Denied at service boundary |
| READ / no verified lease | No business mutation |
| Lease owner changed or base OID drift | Reject or safely stop; no unverified publication |
| Invalid domain lifecycle | Reject without partial mutation |
| DB exception before commit | Roll back; no success response |
| Event/UI refresh exception after commit | Committed business state remains committed; refresh failure is separate |
| Retry with same idempotency key | No duplicate financial/business posting |
| Recovery capture fails | Explicit evidence warning; do not silently claim capture |
| Historical record involved | No silent repricing, deletion or guessed reassignment |

## 5. Migration and database regression

Every schema change should include:
1. Forward Alembic revision with explicit upgrade/downgrade behavior (where safe).
2. Fresh DB creation test and upgrade-from-supported-head test.
3. Index, uniqueness, FK, nullability and default verification.
4. SQLCipher/physical schema acceptance considerations.
5. Backup and interrupted migration/preservation plan.
6. Compatibility review against packaged EXE and existing encrypted runtime DB.
7. Regression test for historical data semantics.

Do not edit an old migration to repair a deployed schema. Add a forward migration and document any intentionally irreversible transformation.

## 6. Architecture and boundary regression

For service/repository changes, check:
- Services use RepositoryProvider/established injection boundary.
- Repositories do not unexpectedly own commits.
- No UI imports SQLAlchemy Session or performs raw SQL.
- No service owns Git synchronization or lease internals.
- DTOs remain read/service contracts, not shadow persistence.
- Cross-workspace refresh is event/read-model driven, not direct widget-to-widget coupling.

## 7. Release / Windows UAT checklist

- [ ] Build identity and source SHA recorded.
- [ ] Runtime paths resolve correctly in installed/portable mode.
- [ ] DPAPI/provisioning and SQLCipher open the intended DB.
- [ ] Git remote identity, branch and MAIN OID verified.
- [ ] Backup/preservation handles long paths, Vietnamese names, WAL/SHM and locked files.
- [ ] READ and exclusive WRITE workflows verified on at least two clients where applicable.
- [ ] Finish Editing verifies remote commit before success.
- [ ] Recovery notice reviewed/deferred without changing business data or blocking valid operations.
- [ ] Migration starts from the supported deployed schema and reaches expected Alembic head.
- [ ] Student, Class/Attendance, Tuition, Finance, permissions and exports smoke-tested.
- [ ] CI run and packaged EXE SHA attached to release evidence.

## 8. Agent report format

When handing back a change, report:
- Requirement/workflow IDs affected.
- Files changed and owning layer.
- Tests added/updated and exact commands.
- CI run/commit SHA (or state not run).
- Migration/data compatibility impact.
- Permission and WRITE checks.
- Known gaps and Windows UAT still required.
