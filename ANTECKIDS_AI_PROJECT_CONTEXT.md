# ANTECHKIDS CENTERMANAGER — TECHNICAL ARCHITECTURE & AI HANDOFF

> **Source of truth snapshot:** `AnNguyenHoai/Antechkid_Management` @ `b10c5857d0979d1d7eb979c30fad091c314c4199`  
> **Source commit:** 2026-11-15 08:48 UTC — `Fix bug report`.  
> **Target:** AI coding agents / software architects continuing development without rescanning the entire source tree.  
> **Scope:** implementation + approved architecture/domain contracts visible at the specified commit. This document is a navigation and context index, not a replacement for canonical specifications, GitHub Issues, tests or source code.

## 0. AI Handoff Rules — Read Before Coding

### 0.1 Mandatory reading order
1. Root `AGENTS.md` — standing engineering rules.
2. `CenterManager/docs/CENTERMANAGER_REQUIREMENTS.md` and `CENTERMANAGER_BUSINESS_WORKFLOWS.md` — mandatory paired product/workflow contract indexes.
3. Relevant approved domain specification and amendments (especially Finance, Tuition, Collaboration, Recovery).
4. Assigned GitHub Issue including all newer comments, acceptance criteria, non-goals and required base SHA.
5. Current source, migrations and tests linked to the affected behavior.

### 0.2 Source-of-truth precedence
1. Explicit human instruction for current task.
2. Newer approved domain amendment.
3. Approved domain specification.
4. Assigned Issue / accepted clarification.
5. Architecture contract and repository conventions.
6. Existing tests and implementation.

If sources conflict, report the conflict and impact. Do not invent business rules or silently change history.

### 0.3 Non-negotiable implementation rules
- UI → Service → Repository Provider/Repository → ORM/DB. UI must not own business rules or SQLAlchemy persistence.
- Services own use-case orchestration, validation, authorization and transaction policy. Repositories own query/persistence mechanics.
- Use the established repository-provider boundary where applicable; do not introduce concrete repository coupling without an approved reason.
- WRITE collaboration authority is necessary but not sufficient: every mutation also needs capability authorization and domain-state validation.
- Do not let business services call Git or implement synchronization/edit-session logic.
- No silent historical financial repricing, reassignment, deletion or guessed attribution.
- Schema changes require forward Alembic migration, backup/recovery consideration, tests and compatibility review.
- Never implement feature work directly on `main_repos`; create the Issue-specified branch from its exact base SHA.
- Preserve existing architecture gates and tests. Avoid broad package refactors or opportunistic cleanup.
- Do not log passwords, tokens, DB keys, unredacted remotes or sensitive child/parent data.

## 1. Product Purpose & Business Context

- **Product:** AnTechKids CenterManager — Windows desktop application for day-to-day operation of an education/technology learning center.
- **Primary goals:** centralize student/family records, course/class operations, teaching sessions and attendance, teacher/employee management, tuition and accounting, reports, user administration and protected multi-user data workflows.
- **Actors:** Administrator, Manager, Reception, Finance, Teacher and other configurable users/roles. Role names are examples; actual access is defined by persisted capabilities/permissions, not assumptions based on job title.
- **Runtime model:** desktop application, not a conventional REST backend. Workspaces invoke Python application services directly.
- **Product architecture:** Home/Application Shell + Student, Class/Teaching, Teacher/Employee, Finance and Administration workspaces. Reports/analytics are projections or dedicated read surfaces as requirements dictate.
- **Domain ownership:** Student owns student identity/history; Teaching owns Class/Enrollment/Session/Attendance; Employee/Teacher owns workforce lifecycle and assignments; Finance owns accounting and settlement; Administration owns system/user/role/configuration administration. Shared Platform owns runtime, authentication context, collaboration, synchronization, events, recovery and deployment.
- **Important product distinction:** this source snapshot describes the course-based CenterManager product. Do not import monthly-tuition assumptions from another product/repository.

## 2. Technology Stack & Runtime

### 2.1 Dependencies
- Python **3.10** is the documented CI baseline; keep new code compatible.
- PySide6 >= 6.5 — desktop UI / Qt event loop.
- SQLAlchemy >= 2.0 — typed ORM and DB access.
- Alembic >= 1.13 — schema migrations.
- SQLite + SQLCipher (sqlcipher3 >= 0.6.2, < 0.7.0) — encrypted runtime database.
- cryptography >= 42 — encryption/key-related primitives; bcrypt >= 5 — password hashing.
- GitPython >= 3.1 — Git integration.
- reportlab >= 4 — PDF generation; openpyxl >= 3.1 — Excel.
- pywin32 >= 306 on Windows — Windows service, DPAPI/OS integration.
- pytest >= 7, pytest-timeout, pytest-qt — tests; PyInstaller >= 6 — portable packaging.

### 2.2 Commands (run inside `CenterManager/`)
```bash
python -m venv .venv
# Windows
.venv\Scripts\activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip install -r requirements-dev.txt

# Run desktop application
python run.py

# Focused / full test suite
python -m pytest tests/test_some_feature.py -q
python -m pytest

# Headless Qt tests where needed
set QT_QPA_PLATFORM=offscreen
python -m pytest

# Portable package smoke check
set CENTERMANAGER_PORTABLE_SMOKE=1
python run.py
```
- CI reference: GitHub Actions, Windows runner, Python 3.10, pytest sharding/JUnit/timeout. Workflow: `.github/workflows/pytest-suite.yml`.
- Do not use a historical test count as current evidence; inspect CI run for the target commit/PR.
- Alembic config: `CenterManager/alembic.ini`; revisions: `CenterManager/migrations/versions/`. Application startup owns the production upgrade gate. Verify actual Alembic head before making a migration.

