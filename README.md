# Human Resource Management System (HRMS)

Attendance, payroll, and biometric integration platform designed to centralize HR data, automate time collection, and produce auditable payroll outputs.

---

## Overview

The HRMS connects employee records, attendance tracking, and salary calculation with direct integrations to biometric and access-control devices (e.g., ZKTeco, Hikvision). It targets reliability, auditability, and configuration flexibility for organizations of varying sizes.

---

## What the Platform Does

* Centralizes employee and HR data with consistent identifiers across system and devices
* Automates attendance ingestion from biometric devices with multi-site support
* Applies configurable schedules and attendance rules to produce clean timesheets
* Runs payroll calculations with allowances, deductions, and overtime logic
* Delivers exports and reports (PDF, Excel, CSV) with audit trails

---

## Core Modules and Capabilities

* **Employee Management:** Registration/import, unique employee/device IDs, departments, designations, locations, employment type, salary profiles, status lifecycle.
* **Device Integration:** Device registry (IP/port/protocol), multi-device and multi-location support, bidirectional employee sync, pull logs via manual or scheduled jobs, raw log storage, duplicate detection, timezone normalization.
* **Attendance Processing:** Check-in/out handling, late/early detection, overtime, absences, half-days; rule engine for grace periods, penalties, overtime thresholds, missing punches, weekends/holidays, and shift-based evaluation.
* **Shifts and Schedules:** Fixed, split, rotational, and night shifts; assign per employee or group; effective dates; weekly/monthly patterns; exception/holiday handling.
* **Payroll:** Salary structures (basic, allowances, deductions), attendance-driven and pro-rated pay, overtime rules, payroll locking, manual adjustments with audit logs; outputs include payslips and payroll summaries with exports.
* **Reporting and Analytics:** Attendance (daily, monthly, late/absence, overtime, device-wise), payroll (salary sheets, deductions, allowances, department-wise), exports to PDF/Excel/CSV.
* **Audit, Logs, and Security:** RBAC, secure device credentials, encrypted sensitive data, attendance edit trails, salary change history, device sync logs, backup and recovery expectations.

---

## User Roles

* **Administrator:** System setup, device integration, attendance and salary rule configuration, full reporting.
* **HR Officer:** Employee onboarding, shift and schedule assignments, attendance review, payroll preparation.
* **Finance/Payroll Officer:** Salary approvals, deductions/allowances, payroll reporting.
* **Manager/Supervisor:** Team attendance visibility, basic reporting.
* **Employee (future phase):** View attendance history and payslips.

---

## Architecture (Conceptual)

* **Frontend:** Web dashboard, responsive (desktop-first).
* **Backend:** REST APIs, device integration services, attendance rules engine, payroll engine.
* **Data:** Employees, devices, raw logs, parsed attendance, payroll records, audit logs.

---

## Roadmap (Suggested)

* **Phase 1 – Core Foundation:** Employee management, device integration, attendance sync and rules, basic reports.
* **Phase 2 – Payroll:** Salary structures, payroll calculations, payslips and exports.
* **Phase 3 – Advanced:** Multi-branch support, employee self-service, advanced analytics, mobile access.

---

## Success Criteria

* Accurate attendance capture from devices with zero data loss during sync
* Transparent salary calculations traceable to attendance inputs and rules
* Clear, verifiable reports suitable for audits
* Simple onboarding for HR and payroll teams

---

## Future Ideas

* Leave management
* Performance KPIs
* Mobile biometric sync
* Government compliance reporting

