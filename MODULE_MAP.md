# CenterManager Module Map

> Baseline: source repository `AnNguyenHoai/Antechkid_Management` at `b10c5857d0979d1d7eb979c30fad091c314c4199`. This is a navigation map, not a claim that every package boundary is perfectly enforced.

## 1. Architectural overview

```text
UI / Workspaces
  └─ application intent, user interaction, display state
       ↓
Application Services + Domain Policies
  └─ use-case orchestration, validation, authorization, transaction
       ↓
RepositoryProvider (Protocol)
  └─ repository selection / dependency boundary
       ↓
Repositories
  └─ persistence queries and mutations using caller-owned Session
       ↓
SQLAlchemy Models / SQLite + SQLCipher

Cross-cutting Platform: bootstrap, runtime paths, auth context, capabilities,
Git synchronization, READ/WRITE collaboration, recovery, protected data,
events, backup and deployment.
```

## 2. Package ownership

| Package | Primary responsibility | Must not own |
|---|---|---|
| `ui/` | PySide6 workspaces, pages, dialogs, user interaction, rendering DTOs | SQL, business formulas, direct Git operations, authoritative permission decisions |
| `services/` | Application use cases, domain validation, authorization, orchestration, transaction policy | Widget lifecycle, raw UI state, Git synchronization internals |
| `repositories/` | Query and persistence mechanics, mapping DB rows to domain/read structures | UI decisions, business workflow orchestration, independent transaction commits |
| `models/` | SQLAlchemy persistence entities and relationships | Cross-domain workflow orchestration |
| `dto/` | Stable read/projection and service-boundary data contracts | Second persisted source of truth |
| `database/` | Engine/session lifecycle, SQLCipher integration, schema/migration support | Workspace-specific business policy |
| `platform/` | Bootstrap, runtime, Git, collaboration, WRITE authority, recovery, deployment | Tuition/accounting business rules |
| `core/` | Config, paths, clock, capabilities, shared context and foundational utilities | Domain-specific workflow logic |
| `events/` | In-process event definitions, dispatch and handlers | Durable business transaction or replacement for DB state |
| `export/` | Export formatting and output helpers | Authoritative financial calculations |

## 3. UI workspace map

| Workspace | Responsibility / owned domain |
|---|---|
| `ui/main_window.py`, `application_shell.py`, `global_navigation.py` | Application shell, navigation and workspace composition |
| `ui/home/` | Home/dashboard projection and workspace entry points |
| `ui/student_workspace/` | Student list/detail, family/contact, profile, notes, documents, learning history and student-facing reports |
| `ui/class_workspace/` | Class lifecycle, course contract, enrollment, schedule, class dashboard and attendance exceptions |
| `ui/session/` | Teaching session detail/list, attendance, lesson notes and student highlights |
| `ui/teacher_workspace/` | Teacher profile, assignment and teacher-related views |
| `ui/employee_workspace/` | Employee lifecycle, schedule, working time and work registration/review |
| `ui/finance_workspace/` | Finance dashboard, income/expense, tuition detail, outstanding, period, settlement, vouchers and attachments |
| `ui/admin_workspace/` | Users/roles, settings, Git configuration, audit, system operations, backup and recovery |
| `ui/design_system/`, `ui/shared/` | Reusable controls, tokens, layout, tables, feedback and common UI state |

UI workspace organization is intentionally richer than the mostly flat services/repositories packages. Do not restructure service packages just to mirror UI folder names.

## 4. Domain ownership map

### Student & family
Owns student identity, student code, parent/contact relationships, lifecycle state, profile and learning history. Student archive is not deletion of historical enrollment, attendance or finance records.

### Class & teaching
Owns Class, Enrollment, Session and Attendance workflows. Enrollment represents a particular student/class contract, including immutable tuition and eligibility snapshots. Session and attendance history must remain interpretable after class/student archival.

### Tuition
Owns academic tuition obligation calculation. It consumes Enrollment contract snapshots and eligible/billable teaching sessions. It does not own cash receipt, bank/cash balance or accounting period.

### Finance
Owns accounting transactions, categories, periods, settlement and financial reporting. It consumes tuition obligation/balance data through defined service/read contracts; it must not redefine tuition pricing.

### Teacher & employee
Teacher/class assignment and employee/workforce lifecycle are related but not interchangeable concepts. Preserve the distinction in models and workflows.

### Administration & security
Owns user/role/permission configuration and administrative operations. Authorization is capability-based; role labels are not sufficient proof of access.

### Platform
Owns app lifecycle, accepted Git DB state, collaboration and remote WRITE arbitration, runtime integrity, recovery evidence, secure provisioning and deployment.

## 5. Dependency direction

Allowed default direction:

`UI → Service → RepositoryProvider/Repository → ORM/DB`

Cross-cutting platform dependencies should be injected or accessed through established composition points. Avoid:
- UI importing concrete repositories to execute business mutations.
- Services importing widgets or reaching into workspace state.
- Business services directly invoking Git commands or manipulating WRITE leases.
- Repository methods committing transactions that belong to the service/use-case boundary.
- Events being used as the only record that a business mutation occurred.

## 6. Key implementation entry points

| Concern | Start reading |
|---|---|
| Composition root | `CenterManager/src/centermanager/app.py` |
| Launcher | `CenterManager/run.py` |
| Repository abstraction | `src/centermanager/repositories/provider.py`, `repositories/base.py` |
| Core paths/config | `src/centermanager/core/paths.py`, `core/config.py` |
| Finance/tuition | `services/tuition_policy.py`, `tuition_accrual_service.py`, `outstanding_service.py` and Finance domain specifications |
| Write transaction | `services/write_transaction.py` |
| Platform startup sync | `platform/bootstrap/`, `platform/sync/startup_sync.py` |
| Collaboration | `platform/collaboration/`, `database/mutation_authority.py` |
| Recovery | `platform/write_recovery.py`, `docs/recovery/` |
| Schema | `CenterManager/migrations/versions/`, `CenterManager/docs/DATABASE_DESIGN.md` |

## 7. Safe navigation checklist for an AI agent

1. Read root `AGENTS.md`, requirements and paired business workflows.
2. Identify the owning workspace and owning service; do not start by editing a widget.
3. Trace service → provider → repository → model → migration.
4. Find tests for the service/domain and any architecture boundary tests.
5. Check capability authorization and WRITE authority independently.
6. Check whether the behavior touches historical tuition/finance data.
7. Update the relevant tests and documentation with the implementation.