### 2.3 Runtime storage and configuration
- Source launcher: `CenterManager/run.py`; application composition root: `src/centermanager/app.py`.
- Runtime paths are resolved through `core/paths.py`; do not hard-code user profile, install or runtime paths.
- Runtime configuration is JSON-backed through `core/config.py` and secure configuration facilities, not a conventional dotenv-first app.
- Git configuration shape documented in `docs/config.example.json`: `application.name/version`, `git.repository_url`, `git.branch`, `git.token`, `git.username`, `git.email`. Never copy credentials into source/docs/logs.
- `CENTERMANAGER_PORTABLE_SMOKE` is a confirmed environment switch. No general `.env` contract was identified in this snapshot.
- Production data/key handling is separated from ordinary app configuration; see §8.

## 3. Repository & Package Map

```text
Antechkid_Management/
├── AGENTS.md                         # coding-agent contract
├── BACKLOG.md / DECISIONS.md         # work queue and decisions
├── PRODUCT_CONTEXT.md                # product context
├── .github/workflows/                # CI and release automation
└── CenterManager/
    ├── run.py                        # launcher / portable smoke entry
    ├── requirements*.txt             # dependencies
    ├── alembic.ini
    ├── migrations/versions/          # append-only Alembic history
    ├── scripts/                      # provisioning, DB/security/release utilities
    ├── docs/
    │   ├── Bussiness/                # approved workspace/domain architecture
    │   ├── Deployment_Docs/          # Platform contracts and runtime design
    │   ├── finance/                  # Finance Wallet V2 and tuition amendments
    │   ├── collaboration/            # WRITE protocol / recovery contracts
    │   ├── recovery/                 # recovery design and audit evidence
    │   ├── security/                 # security/UAT contracts
    │   ├── architecture/             # service/repository and tuition policies
    │   ├── qa/                       # test matrices / acceptance evidence
    │   ├── UX_Design/                # design system and UI standards
    │   ├── CENTERMANAGER_REQUIREMENTS.md
    │   ├── CENTERMANAGER_BUSINESS_WORKFLOWS.md
    │   ├── ARCHITECTURE.md
    │   └── DATABASE_DESIGN.md
    ├── src/centermanager/
    │   ├── app.py                    # composition root
    │   ├── ui/                       # PySide6 workspaces, pages, dialogs
    │   ├── services/                 # use cases, policy, orchestration
    │   ├── repositories/              # persistence/query adapters
    │   ├── models/                   # SQLAlchemy mapped entities
    │   ├── dto/                      # projection/read contracts
    │   ├── database/                 # engine, encryption, sessions, migrations
    │   ├── platform/                 # runtime, Git, collaboration, recovery
    │   ├── core/                     # config, paths, clock, capabilities, context
    │   ├── events/                   # in-process event bus and handlers
    │   └── export/                   # export-specific helpers
    └── tests/                        # unit, integration, UI and architecture tests
```

### 3.1 UI workspaces
- `ui/main_window.py`, `application_shell.py`, `global_navigation.py`: app shell and navigation.
- `ui/home/`: home dashboard / workspace launcher; must remain a projection, not owner of unrelated CRUD.
- `ui/student_workspace/`: student list/detail/overview, enrollment, profile, notes, documents, reports, analytics.
- `ui/class_workspace/`: class list/detail/overview/dashboard, enrollment and assignment dialogs, schedule, attendance exceptions.
- `ui/session/`: session detail/list, attendance, notes and student highlights.
- `ui/teacher_workspace/`: teacher list/detail/dashboard, assignment and documents.
- `ui/employee_workspace/`: employee list, schedule, working time and work registration/review.
- `ui/finance_workspace/`: dashboard, income, expense, outstanding, tuition detail, period config, settlement, diagnostics, vouchers/attachments.
- `ui/admin_workspace/`: users/roles, settings, Git settings, system operations, audit log, backup/recovery.
- `ui/design_system/`, `ui/shared/`: reusable components, tokens, state patterns, tables, feedback and layout.
- UI is workspace-oriented; services/repositories remain mostly flat packages intentionally. Do not reorganize them into nested domain packages simply to match conceptual diagrams.

### 3.2 Layer architecture
```text
PySide6 UI / Workspace
        │ user intent + projection
        ▼
Application Service / Domain Policy
        │ use case + validation + capability + transaction
        ▼
RepositoryProvider (Protocol) → Repository implementation
        │ query / add / flush / persistence mechanics
        ▼
SQLAlchemy Session / ORM Model
        ▼
SQLite + SQLCipher

Cross-cutting Platform:
Bootstrap · Auth context · Capabilities · WRITE arbitration
Git synchronization · Runtime context · Events · Recovery
Protected data · Backup/restore · Deployment · Logging
```
- `repositories/provider.py` defines `RepositoryProvider` Protocol and `SqlAlchemyRepositoryProvider`; service constructors commonly accept optional provider and default to SQLAlchemy provider.
- `repositories/base.py` offers generic add/delete/get/list/count/flush/refresh operations against caller-owned Session.
- Session/transaction lifecycle must be explicit. Repository methods participate in the caller-owned transaction; do not independently commit unless the established contract explicitly says so.
- DTOs are read/projection contracts, not a second persisted domain authority.
- Events coordinate projections/cross-workspace refresh. They are not transaction commit or durable source-of-truth substitutes.

## 4. Application Bootstrap & Data Flow

