# CenterManager Business Rules Reference

> Baseline: `AnNguyenHoai/Antechkid_Management` @ `b10c5857d0979d1d7eb979c30fad091c314c4199`. This file consolidates high-impact rules for AI handoff. Exact enum values, field nullability and edge cases must be checked in current models, services, migrations and approved domain specs before coding.

## 1. Authority and interpretation

- Read `CenterManager/docs/CENTERMANAGER_REQUIREMENTS.md` and `CENTERMANAGER_BUSINESS_WORKFLOWS.md` before every feature, maintenance or QA task.
- Precedence: current explicit product-owner instruction → newer approved amendment → approved domain specification → assigned issue/accepted clarification → architecture contract → implementation/tests.
- Labels: **CONFIRMED** approved contract; **CODE-OBSERVED** implementation observation; **VERIFY** requires code/Windows UAT; **PROPOSED** is not authorization to change production behavior.
- This repository snapshot is the course-based tuition product. Do not import monthly-tuition assumptions from another project.

## 2. Student and family

1. Student identity is stable; student code is a human-facing identifier and must not be casually regenerated.
2. Student lifecycle distinguishes active, archived and soft-deleted states. Archive preserves historical enrollment, attendance, learning evidence, obligations and audit trail.
3. Operational Student List and Student Overview default to ACTIVE. All/Archived are explicit filters; this display default must not silently remove archived students from historical finance/report totals.
4. Parent/contact records are associated with Student through the owning service. Avoid duplicating parent details in unrelated domains.
5. Prefer structured notes, documents, timeline and learning evidence over adding new unstructured fields to legacy notes.

## 3. Class, Enrollment and teaching

### Class
- Class carries course/teaching organization and a course contract (fee, planned sessions/duration and schedule-related attributes).
- Do not assume legacy `Class.fee` and course-contract `course_fee` have identical semantics.
- `unit_fee` is derived using Decimal arithmetic from course fee and planned sessions; it is not an independent mutable price authority.
- Capacity and active enrollment counts must use canonical enrollments and exclude reconciled duplicate records.

### Enrollment
- Enrollment is a student's particular contract in a class, not merely a join table.
- New enrollment snapshots agreed course fee, planned sessions, unit fee, discount and billing policy/version as applicable.
- Later edits to Class pricing must not silently reprice an existing Enrollment.
- Session-range fields (such as enrolled-from/until/withdrawn-from) determine which sessions are eligible for that enrollment. Verify exact inclusive/exclusive boundaries in the policy implementation.
- Preserve withdrawn/completed/frozen/transfer history. Do not delete or repurpose old rows to make current UI counts look correct.
- Partial uniqueness/canonicalization rules matter: do not count reconciled duplicate enrollments as separate active seats.

### Session and Attendance
- A Session belongs to a Class and has a session number, planned/actual date, status and teaching metadata.
- Attendance belongs to a Session and Student. Common statuses include Present, Late, Absent and Excused; verify current enum before using literals.
- Attendance is not automatically synonymous with billability. Billing is governed by the approved attendance/billing policy.
- Attendance writes must validate enrollment eligibility and session writability. Archived student UI filtering must not corrupt historical attendance.

## 4. Tuition rules — keep separate from accounting

### Core chain
```text
Class course contract
  → Enrollment contract snapshot
  → eligible/billable Sessions
  → TuitionAccrualService
  → accrued obligation and balance / Outstanding projection
```

- Tuition is academic obligation, not an amount defined by FinancePeriod.
- Unit fee is based on the enrollment's agreed course fee and planned-session snapshot, not current Class fee.
- Accrual is derived from billable sessions under the selected versioned attendance policy.
- Attendance status, session status, enrollment session range and policy version all affect billing eligibility; do not infer from attendance alone.
- Prepaid credit and outstanding balance must be treated consistently by the tuition services; inspect the exact calculation before changing display or settlement logic.
- Legacy Outstanding compatibility may exist. Do not use a legacy outstanding row as a reason to reprice or recreate historical obligation without an approved migration/reconciliation plan.
- Missing or incomplete enrollment snapshots are transitional data debt. Do not fill them by guessing current Class fee or applying today's discount to old enrollments.
- Any manual correction/reconciliation needs explicit provenance, audit and tests.

## 5. Finance and settlement

- Finance owns accounting transactions and settlement; tuition owns obligation calculation.
- FinancePeriod is an accounting/reporting/settlement range, not a tuition billing period.
- Finance income/expense/ledger totals must be complete across the full query scope, not calculated only from the currently visible UI page.
- A payment receipt is a cash/accounting event; it does not redefine tuition fee or eligible billable sessions.
- Maintain idempotency for financial write commands where supported. Retries must not create duplicate receipts/postings.
- Preserve transaction provenance, category, payment method, source reference, attachment and audit history.
- Never silently delete, reassign, reclassify or reprice historical financial rows.
- Decimal/Numeric is the intended money representation. Legacy float-based amounts are technical debt; avoid introducing new float arithmetic.
- Historical financial rows with unresolved student/enrollment attribution must remain explicitly unresolved until a controlled reconciliation is approved.

## 6. Employee and teacher

- Teacher assignment to a Class/Session and Employee work lifecycle are related but separate business concepts.
- Do not infer employment status, payroll entitlement or work registration from a teaching assignment alone.
- Validate assignment conflicts and lifecycle rules in owning services; keep UI as a projection.

## 7. Security and authorization

- A mutation requires all independent gates: authenticated user, capability permission, valid domain state, verified WRITE authority and valid transaction context.
- Role names such as Admin, Manager, Reception or Teacher are not a substitute for permission checks.
- Hiding/disabling a button is UX only; service-side authorization is authoritative.
- Do not log passwords, access tokens, SQLCipher keys, unredacted Git remotes or unnecessary personal data.
- Export and attachment flows must preserve access controls and avoid exposing child/parent information unnecessarily.

## 8. Git collaboration and recovery

- The configured private database Git repository's MAIN is authoritative accepted data; source-code branch and DB Git branch are independent.
- READ is not WRITE. WRITE requires a verified exclusive remote lease/ownership and exact accepted MAIN base, plus capability and domain checks.
- Never treat local unaccepted DB changes as an alternative source of truth or auto-merge them into MAIN.
- Recovery is observability/manual review evidence, not a second database authority and not an automatic replay engine.
- Recovery journal status/log failure alone must not deny startup, login, Start Editing, WRITE or independently verified Finish Editing. Independent integrity, permission, Git identity/OID, SQLCipher/schema, backup preservation and lease gates still fail closed.
- “Reviewed” acknowledges a specific notice; “Skip/Defer” leaves it pending. Neither action mutates business data or grants WRITE.
- Never discard old DB/WAL/SHM/attachments or unverified local artifacts before preservation/verification.

## 9. Change-control checklist

Before changing a rule:
- [ ] Identify requirement IDs and workflow IDs.
- [ ] Identify owning domain and canonical specification.
- [ ] Confirm current model/migration shape and historical-data implications.
- [ ] Check permissions and WRITE admission separately.
- [ ] Add normal, boundary, historical and failure-path tests.
- [ ] Document migration/backfill/rollback and backup implications.
- [ ] State explicitly whether the change preserves or intentionally changes the approved contract.
