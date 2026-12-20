# TỔNG QUAN DỰ ÁN: AnTechKids CenterManager

> **Snapshot nguồn:** `AnNguyenHoai/Antechkid_Management@b10c5857d0979d1d7eb979c30fad091c314c4199` (commit 2026-11-15, branch tích hợp `main_repos`).  
> **Mục đích tài liệu:** nạp ngữ cảnh cho AI/dev tiếp tục phát triển; đây là bản tóm tắt implementation, không thay thế domain spec/Issue.

## 1. Mục tiêu & Ngữ cảnh nghiệp vụ
- **Mục đích cốt lõi:** CenterManager là ứng dụng desktop Windows quản lý vận hành trung tâm giáo dục AnTechKids theo mô hình workspace. Bao phủ hồ sơ học sinh/phụ huynh, lớp–khóa học–buổi học–điểm danh, giáo viên/nhân sự, học phí–thu chi–công nợ–quyết toán, báo cáo và quản trị.
- **Đối tượng sử dụng:** quản trị viên/chủ trung tâm, quản lý, lễ tân, kế toán/finance, giáo viên và nhân viên.
- **Business boundaries:** Student; Class/Teaching; Employee/Teacher; Finance; Administration; Report (read-model). Home chỉ là launcher/dashboard, không sở hữu nghiệp vụ CRUD của domain khác.

## 2. Tech Stack & Môi trường
- **Ngôn ngữ & Framework:** Python 3.10 baseline CI; PySide6 (Qt desktop); SQLAlchemy 2.x; Alembic; pytest. Không có backend HTTP/API server là kiến trúc chính.
- **Database & Storage:** SQLite runtime; production bắt buộc SQLCipher; SQLAlchemy ORM; Alembic migrations. Production DB/key/backup được cô lập qua Windows service `AnTechKidsData` (Protected Data Service, named pipe). GitHub private data repository là authoritative sync store khi collaboration được cấu hình.
- **Thư viện quan trọng:** PySide6, SQLAlchemy, Alembic, sqlcipher3, cryptography, bcrypt, GitPython, pywin32 (Windows), reportlab (PDF), openpyxl (Excel), pytest-qt, PyInstaller.
- **Cách chạy (từ `CenterManager/`):**
  - `python -m venv .venv`
  - Windows: `.venv\\Scripts\\activate`
  - `python -m pip install -r requirements.txt` và `python -m pip install -r requirements-dev.txt`
  - Dev: `python run.py`
  - Test: `python -m pytest tests/test_<feature>.py -q`; full: `python -m pytest`
  - Schema: Alembic được bootstrap tự động qua `ensure_schema()/upgrade_database_to_head()`; `alembic.ini` đặt script ở `migrations`. Không tự chạy migration trên production ngoài quy trình database upgrade gate.
  - Portable smoke: `CENTERMANAGER_PORTABLE_SMOKE=1 python run.py` (kiểm tra Git đóng gói và runtime path).
- **CI:** GitHub Actions Windows + Python 3.10; pytest chia 3 shard; workflow `.github/workflows/pytest-suite.yml`. Baseline backlog ghi nhận 3,211 passed / 7 skipped / 0 failed sau các merge đầu tháng 11/2026; phải xem run mới nhất trước khi kết luận trạng thái CI của commit hiện tại.

## 3. Kiến trúc & Cấu trúc thư mục
```text
Antechkid_Management/
├── .github/workflows/       # CI pytest, Windows release
├── AGENTS.md                # Quy tắc bắt buộc cho coding agents
├── ARCHITECTURE.md          # Tóm tắt quản lý
├── BACKLOG.md / DECISIONS.md / PRODUCT_CONTEXT.md / CHANGELOG.md
└── CenterManager/
    ├── run.py               # Launcher, thêm src/ vào sys.path
    ├── requirements*.txt   # Dependencies
    ├── migrations/          # Alembic revisions
    ├── docs/                # Architecture, domain specs, deployment, finance
    ├── scripts/             # DB provisioning, encryption, release/test utilities
    ├── src/centermanager/
    │   ├── app.py           # Composition root/bootstrap, wiring services/UI
    │   ├── ui/              # PySide6 shell + workspaces/design system
    │   ├── services/        # Use cases, policies, domain validation/transactions
    │   ├── repositories/    # ORM query/persistence, provider boundaries
    │   ├── models/          # SQLAlchemy entities/relationships
    │   ├── dto/             # Read/projection contracts
    │   ├── database/        # Engine, SQLCipher, sessions, migration, lifecycle
    │   ├── platform/        # Bootstrap, collaboration, sync, recovery, backup, security
    │   ├── core/            # Paths, config, logging, current-user, identity
    │   ├── events/          # In-process event bus/handlers
    │   └── export/          # Export support
    └── tests/               # Unit, integration, UI and architecture regression tests
```
- **Luồng dữ liệu chính:** UI workspace → application service/policy/read model → repository abstraction/provider → SQLAlchemy Session/ORM → SQLite/SQLCipher. Kết quả trả về qua DTO/read model → UI. Event bus dùng cho refresh/projection sau commit; không thay thế transaction. Platform quản lý bootstrap, auth context, Git sync, WRITE/edit-session, backup/recovery.
- **Startup order bắt buộc:** paths/config/logging → Qt + instance lock → Platform bootstrap/runtime context → nếu Git collaboration cấu hình thì đồng bộ authoritative repo trước khi mở DB → local DB init chỉ ở local/offline mode → tạo engine/session → Alembic head → seed/auth/permission → khởi tạo services/workspaces. **Không fallback sang stale local DB nếu authoritative sync lỗi.**
- **Dependency rules:** UI không query ORM/điều khiển session; UI chỉ project quyền. Service giữ validation/authorization/transaction. Repository giữ persistence/query. Business service không gọi Git hoặc tự thao tác collaboration metadata. WRITE mode không đồng nghĩa được phép mutation.