### 4.1 Startup sequence
The order in `app.py` is architectural, not incidental:
1. Resolve runtime paths, initialize configuration and logging; establish Windows application identity.
2. Create Qt application and single-instance lock.
3. Initialize Platform bootstrap/runtime/deployment context.
4. Resolve configured Git data repository independently from source-code branch.
5. If collaboration is configured, synchronize/verify authoritative remote MAIN and runtime artifacts **before opening the production DB**.
6. True local/offline mode may initialize local runtime DB; configured authoritative-sync failure must not silently fall back to stale local data.
7. Create production SQLAlchemy engine/session factory; enforce SQLCipher/key requirements.
8. Run production migration/upgrade gate to Alembic head and validate physical schema.
9. Seed required role/permission records as appropriate; show login and establish current-user context.
10. Compose services, event handlers, platform managers and workspace UI; start synchronization/polling behavior.
- Read-only/offline paths have separate guards; a cached DB must not be migrated or used for WRITE without required verification/authority.
- Do not create a second shortcut startup path that bypasses bootstrap, sync, migration or security gates.

### 4.2 Read flow
`User action → Workspace page/dialog → Service read method → RepositoryProvider/Repository → Session query → ORM → DTO/projection → UI`.
- Filters, paging, aggregation and complete totals belong in repository/service read contracts, not UI loops.
- Cross-workspace data should be obtained via owning service/read model, DTO or event; avoid direct UI-to-UI calls and copied rules.

### 4.3 Write flow
`UI command → capability/domain validation → WRITE authority check → service transaction → repository mutation → DB commit → audit/recovery outbox → best-effort event/projection refresh`.
- UI state is advisory; service authorization is authoritative.
- Idempotency keys are used on selected financial write commands to avoid duplicate postings on retries.
- A failure after DB commit must not be reported as if the business transaction rolled back merely because event/projection refresh failed.
- Recovery change evidence is not the business database transaction and must not silently create a second authoritative data store.

## 5. Business Domains & Core Models

> Types below are conceptual Python/SQL types. Consult model/migration for exact nullability, indexes, defaults and constraints. `TimestampMixin` adds common timestamps to many entities.

### 5.1 Student & Family
- `Student → students`: `id:int PK`, `student_code:str UNIQUE`, `full_name:str`, `preferred_name:str?`, `date_of_birth:date?`, `gender:str?`, `status:str`, `current_level:str?`, `enrollment_date:date?`, `notes:text?`, `deleted_at:datetime?`, `profile_image_path:str?`.
- `Parent → parents`: `id`, `student_id FK`, `name`, `relation_type`, `phone`, `email`, `occupation`, `address`, `is_primary_contact`, `notes`. Student 1-n Parent.
- Student 1-n Enrollment, Attendance, Assessment, TimelineEvent, StudentProduct, Progress, Attachment, Note, Document, Highlight, Report.
- Structured notes/documents/timeline should be preferred over extending legacy free-text `Student.notes`.
- Student status/soft-delete and historical enrollment must be preserved; do not cascade-delete historical finance/teaching evidence.

### 5.2 Class, Enrollment & Teaching
- `Class → classes`: `id`, `name`, `course`, legacy `teacher`, `start_date`, `end_date`, `capacity`, `status`, legacy `fee`, course contract `course_fee`, `duration_months`, `planned_sessions`, `sessions_per_week`, `deleted_at`.
- `Class.unit_fee` is derived using Decimal `course_fee / planned_sessions`; it is not persisted. `has_course_contract` validates required course-contract inputs. `student_count` counts ACTIVE canonical enrollments excluding reconciled duplicate rows.
- `Enrollment → enrollments`: `id`, `student_id FK`, `class_id FK?`, historical descriptive snapshots (`class_name/course_name/teacher_name/level`), `start_date/end_date`, `status`, `agreed_course_fee:Numeric(14,4)?`, `planned_sessions:int?`, `unit_fee:Numeric(14,4)?`, `enrolled_from_session/enrolled_until_session/withdrawn_from_session:int?`, discount snapshot fields (`discount_amount/type/value/source/reason/policy_version`), `billing_policy_version`, reconciliation references/audit fields.
- Enrollment is the student's particular contract for a class. New enrollment snapshots price/discount/policy; changing Class price later must not reprice historical Enrollment.
- Student 1-n Enrollment; Class 1-n Enrollment. Partial uniqueness prevents overlapping ACTIVE canonical enrollment for the same student/class; reconciled duplicate rows are excluded from canonical seat count.
- Enrollment lifecycle: ACTIVE → COMPLETED / WITHDRAWN subject to session-range rules; freeze and transfer are explicit domain workflows. Historical records are retained.
- `Session → sessions`: `id`, `class_id FK`, `session_number`, `title`, `lesson_topic`, `scheduled_date`, `actual_date?`, `start_time/end_time?`, `status`, `teacher_id?`, `note`. Class 1-n Session.
- `Attendance → attendances`: `id`, `session_id FK`, `student_id FK`, `status`, `arrival_time?`, `teacher_note?`. Session 1-n Attendance; Student 1-n Attendance.
- Session statuses include Scheduled/Completed/Postponed/Cancelled (verify enum). Attendance statuses include Present/Late/Absent/Excused. Attendance writes require eligible enrollment and writable session.
- `Assessment`, `StudentHighlight`, `SessionNote`, `TimelineEvent`, `ClassTimelineEvent`, `TeacherTimelineEvent` capture learning evidence/history.

