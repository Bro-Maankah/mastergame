# HRMS Delivery Plan

## 1) Goals and Success Measures
- Capture biometric attendance with zero data loss and reconcile to employees within 5 minutes of device sync.
- Produce payroll that is traceable to attendance rules; no unexplained pay variances in UAT.
- Deliver exportable, audit-friendly reports (PDF/Excel/CSV) for attendance and payroll.
- Keep onboarding simple: a new HR officer can set up devices, rules, and payroll within one business day.

## 2) Assumptions and Constraints
- Initial device targets: ZKTeco and Hikvision attendance/access control units with network access (IP/port/protocol available).
- Web-based, desktop-first experience; mobile is deferred.
- Single primary database; backups are available; timezone handling required for multi-site deployments.
- Security: RBAC is required; sensitive credentials must be encrypted at rest.

## 3) Scope Baseline
- In: Employee profiles, device registry and sync, attendance ingestion and rules engine, shift/schedule management, payroll calculations, reporting/exports, audit logs, RBAC.
- Out (Phase 1): Recruitment, performance appraisals, self-service leave portal, mobile app.

## 4) Milestones and Timeline (indicative)
- Week 1-2: Architecture setup, data model, RBAC scaffolding, employee module.
- Week 3-4: Device registry, log ingestion pipeline, raw-log storage, basic attendance parsing.
- Week 5-6: Rules engine (grace/penalties/holidays/missing punches), shift and schedule UI, timesheet views.
- Week 7-8: Payroll structures, proration, overtime calculation, payroll locking, adjustments with audit.
- Week 9: Reporting (attendance, payroll, exports), audit log surfacing, admin dashboards.
- Week 10: Hardening, performance tuning, security review, UAT, release prep.

## 5) Workstreams and Key Deliverables
- Employee Management: CRUD/import, unique employee/device IDs, department/designation/location, salary profile basics, status lifecycle.
- Device Integration: Device registry (IP/port/protocol), connectivity checks, manual and scheduled sync jobs, employee push to devices, pull raw logs, deduplication, timezone normalization.
- Attendance Processing: Check-in/out pairing, late/early detection, overtime, absences, half-days; rule configuration UI; exception handling; audit trail for edits.
- Shifts and Scheduling: Fixed/split/rotational/night shifts; assignment per employee/group; effective dates; holiday/exception calendar; weekly/monthly patterns.
- Payroll: Salary components (basic/allowances/deductions), attendance-driven pay, proration, overtime rules, locking and approvals, adjustment history; payslip and summary exports.
- Reporting and Analytics: Attendance (daily, monthly, late/absence, overtime, device-wise), payroll (salary sheets, deductions, allowances, department-wise), export to PDF/Excel/CSV.
- Security and Audit: RBAC, encrypted secrets, audit logs for attendance edits, salary changes, device syncs; backup and recovery drills.

## 6) Integrations (Devices)
- Support ZKTeco and Hikvision via network APIs/SDKs where available.
- Store raw logs immutably; tag by device, timezone, and sync batch.
- Scheduled pull jobs with failure retries and alerting; manual on-demand sync for recovery.
- Outbound sync to push employee identities to devices with conflict checks.

## 7) Data Design (High-Level)
- Core tables: employees, departments, designations, locations, devices, device_sync_batches, raw_logs, attendance_records, schedules, shifts, holidays, payroll_components, payroll_runs, payslips, users, roles, audit_logs.
- Keys: stable employee UID used across system and devices; foreign keys from attendance and payroll to employees and schedules.
- Storage: retain raw logs for audit; derived attendance records link back to raw log IDs.

## 8) Non-Functional Targets
- Reliability: sync jobs retry with backoff; alert on failed batches; no silent drops.
- Performance: attendance processing within 5 minutes per batch for target org size; reports generate under 10 seconds for typical monthly ranges.
- Security: RBAC enforced on every API; credentials encrypted; least-privilege for device connectors.
- Observability: metrics for sync throughput, error rates; structured logs for audits.

## 9) Testing and QA
- Unit tests for rules engine, payroll calculations, and parsers.
- Integration tests for device ingestion flows and schedule/rule combinations.
- Golden test cases for payroll proration and overtime scenarios.
- UAT scripts: onboarding a new site/device, importing employees, running a payroll cycle, exporting reports.

## 10) Deployment and Operations
- Environments: dev, test/UAT, production with configuration separation.
- Jobs: scheduled sync via cron/worker; monitoring and alerting hooks.
- Backups: database and raw log storage; documented restore drill.
- Access: secure storage for device credentials; rotate keys regularly.

## 11) Risks and Mitigations
- Device API variability: abstract via connector interfaces; start with tested models; add adapters incrementally.
- Timezone and overnight shifts: normalize timestamps with offsets; explicit shift boundaries; tests for midnight crossings.
- Data quality (missing punches): configurable handling (assume/flag/manual fix) with audit trail.
- Payroll correctness: dual-control approvals, locked runs, reproducible calculations with rule versioning.

## 12) Open Questions
- Target organization size and peak device count?
- Specific device models/firmware to prioritize?
- Preferred export formats and branding requirements for payslips?
- Hosting choice (on-prem vs cloud) and SSO/IdP needs?