## 4. Database Schema & Core Models
- **Student:** `students(id, student_code, full_name, preferred_name, date_of_birth, gender, status, current_level, enrollment_date, deleted_at, ...)`; 1-n Parent, Enrollment, Assessment, TimelineEvent, StudentProduct, Attachment, Note, Document, Attendance, Report, Highlight, Progress.
- **Teaching:** `classes(id, name, course, teacher, start_date, end_date, capacity, status, course_fee, duration_months, planned_sessions, sessions_per_week, ...)`; Class 1-n Session, Enrollment, TimelineEvent; Teacher n-n Class qua `teacher_assignments`. Session 1-n Attendance/notes/highlights.
- **Enrollment:** `enrollments(id, student_id FK, class_id FK, start_date, end_date, status, agreed_course_fee, planned_sessions, unit_fee, enrolled_from_session, enrolled_until_session, discount_*, billing_policy_version, reconciliation_*)`. Student 1-n Enrollment; Class 1-n Enrollment. Partial unique index chặn hai enrollment ACTIVE cùng student/class. Snapshot học phí/discount và session range là provenance; không suy ngược giá lịch sử từ Class hiện tại.
- **Finance:** `finance_periods(id, duration_months, status, effective_from, effective_to)`; `incomes(id, student_id, class_id, enrollment_id, amount, income_type, payment_method, payment_date, finance_period_id, finance_period_start, status, idempotency_key, ...)`; `expenses(id, category, description, amount, payment_method, status, payment_date, finance_period_id, funding_source, incurred_date, idempotency_key, ...)`; cùng `financial_settlements`, `tuition_adjustments`, `finance_attachments`, `expenses/incomes timeline`. FinancePeriod là accounting period; không phải tuition cycle. Wallet canonical: CASH/BANK.
- **HR:** `employees`, `teachers`, `employee_documents`, `teacher_documents`, `employee_schedules`, `employee_working_times`, `employee_work_registrations`, `teacher_assignments`. Teacher liên kết Employee.
- **Security/Admin:** `users(id, username UNIQUE, password_hash, full_name, email, phone, is_active, role_id FK, force_password_change, login_attempts, locked_until)`; `roles` n-n `permissions` qua `role_permissions`; audit logs.
- **Supporting:** sessions, attendance, assessments, reports/report_cache, notes, attachments/documents, timeline events, recovery change events/outbox. TimestampMixin phổ biến; nhiều entity dùng soft-delete/status để bảo toàn lịch sử.
- **Schema authority:** model files + migrations là nguồn sự thật. Có initial schema và chuỗi revisions đến `1e10a046` (theo tree tại snapshot); kiểm tra Alembic head thực tế trước khi tạo migration mới. Không sửa migration đã áp dụng.

## 5. Danh sách API / Core Functions hiện có
- **Không có REST endpoints**; đây là desktop app. Giao diện gọi Python services trực tiếp.
- **Bootstrap:** `centermanager.app.main()`, `ensure_schema()`; `database.engine.create_production_engine()`, `initialize_runtime_database()`.
- **Student:** `StudentService`, `ParentService`, `StudentOverview/Dashboard/Summary/Analytics/Filter/Import/Export/Document/Note services`.
- **Teaching:** `ClassService`, `EnrollmentService`, `SessionService`, `AttendanceService`, `AssessmentService`, `TeacherAssignmentService`.
- **HR:** `EmployeeService`, `TeacherService`, `EmployeeScheduleService`, `EmployeeWorkingTimeService`, `EmployeeWorkRegistrationService`, document/timeline services.
- **Finance:** `IncomeService`, `ExpenseService`, `FinanceDashboardService`, `FinancePeriodService`, `OutstandingService`, `WalletService`, `FinancialSettlementService`, `TuitionAccrualService`, `TuitionAdjustmentService`, `TuitionRefund`, `FinanceAttachmentService`.
- **Platform/security:** `AuthorizationService/PermissionService`, `WriteTransactionManager`, `WriteRecoveryJournal`, `RuntimeSyncService`, `AuthoritativeRuntimeSyncService`, `BackupService`, `ProtectedDataService`.
- **Contract:** xem signatures/DTO thực tế tại `src/centermanager/services/`, `repositories/`, `dto/`; không đoán API từ tên file.