### 5.3 Tuition Domain — Critical Boundary
- Tuition obligation is academic, not accounting-period driven:
```text
Class course contract
    → Enrollment immutable tuition snapshot
    → eligible/billable completed Sessions
    → TuitionAccrualService
    → Outstanding / prepaid-credit balance
```
- Target arithmetic: `unit_fee = agreed_course_fee / planned_sessions`; `gross_accrued = billable_sessions × unit_fee`; `net_accrued = gross_accrued - applicable discount`; `balance = accrued - qualifying tuition paid/adjustments`.
- `TuitionAccrualService.calculate(...)` derives a read model from Enrollment snapshot, session range, session completion/date, attendance and snapshotted billing policy. It is intentionally not persisted and has no FinancePeriod input.
- `BillableSessionPolicy` is the sole owner of SessionStatus × AttendanceStatus billing decisions. Current `attendance_v2`: Present/Late/Absent/Missing billable; Excused/Unknown not billable. Only Completed eligible sessions in enrollment range can accrue. Freeze/range/policy version apply before attendance matrix.
- Historical Enrollment retains its policy version. Never rewrite old tuition by applying today's Class contract or billing policy retroactively.
- `TuitionDiscountPolicy` resolves fixed/percentage discount and persists provenance/snapshot (type, value, source, reason, policy version). Use Decimal, not binary float for money.
- `TuitionAdjustment` records tuition-domain credits/refunds/adjustments with Enrollment linkage, origin/linked Income and idempotency; do not duplicate accounting cash movement.
- FinancePeriod is **not** course duration, tuition cycle, billing cycle or tuition obligation source. FinancePeriod is used for accounting posting and settlement only.
- Transitional exception: `OutstandingService` may still contain legacy Class.fee / FinancePeriod behavior for compatibility. Do not extend it; inspect TUITION-08/approved current implementation before modifying Outstanding.

### 5.4 Finance / Accounting
- `FinancePeriod → finance_periods`: `id`, `duration_months`, `status`, `effective_from`, `effective_to?`. Canonical exact inclusive accounting range; period identity is its bounds/period_start, not Month/Year label.
- `Income → incomes`: `id`, unique nullable `idempotency_key`, `student_id?`, `class_id?`, `enrollment_id?`, `amount`, `income_type`, `payment_method`, `payment_date`, legacy `payment_period?`, `finance_period_id?`, `finance_period_start?`, `received_by?`, `note?`, `status`, void metadata, `deleted_at?`.
- `Expense → expenses`: `id`, unique nullable `idempotency_key`, `category`, `description?`, `amount`, `payment_method`, `status`, `paid_by?`, `payment_date`, `finance_period_id?`, `note?`, `funding_source?`, `incurred_date?`, `deleted_at?`.
- Expense funding: COMPANY means company wallet outflow; PERSONAL means employee advance, not company cash outflow until reimbursement. Personal expense stores `incurred_date`; `payment_date` after reimbursement is realization date. Legacy NULL classification must not be guessed without migration/review.
- `FinancialSettlement → financial_settlements`: period bounds; opening cash/bank; income/expense cash/bank; expected/actual closing balances; differences; comment; status; confirmed/reopened metadata. Settlement reconciles Wallet balances for a FinancePeriod.
- Wallet V2 defines exactly `CASH` and `BANK`; unknown aliases must error rather than be guessed.
- Realized ACTIVE Income and realized/completed Expense must belong to exactly one covering FinancePeriod; future realized postings prohibited. Pending/non-realized rows do not affect live wallet.
- Confirmed Settlement closes the accounting ledger for realized mutation; FinancePeriod configuration status is not equivalent to settlement close. Reopen is admin-only.
- Income payment attribution to Enrollment and accounting posting are separate: Income → FinancePeriod/Wallet for accounting; Income → Enrollment for tuition balance.
- `FinanceAttachment` stores metadata (`entity_type/entity_id/original_filename/stored_path/mime_type/size_bytes/uploaded_by/uploaded_at/deleted_at`); bytes live in managed file storage. Keep path/hash/retention/security semantics consistent.

### 5.5 Employee / Teacher
- `Employee → employees`: `id`, `employee_code`, `full_name`, personal/contact fields, `department/position`, `employment_status`, `hire_date/termination_date`, optional `user_id FK`.
- `Teacher → teachers`: `id`, unique `teacher_code`, `full_name`, gender/DOB/contact/address, `join_date/status/deleted_at`.
- Teacher n-n Class via `teacher_assignments`; Employee may be linked 1-1 to User; Teacher and Employee are related workforce concepts but do not assume every Employee is a Teacher.
- Schedule rules/exceptions, working-time entries, work-registration periods/registrations/blocks and documents support workforce operations. Work registration has lifecycle (draft/submitted/accepted) and reviewer/user provenance.
- Employee work registration integrity and permissions are domain/service-owned; admin review surface must use approved capability policy.

### 5.6 Identity, RBAC, Audit & Supporting Data
- `User → users`: username UNIQUE, password_hash, full_name, email/phone, is_active, role_id, force_password_change, last_login, login_attempts, locked_until.
- `Role → roles`: unique name, display_name, description, is_system. Role 1-n User.
- `Permission → permissions`: unique name/category/description. Role n-n Permission via `role_permissions`.
- `User.permissions/has_permission/has_any_permissions/has_all_permissions` delegate to Role. Authentication lockout fields are part of User model.
- `AuditLog` captures actor/action/entity and before/after evidence; domain timeline models capture business-facing history.
- `RecoveryChangeEvent → recovery_change_outbox`: event UUID, operation UUID, write session ID, base MAIN OID, actor/module/action/entity, summary code/args, schema version. This is recovery/change evidence, not a replacement business DB.
- Other support models: Attachment, Document, Note, Report, ReportCache, Progress, StudentProduct, EmployeeDocument, TeacherDocument, EnrollmentFreeze, EnrollmentTransfer, ClassFeeHistory, ExpenseTimelineEvent, FinanceAttachment.

## 6. Core Services & Application Contracts

There is no REST API contract. These Python services are the main application API consumed by UI/composition root. Exact signatures/return DTOs must be read in source before use.

### 6.1 Student
- `StudentService`: create/update/get/list and student lifecycle.
- `ParentService`: parent/contact CRUD and student-family linkage.
- `StudentOverviewService`, `StudentSummaryService`, `StudentDashboardService`, `StudentAnalyticsService`, `StudentFilterService`: student read projections and filtering.
- `StudentImportService` / `StudentExportService`: data import/export.
- `StudentDocumentService`, `StudentNoteService`, `StudentHighlightService`, `TimelineService`: evidence/history.
- `AssessmentService`, `ReportService`, `AutoReportService`, `ReportPolicy`: assessment/report workflow and policy.

### 6.2 Class / Enrollment / Session
- `ClassService`: class create/update/lifecycle, capacity and course contract.
- `EnrollmentService`: canonical enrollment lifecycle, tuition snapshot, discount snapshot, duplicate/reconciliation and class/student linkage; publishes `StudentEnrollmentChanged`.
- `EnrollmentReconciliationService`: historical duplicate/reconciliation review.
- `EnrollmentTransferService`: explicit class transfer.
- `SessionService`: session scheduling/lifecycle.
- `AttendanceService`: eligibility checks, roster, attendance writes, atomic batch/session save and attendance summaries.
- `SessionNoteService`, `SessionReportService`, `ClassTimelineService`: session/class evidence and timeline.
- `MonthlyAttendanceExceptionService`: attendance exception projection/handling.

### 6.3 Employee / Teacher
- `EmployeeService`, `EmployeeAdminManagementService`, `EmployeeCapabilityPolicy`: employee lifecycle and admin capabilities.
- `TeacherService`, `TeacherAssignmentService`: teacher identity, class assignments.
- `EmployeeScheduleService`, `EmployeeWorkingTimeService`, `EmployeeWorkRegistrationService`: schedule, working time and registration lifecycle.
- `EmployeeDocumentService`, `TeacherDocumentService`, `TeacherTimelineService`: documents/history.

### 6.4 Finance
- `IncomeService`: create/list/get/update/void/delete/export Income; tuition enrollment search/attribution; period/date/amount/status/payment-method validation; idempotency; audit and timeline.
- `ExpenseService`: create/list/get/update/delete/export; classify COMPANY/PERSONAL funding; resolve period for realized expense; reimburse personal advance to CASH/BANK; idempotency/audit/timeline.
- `FinancePeriodService`: canonical accounting-period resolution and mutation guard.
- `FinanceDashboardService`: Finance projections/summary.
- `WalletService`: period CASH/BANK balance aggregation and Wallet DTOs.
- `FinancialSettlementService`: preview, save draft, confirm, reopen; capability/admin guards, period reconciliation, difference-comment validation and audit transition.
- `OutstandingService`: transitional/current outstanding read surface; inspect tuition-boundary amendment before changes.
- `TuitionAccrualService`: deterministic enrollment-level billable session accrual.
- `TuitionDetailService`, `TuitionDiscountPolicy`, `TuitionAdjustmentService`, `TuitionRefund`, `TuitionPeriodMovementService`: tuition detail, discount, credit/refund and transfer/movement semantics.
- `FinanceAttachmentService`, `FinanceDiagnosticsService`, `FinanceCSVVouchers`: attachments, diagnostics and voucher export.

### 6.5 Platform / Administration
- `AuthorizationService`, `PermissionService`: canonical permission/capability enforcement.
- `ConfigurationService`, `GitConfigService`, `GitProvisioning`: app/Git configuration and provisioning.
- `WriteTransactionManager`: WRITE state machine, start/finish/cancel, publication and release retries.
- `RecoveryChangeOutbox`: durable business change evidence during active write.
- `BackupOperationsService`, `SystemOperationsService`, `AdminDataReset`: admin operations.
- `AuditService`: audit persistence.
- Platform classes are detailed in §8; do not reimplement them in services.

## 7. Events, DTOs & Repository Contracts

### 7.1 Event bus
- `events/event_bus.py` is the in-process event dispatcher.
- Event families include Student, Class, Teacher, Finance, Highlight, Collaboration and Synchronization.
- Handler example: `HighlightTimelineHandler` maps highlight events to timeline behavior.
- Event publish after successful DB transaction drives page refresh/projection invalidation. Event failure should be logged/handled as post-commit side-effect failure, not falsely roll back committed data.
- Events are not durable queue, cross-process message bus or accounting ledger.

### 7.2 DTOs
- `wallet_dto.py`: Wallet/balance projections.
- `outstanding_dto.py`: outstanding tuition projections.
- `student_filter_dto.py`, `student_summary_dto.py`: student list/filter/summary contracts.
- `finance_diagnostics_dto.py`: diagnostics projection.
- Add DTO fields only with a clear consumer and backward compatibility/test review; avoid returning ORM objects as cross-layer contracts when a DTO is established.

### 7.3 Repository provider
- `RepositoryProvider` Protocol is application-facing factory for repositories per SQLAlchemy Session.
- Repository classes encapsulate query and persistence details; `BaseRepository` exposes generic caller-transaction operations.
- Provider contains factories for student, parent, enrollment, session, attendance, class, employee, teacher, finance, permission, user, timeline, report and related repositories.
- New repository capability should be exposed via provider when service architecture boundary requires it. Add contract/architecture tests when extending provider.

## 8. Platform Architecture — Runtime, Collaboration & Recovery