## 6. Quy ước Code (Coding Conventions)
- Python snake_case cho modules/functions/variables; PascalCase cho classes; SQLAlchemy 2.x typed mapping `Mapped[]/mapped_column`; model tên singular, table plural.
- UI/workspace theo domain; services và repositories hiện vẫn mostly flat package — không tự tái cấu trúc thành nested domain packages.
- Tuân thủ UI → Service → Repository Provider → ORM; dùng DTO cho boundary/projection; canonical resolver/policy chỉ có một owner.
- Service chịu validation, capability authorization, transaction boundary. Repository không chứa UI/workflow. UI permission chỉ để ẩn/disable control.
- Giao dịch nhiều bước cần atomic transaction; event/projection sau commit là best-effort, không được làm báo lỗi thất bại cho transaction đã commit.
- Lỗi nghiệp vụ dùng service exceptions; không nuốt lỗi authoritative sync/security. Log kỹ thuật, không log password/token/DB key.
- Dùng `core.paths` thay vì absolute path; cấu hình runtime JSON thông qua `core.config`/secure configuration; không hard-code secrets.
- Mọi schema change qua Alembic + regression tests. Feature phải có GitHub Issue, feature branch, focused tests, full relevant tests, architecture gates, PR review về `main_repos`. Đọc `AGENTS.md` trước khi sửa.

## 7. Trạng thái hiện tại & Nợ kỹ thuật (Quan trọng)
- **Tính năng đã hoàn thành/đã có implementation:** Student/Class/Teaching, enrollment/session/attendance, HR/Teacher, Finance income/expense/period/wallet/outstanding/settlement, RBAC/capabilities, dashboards/reports/export, backup/restore, encrypted DB/DPAPI, Protected Data Service, Git collaboration/synchronization, WRITE transaction/recovery, Windows packaging, CI/architecture tests.
- **Snapshot commit b10c585:** commit message “Fix bug report”. Sửa Windows MAX_PATH trong write-recovery capture qua `_extended_path()` (copy/hash/prune/verify); nếu advisory base capture lỗi, journal chuyển OPEN với `base_capture=UNAVAILABLE` rồi vẫn ném lỗi gốc để caller log; strict capture vẫn fail-closed. Thêm regression tests cho advisory/strict failure và extended paths.
- **Backlog ghi nhận (cần đối chiếu Issue/PR hiện trạng trước khi làm):**
  - Finance P1: QA luồng Finance; nguồn chi COMPANY/PERSONAL + reimbursement; chuẩn hóa legacy expenses; phân biệt tổng chi và dòng tiền; voucher attachment UI/storage, incremental sync, dung lượng.
  - Finance: hoàn học phí hiển thị đúng cash-out; lọc Expense theo finance_period_id; thống nhất business clock/KPI; kiểm thử attachment/performance.
  - Data/recovery: TECH-011 giới hạn capture copies; TECH-008 orphan snapshots (quyết định giữ tối đa 5, không cleanup khi recovery cần thiết).
  - Architecture/maintenance: tách hàm dài; thống nhất Python version; giới hạn Git DB-repository growth/one-writer constraint; dọn runtime artifacts/docs.
  - Finance Wallet V2 tracker là tài liệu tiến độ cũ (09/2026); đối chiếu code, backlog và Issue mới nhất, không coi trạng thái tracker cũ là trạng thái hiện tại.
- **Tính năng đang làm dở / Bug:** Không thể suy ra file “đang viết dở” chỉ từ source snapshot. Dùng BACKLOG.md + GitHub Issues/PRs và test failures để xác định. Rủi ro đã biết: Git-backed DB snapshot phình theo thời gian; single-writer/lock + GitHub availability; repo DB nhị phân; legacy financial rows thiếu period/enrollment attribution cần reconciliation, không tự gán.
- **Biến môi trường (.env):** Không thấy `.env`/ `.env.example` hoặc dotenv contract trong cấu trúc snapshot. Key môi trường được xác nhận: `CENTERMANAGER_PORTABLE_SMOKE` (chỉ bật smoke-check). Cấu hình chính lưu runtime JSON: `application.name/version`, `git.repository_url`, `git.branch`, `git.token`, `git.username`, `git.email`; credential phải đi qua secure configuration/DPAPI, tuyệt đối không commit giá trị thật.
- **Hướng dẫn AI tiếp tục:** kiểm tra `AGENTS.md` → tìm Issue và approved domain spec → đọc service/repository/model liên quan → thêm migration nếu cần → regression tests → PR vào `main_repos`. Finance ưu tiên `docs/finance/FINANCE_WALLET_V2_DOMAIN_SPEC.md` và các amendment mới hơn; domain/tuition contract mới hơn có quyền ưu tiên so với tài liệu cũ.