### 8.1 Runtime and deployment
- `platform/bootstrap/`: bootstrap orchestration.
- `platform/context/`, `platform/runtime/context/`: configuration, deployment, user, session, workspace and runtime contexts.
- `platform/deployment/`: Git locator, repository manager, runtime validation.
- `platform/module/`, `platform/workspace/`, `platform/business/`: module/workspace descriptors, registries and business module registration.
- `platform/version/`, `notification/`, `health/`: version, notification and collaboration health.
- Platform contracts are documented under `docs/Deployment_Docs/`; read the specific contract before changing a subsystem.

### 8.2 Git-backed authoritative data
- Source-code Git repository and runtime data Git repository are distinct identities. Source branch name must never determine DB data branch.
- Configured Git DB MAIN is authoritative for accepted business data; local runtime DB is a materialized working copy, not an independent authority.
- Startup/handoff sync validates remote OID, repository identity, artifact identity/signature, SQLCipher key/database and schema compatibility before installation.
- Git provider owns fetch/pull/publish/stage/commit/push/CAS and repository hygiene. Business service must not call Git.
- Synchronization has retry, status, version resolution, credential safety and Windows subprocess guards.
- A network/offline state may permit explicitly verified cached READ under policy; it does not grant WRITE.
- Never auto-merge binary database files or silently promote unaccepted local changes to MAIN.

### 8.3 Collaboration and WRITE authority
- Main components: `CollaborationManager`, `LockManager`, `EditSessionManager`, `RuntimeLock`, `Heartbeat`, `PresenceManager`, `Arbitration`, `WriteWorkflow`, `WriteQueue`, `ModeManager`, `ReleaseWorkflow`.
- READ is default. Start Editing requests a remotely coordinated exclusive WRITE lease and verifies the accepted MAIN/runtime consistency before opening mutation.
- Waiting/lease/heartbeat/arbitration are platform responsibilities. A UI showing WRITE is only projection of platform state.
- `WriteTransactionManager` exposes state such as IDLE/WAITING/EDITING/FINISHING (verify enum in source) and methods `start_editing`, `finish_editing`, `cancel_editing`, `retry_publish`, `retry_lock_release`, `continue_offline`.
- Every write still requires fine-grained capability and domain state. Example: Settlement confirm/reopen have stronger authorization than view/draft.
- Publication success and lease release are separate facts; do not treat one as proof of the other.

### 8.4 WRITE transaction and publication
Conceptual lifecycle:
```text
READ
  → request WRITE / wait / arbitrate
  → verify accepted MAIN + runtime consistency
  → durable recovery journal begins
  → EDITING (business service commits local DB transactions)
  → FINISHING / validate finishing authority
  → materialize signed DB artifact + pending version
  → Git stage/commit/CAS push
  → verify remote accepted OID + exact DB artifact
  → release exact edit session/lease
  → CLEAN only after publication and release verified
```
- Individual service operations may commit while editing; `mark_dirty` is notification/state and is not the only durable evidence.
- A failed publish, unknown remote outcome, lease-release uncertainty or process crash must preserve evidence and prevent unsafe replacement.
- A successful push response alone is insufficient if acknowledgement may be lost; verify fresh remote OID and exact repository/runtime DB equality.
- Do not reset/rollback data automatically when authority is lost. Preserve and require explicit reconciliation where specified.

### 8.5 Write Recovery Journal
- `platform/write_recovery.py`: `WriteRecoveryJournal`, `RecoveryRequired`, `require_replaceable`, capture/preserve/verify/reconcile.
- Journal is outside Git/runtime data so destructive sync/reset cannot overwrite it.
- Journal statuses include PREPARING/OPEN/PUBLISHING/PUBLISHED/POST_PUBLISH_PENDING/CLEAN/CANCELLED/RECONCILED (verify exact transition rules in implementation/spec).
- Captures preserve encrypted DB/WAL-relevant committed data, local Git repository state, metadata/attachments and existing identity evidence. In-memory unsaved UI drafts are not serialized.
- HMAC-authenticated SHA-256 manifest installed last; verify capture before treating it as usable. Partial captures are retained as evidence, not substituted for verified captures.
- Recovery captures are evidence for human review, not a second MAIN and not an automatic merge source.
- Startup must not be blocked solely because a historical journal is OPEN/unreviewed when approved recovery observability-only policy permits normal READ startup. Never infer WRITE authority from recovery state.
- Commit `b10c585` specifically fixes Windows MAX_PATH handling in recovery capture through `_extended_path()` for copy/hash/prune/verify. Advisory base capture failure records OPEN with `base_capture=UNAVAILABLE` and propagates original error; strict capture remains fail-closed. Regression tests cover advisory/strict failure and extended paths.

### 8.6 Protected DB service / encryption
- `database/encryption.py`: SQLCipher driver/key store, key load/provision, PRAGMA key and plaintext detection.
- `database/engine.py`: guarded SQLCipher engine/DBAPI access, runtime connection registry, maintenance fence and connection tracking. Runtime DB uses NullPool; direct DBAPI access must pass guarded boundary.
- `database/session.py`: SQLAlchemy session factory and DB quiesce/restore lifecycle. Restore must fence new connections, close sessions, dispose engines, drain tracked handles and prove no native lock remains before destructive swap.
- `database/migration.py`: Alembic upgrade and physical schema verification. Offline READ uses read-only schema verification; must not migrate cached database.
- Protected Data Service package (`platform/protected_data_service/`) includes broker, client, domain gateway, permission adapter, named-pipe transport, protocol and service host. Production data/key/backup operations are brokered through this privileged boundary where required.
- Windows DPAPI/key bundle and machine/user scope are security-critical. Never export raw keys or claim a copied recovery capture is portable key provisioning.
- Backup/restore has authorization, recovery authority and Windows lock diagnostics; do not bypass maintenance fences.

## 9. Security & Authorization

- Password storage: bcrypt hash; User tracks failed attempts/lockout and forced password change.
- RBAC: User → Role → Permission (many-to-many). Capability enum in `core/capabilities.py` provides canonical capability vocabulary; persisted permission/capability registry and services are authoritative.
- Service must check capability on every sensitive mutation; UI permission helpers only control visibility/enabled state.
- Collaboration WRITE state, user permission and domain-state guard are separate gates.
- Sensitive data includes child/parent contact details, employee records, financial data, Git credentials, SQLCipher key and recovery artifacts.
- Log redaction and credential safety must be preserved. Avoid raw exception payloads if they can include token/remote/path secrets.
- Security and Windows packaging claims require UAT evidence; source code alone does not prove every target machine has passed production acceptance.

## 10. Database Lifecycle & Migration Policy

- ORM models in `models/`; Alembic revisions are schema history. Never hand-edit a production DB or alter an already-applied migration.
- Before a migration: inspect current head, model, repository/service consumers, data volume and historical rows; design reversible/forward-only-safe behavior; backup and recovery interaction; tests.
- Preserve NULL/legacy unresolved states when evidence is insufficient. Do not invent values for old class tuition, FinancePeriod, funding source, enrollment attribution or attendance.
- Production upgrade gate verifies Alembic current revision equals packaged head and checks critical physical columns. A version marker alone is insufficient.
- Frozen executable must use migrations embedded with the exact build, not stale external migration files.
- Offline READ should verify schema read-only and fail safely if binary/schema compatibility is not proven.
- For data migrations, report exceptions for human reconciliation instead of coercing ambiguous history.
- Money: prefer Decimal/Numeric for tuition/settlement calculations; some legacy Income/Expense amount fields use Float and require care at boundaries.

## 11. Coding Conventions & Patterns

- Python: snake_case modules/functions/variables; PascalCase classes; type hints; SQLAlchemy 2.x `Mapped[T]` and `mapped_column`.
- Table names plural; model class names singular; explicit FK and relationship definitions.
- UI uses PySide6 widgets/pages/dialogs and shared design-system tokens/components. Avoid adding one-off style/state behavior when shared patterns exist.
- Service constructors commonly inject `session_factory`, optional `event_bus`, `repository_provider`, audit/timeline services. Preserve established injection style.
- Repository receives caller-owned Session; no hidden independent commit in ordinary repository methods.
- Domain validation should produce explicit service/domain exceptions. Do not swallow security, sync, migration or transaction failures.
- Use canonical policy/resolver once; no duplicated tuition matrix, permission map, accounting period lookup or financial formula in UI.
- Use `core.clock` for business-date semantics where established; do not scatter `date.today()` / `datetime.now()` if injected clock exists.
- Idempotency: preserve submission key semantics on retry-sensitive financial writes.
- Audit/timeline: actor, action, entity and before/after evidence; best-effort timeline side effect must not invalidate already committed business operation unless contract says otherwise.
- Tests: unit policy/service, repository integration, UI behavior, migration/schema, architecture boundary and Windows/SQLCipher UAT as relevant.

## 12. Test Strategy & Quality Gates

- Test root: `CenterManager/tests/`; test naming `test_*.py`.
- Run focused tests for touched services/models/platform path first; then relevant domain regression suite; then full suite/architecture gates before PR.
- Qt headless tests may require `QT_QPA_PLATFORM=offscreen`.
- Architecture tests enforce dependency direction, repository-provider completeness, transaction boundaries and prohibited imports; they are executable architecture contracts.
- Financial tests must cover realized/non-realized, future dates, period boundaries, closed settlement, CASH/BANK, COMPANY/PERSONAL, reimbursement, enrollment attribution, idempotency and historical NULL/unresolved cases as applicable.
- Tuition tests must cover snapshot, session eligibility/range, freeze, attendance policy version, discounts, credits/refunds and historical enrollment without snapshot.
- Collaboration/recovery tests must cover lost lease, failed push, lost acknowledgement, crash, WAL, stale runtime, partial capture, Windows long paths, lock ownership and replacement fencing.
- UI tests do not replace service authorization tests.
- Do not state “all tests pass” without executing/observing target commit's test run.

## 13. Current State, Known Transitional Areas & Technical Debt

### 13.1 Implemented capabilities visible in source
- Student/family, class/course, enrollment, session, attendance, teacher/employee, schedule/work registration.
- Student notes/documents/highlights/timeline, assessments and reports.
- Finance Income/Expense, period, wallet projection, settlement, outstanding, tuition detail/adjustment/refund and attachments/diagnostics.
- User/role/permission administration, audit and system operations.
- PySide6 workspace UI, design system, shared components and export helpers.
- SQLite/SQLCipher, Alembic, secure key handling, DB guard/quiesce, protected data service.
- Git-backed authoritative data synchronization, edit sessions/WRITE arbitration, durable write recovery, backup/restore and Windows packaging.
- Extensive unit/integration/UI/architecture test suite and CI workflow.

### 13.2 Explicitly transitional / high-risk areas
- Outstanding tuition: legacy Class.fee/FinancePeriod calculation is a documented compatibility exception until Outstanding V2 fully replaces it. Do not expand.
- Historical Enrollment rows without tuition snapshot remain unresolved by design; do not back-price.
- Historical Income/Expense with missing period/funding/enrollment attribution need deterministic reconciliation or review; do not guess.
- Income/Expense use legacy Float amount in model; Decimal conversion/rounding must be consistent at domain boundary.
- Finance attachments: verify complete lifecycle (upload, storage, hash, sync, deletion, backup, restore, access) and storage limits before assuming production-grade completeness.
- Git-backed binary DB repository growth, clone/fetch cost, single-writer coordination and network dependency are operational risks.
- Recovery journal/capture retention and long-path behavior require Windows packaged UAT; recovery evidence cannot replace business DB.
- Local/offline READ, WRITE admission, handoff and stale-runtime transitions are subtle; do not simplify without tests/spec.
- Some docs/tracker snapshots are dated earlier than source commit. Requirements/workflows are updated 2026-11-11; older Finance tracker dated 2026-09-24 must not override later approved amendments or source/Issue status.
- No file should be labeled “currently being edited” based only on source presence. Determine active work from current Issues, PRs, branches and CI.

### 13.3 Snapshot-specific source change
- Commit `b10c5857d0979d1d7eb979c30fad091c314c4199` message: `Fix bug report`.
- Scope: recovery capture Windows extended-path handling and failure behavior described in §8.5, with regression coverage.
- It is not evidence that later open Issues/PRs or release/UAT tasks are completed.

## 14. Canonical Documentation Map

| Topic | Read these first |
|---|---|
| Agent rules / task workflow | `AGENTS.md`, `docs/AI_COLLABORATION_PROTOCOL.md` |
| Product requirements / workflows | `docs/CENTERMANAGER_REQUIREMENTS.md`, `docs/CENTERMANAGER_BUSINESS_WORKFLOWS.md` |
| Current implementation architecture | `docs/ARCHITECTURE.md` |
| Workspace/domain architecture | `docs/Bussiness/ARCHITECTURE_V2.md`, `DOMAIN_MODEL.md`, `WORKSPACE_SPEC.md` |
| DB schema | `docs/DATABASE_DESIGN.md`, models and migrations |
| Platform contracts | `docs/Deployment_Docs/PLATFORM_ARCHITECTURE_FREEZE.md`, `PLATFORM_ARCHITECTURE_V2.md`, relevant numbered contracts |
| Collaboration / WRITE | `docs/collaboration/WRITE_AUTHORITY_FENCING_CONTRACT.md`, `E1B1_DURABLE_WRITE_RECOVERY.md`, related phase docs |
| Finance accounting | `docs/finance/FINANCE_WALLET_V2_DOMAIN_SPEC.md`, `FINANCE_WALLET_V2_SETTLEMENT_AUTHORIZATION.md` |
| Accounting/tuition boundary | `docs/finance/FINANCE_WALLET_V2_TUITION_BOUNDARY.md` |
| Attendance billing | `docs/architecture/TUITION_18_ATTENDANCE_BILLING_POLICY_V2.md` |
| Security / protected DB | `docs/SEC_02_PROTECTED_DATA_SERVICE.md`, `docs/EP-SEC-01_DATABASE_LIFECYCLE_PROTECTION.md`, security/UAT docs |
| UX/design | `docs/UX_Design/`, `docs/CENTER DESIGN SYSTEM/` |
| Release / deployment | `docs/DEPLOYMENT.md`, `docs/RELEASE_CHECKLIST.md`, `docs/PRODUCTION_DATABASE_UPGRADE_GATE.md` |
| Recovery | `docs/recovery/`, `docs/collaboration/`, `platform/write_recovery.py` |

## 15. Recommended AI Execution Checklist

For every task:
1. Parse Issue: goal, acceptance criteria, non-goals, base SHA, required branch.
2. Map impacted CM-REQ IDs + WF-xx flows; cite approved domain rules.
3. Inspect current model, migration head, service, repository/provider, UI consumer and tests.
4. State intended dependency path and transaction/authorization boundary before editing.
5. Implement the smallest coherent change; no unrelated refactor.
6. Add/update tests for happy path, invalid input, permissions, historical data and failure/retry behavior.
7. Run focused tests → relevant regression → architecture gates → full suite as required.
8. Inspect `git diff --check`, `git diff --stat`, full diff; scan secrets/generated artifacts.
9. Commit on Issue branch; push and open PR to required target (normally `main_repos` unless Issue says otherwise).
10. PR summary includes requirements/workflow mapping, domain contract unchanged/changed, tests run, migration/recovery impact and known limitations.
11. Do not claim merge, deployment, UAT or production acceptance without evidence.

---
**End of AI handoff.** For implementation, always return to the exact source files, current Issue and approved specification; this document is an accelerator, not permission to infer missing contracts.

---

## 16. Extended AI Knowledge Base

The following companion documents split high-value context into focused references. Read the main handoff first, then open the companion document relevant to the task:

| Document | Use it for |
|---|---|
| [MODULE_MAP.md](MODULE_MAP.md) | Package ownership, workspace boundaries, dependency direction and code entry points |
| [BUSINESS_RULES.md](BUSINESS_RULES.md) | Student, Class, Enrollment, Attendance, Tuition, Finance and security invariants |
| [DATA_FLOW.md](DATA_FLOW.md) | Startup, read/write, tuition/finance, Git synchronization and failure flows |
| [PLATFORM_STATE_MACHINE.md](PLATFORM_STATE_MACHINE.md) | Application lifecycle, READ/WRITE arbitration, Finish Editing and Recovery states |
| [TEST_MAP.md](TEST_MAP.md) | Domain regression coverage, architecture tests, migration checks and Windows UAT |

**Knowledge-base maintenance rule:** all five companion documents share the same source baseline as this handoff unless their headers explicitly state otherwise. They are curated navigation/contract summaries, not replacements for current source, approved specifications, issue acceptance criteria or CI/UAT evidence. When the source repository advances, revalidate each affected section and update the baseline; do not merely change the commit SHA.

