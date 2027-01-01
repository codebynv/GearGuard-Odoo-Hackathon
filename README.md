# 🛡️ GearGuard

<div align="center">

# ⚙️ GearGuard — Maintenance Intelligence for the Modern Workplace

**An Odoo-powered equipment maintenance platform that turns reactive repairs into a structured, trackable and increasingly preventive operation.**

[![Odoo](https://img.shields.io/badge/Odoo-18-714B67?style=for-the-badge&logo=odoo&logoColor=white)](https://www.odoo.com/) [![Python](https://img.shields.io/badge/Python-Odoo%20ORM-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/) [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/) [![Status](https://img.shields.io/badge/Status-Hackathon%20Build-00C853?style=for-the-badge)](#-project-status)

### 🏆 Odoo × Adani University Hackathon
**Built by Team GearGuard**

</div>

---

## ✨ Why GearGuard?

Equipment failure is not just a repair problem. It can mean **downtime, delayed operations, missed maintenance schedules and poor visibility into assets.**

GearGuard creates one operational layer for:

**Assets → Maintenance → Scheduling → Execution → Resolution → Insights**

Instead of treating maintenance as disconnected records, GearGuard connects the **equipment's operational state** to the **maintenance workflow**.

---

## 🚀 What Makes This Build Different?

This is not just an equipment CRUD module. GearGuard contains **real business rules, relational data and automation**.

| Capability | What happens |
|---|---|
| 🧰 Asset Management | Track equipment, serial numbers, locations, departments and lifecycle status |
| 📝 Maintenance Requests | Log issues, priorities, technicians, schedules and resolutions |
| 🔄 Workflow Engine | New → In Progress → Repaired with cancellation |
| 🔗 Live Status Sync | Starting work moves equipment to **Under Maintenance** |
| 🧠 Smart Validation | Invalid dates, workflow transitions and incomplete repairs are blocked |
| ⏰ Due Detection | Equipment and requests can be identified as due or overdue |
| 🔧 Preventive Plans | Define recurring maintenance schedules |
| ⚡ Automated Requests | Odoo cron can generate preventive maintenance requests |
| 📊 Operations Dashboard | Monitor equipment and maintenance KPIs |
| 📈 Analytics | Graph and Pivot views for maintenance operations |
| 🔐 Access Control | Odoo ACL permissions protect application models |

---

## 🧭 Product Flow

```text
                         ┌───────────────────────┐
                         │       EQUIPMENT       │
                         │ Asset • Serial • Site │
                         │ Status • Maintenance  │
                         └───────────┬───────────┘
                                     │
                              Issue / Schedule
                                     │
                                     ▼
                    ┌──────────────────────────────┐
                    │     MAINTENANCE REQUEST      │
                    │ Priority • Technician        │
                    │ Schedule • Issue • Resolution│
                    └──────────────┬───────────────┘
                                   │
             ┌─────────────────────┼────────────────────┐
             ▼                     ▼                    ▼
           NEW ─────────────► IN PROGRESS ──────────► REPAIRED
             │                     │                    │
             │                     ▼                    ▼
             │              Equipment =              Equipment =
             │            UNDER MAINTENANCE             ACTIVE
             ▼
         CANCELLED

        ─────────────────────────────────────────────────────
                     PREVENTIVE MAINTENANCE
        ─────────────────────────────────────────────────────
                    Plan → Due Date → Cron
                              │
                              ▼
                     Auto Maintenance Request
```

---

## 🧠 Core Business Logic

### 1. Equipment Intelligence
- Asset code and serial number tracking
- Location, department and maintenance team
- Current operational status
- Last and next maintenance dates
- Linked maintenance requests
- Open request count
- Maintenance-due state

Asset codes and serial numbers are protected against duplicates.

### 2. Controlled Maintenance Workflow

```text
NEW
 │
 │ Start Work
 ▼
IN PROGRESS
 │
 │ Resolution required
 │ Mark Repaired
 ▼
REPAIRED
```

Invalid transitions are rejected, and a repair requires a recorded resolution.

### 3. Preventive Maintenance

Maintenance plans support:
- Monthly
- Quarterly
- Every 6 Months
- Yearly

A scheduled Odoo job checks due plans and generates maintenance requests automatically. This moves GearGuard beyond purely reactive maintenance.

---

## 📊 Operations Dashboard

```text
┌─────────────────────────────────────────────────────────┐
│                  GEARGUARD OPERATIONS                   │
├──────────────────┬──────────────────┬───────────────────┤
│ TOTAL EQUIPMENT  │ ACTIVE ASSETS    │ UNDER MAINTENANCE │
│       📦         │       ✓          │        🔧         │
├──────────────────┼──────────────────┼───────────────────┤
│ MAINTENANCE DUE  │ OPEN REQUESTS    │ CRITICAL REQUESTS │
│       ⏰         │       📋         │        🚨         │
├──────────────────┴──────────────────┴───────────────────┤
│                  OVERDUE REQUESTS                        │
│                         ⚠️                              │
└─────────────────────────────────────────────────────────┘
```

The dashboard metrics are computed from Odoo records rather than static UI values.

---

## 🏗️ Architecture

```text
                         ┌─────────────────┐
                         │     ODOO UI     │
                         │ Forms / Lists   │
                         │ Search / Graph  │
                         └────────┬────────┘
                                  │
                                  ▼
                    ┌─────────────────────────┐
                    │       ODOO ORM          │
                    │ Business Rules / Models │
                    └───────────┬─────────────┘
                                │
              ┌─────────────────┼─────────────────┐
              ▼                 ▼                 ▼
       ┌─────────────┐   ┌─────────────┐   ┌─────────────┐
       │  Equipment  │◄─►│  Requests   │   │    Plans    │
       │    Model    │   │    Model    │   │ Preventive  │
       └─────────────┘   └─────────────┘   └──────┬──────┘
                                                   │
                                                   ▼
                                           ┌──────────────┐
                                           │ Odoo Cron    │
                                           │ Daily Check  │
                                           └──────┬───────┘
                                                  │
                                                  ▼
                                      Automatic Maintenance
                                             Request

                         ┌─────────────────────────┐
                         │       PostgreSQL        │
                         │      Odoo Database      │
                         └─────────────────────────┘
```

---

## 🧩 Project Structure

```text
GearGuard-Odoo-Hackathon/
│
├── __manifest__.py
├── __init__.py
│
├── models/
│   ├── __init__.py
│   ├── equipment.py
│   ├── maintenance_request.py
│   ├── maintenance_plan.py
│   └── maintenance_dashboard.py
│
├── views/
│   ├── equipment_view.xml
│   ├── maintenance_request_view.xml
│   ├── maintenance_request_graph.xml
│   ├── maintenance_plan_view.xml
│   ├── maintenance_dashboard_view.xml
│   └── gearguard_menu.xml
│
├── data/
│   └── maintenance_cron.xml
│
├── security/
│   └── ir.model.access.csv
│
└── README.md
```

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| ERP Framework | **Odoo** |
| Backend | **Python** |
| ORM | **Odoo ORM** |
| UI | **Odoo XML Views** |
| Database | **PostgreSQL** |
| Automation | **Odoo Scheduled Actions / Cron** |
| Security | **Odoo ACL** |
| Analytics | **Odoo Graph + Pivot Views** |

---

## 🔐 Engineering & Data Integrity

GearGuard uses application-level rules to keep maintenance data meaningful:

- Duplicate asset codes are rejected.
- Duplicate serial numbers are rejected.
- Scheduled dates cannot precede request dates.
- Only New requests can start.
- Only In Progress requests can be repaired.
- A repair requires a resolution.
- Completion date is recorded automatically.
- Last maintenance date is updated automatically.
- Equipment status is synchronized with active maintenance work.
- Cancellation checks for other open requests before restoring equipment status.

---

## 🎬 Suggested Demo Flow

**01 → Dashboard** — Show current operational KPIs.

**02 → Equipment** — Open an asset and show its maintenance information and open requests.

**03 → Create Request** — Report a high-priority equipment issue.

**04 → Start Work** — Click Start Work and show the equipment becoming Under Maintenance.

**05 → Resolve** — Enter the resolution and mark the request Repaired.

**06 → Preventive Plan** — Create a recurring maintenance plan.

**07 → Automation** — Explain how the scheduled Odoo job generates requests when plans become due.

**08 → Analytics** — Show Graph/Pivot views for operational reporting.

---

## 💼 Resume-Ready Description

> **GearGuard — Odoo Equipment Maintenance & Preventive Maintenance System**
> Built an Odoo-based maintenance management platform using Python/Odoo ORM with equipment lifecycle tracking, relational maintenance requests, state-driven workflows, validation rules, preventive maintenance plans, scheduled automation, KPI dashboards, Graph/Pivot analytics and ACL-based access control.

**Technical:** Python · Odoo ORM · PostgreSQL · XML Views · Scheduled Actions · Relational Models · Business Logic · Access Control · Analytics

---

## 🏆 Hackathon

Built for the **Odoo × Adani University Hackathon**.

### 👥 Team
| Role | Member |
|---|---|
| Team Leader | **Nirav Vala** |

## 📌 Project Status

**Feature-Enhanced Hackathon Prototype**

Core equipment management, maintenance workflow, preventive scheduling, automation and operational analytics are implemented in the repository.

<div align="center">

### ⚙️ Track the Asset. Prevent the Failure. Keep Operations Moving.

**GearGuard**

</div>

## Maintenance workflow verification

When modifying maintenance workflows, validate the full state transition rather than checking only the form:

- Confirm that a new request starts in the expected initial state.
- Verify that only permitted transitions can move a request forward or cancel it.
- Check that equipment status stays synchronized with the request lifecycle.
- Test invalid schedule dates and incomplete repair details.
- Confirm that preventive schedules do not create duplicate requests for the same due cycle.

Record the Odoo version and any required module dependencies when documenting setup changes.

## Preventive scheduling edge cases

When changing preventive maintenance automation, review the schedule boundary conditions as well as the normal due-date path:

- Check plans whose next due date is today, in the past, or still in the future.
- Confirm the recurrence interval advances from the intended reference date.
- Ensure a repeated cron execution does not create a second request for the same plan and due cycle.
- Verify archived or inactive equipment is handled according to the business rule.
- Check that a failed request creation does not silently advance the plan and skip the maintenance cycle.

These checks help keep scheduled maintenance predictable across repeated scheduler runs.

## Access-control review scenarios

When changing GearGuard menus, models, or actions, verify permissions at the model and record-operation level:

- Check that each custom model has the intended access-control entry.
- Verify that users without the required group cannot open restricted menus or call model methods directly.
- Confirm that create, read, write, and unlink permissions match the maintenance workflow.
- Test access through both the UI and a direct ORM operation.
- Review newly added fields and related records for unintended exposure through views or exports.

## Maintenance data consistency review

When reviewing maintenance records, compare the equipment status with its linked open requests and the latest completed repair. Check date boundaries for due and overdue items, and verify that preventive jobs do not create duplicate requests for the same plan and cycle.

## Maintenance workflow audit

Trace one maintenance request from creation through completion and verify each transition against the equipment state. Check that cancelled requests do not leave equipment marked as under maintenance and that repair completion records a useful resolution.

## Maintenance workflow audit

Trace one maintenance request from creation through completion and verify each transition against the equipment state. Check that cancelled requests do not leave equipment marked as under maintenance and that repair completion records a useful resolution.

## Maintenance notification checks

For maintenance reminders, verify the recipient, linked equipment, request status, and due date before sending. Check that repeated scheduler runs do not send duplicate notifications and that cancelled or completed requests are excluded where appropriate.

## Maintenance completion record

A maintenance request should leave a useful record after work is closed:

- Identify the asset and the request being resolved.
- Record the reported symptom and the corrective work performed.
- Capture the completion outcome and any follow-up action still required.
- Ensure the request status and asset availability tell a consistent story.
- Preserve the technician and relevant dates for later operational review.
- Avoid treating an incomplete repair as a successful resolution.

## Asset lifecycle review

Review how an equipment record moves through its operational lifecycle:

- Confirm each asset has a stable identifier and enough descriptive information to distinguish similar equipment.
- Check that location and department changes are reflected consistently wherever the asset is referenced.
- Define which lifecycle states allow maintenance requests or operational assignment.
- Preserve historical maintenance records when an asset is retired or archived.
- Prevent accidental reuse of an identifier that belongs to another asset.
- Make lifecycle changes traceable for later audits.

## Maintenance priority and escalation review

Review how urgency is represented from request creation through assignment:

- Define what makes a request low, normal, high, or urgent.
- Check whether priority changes are visible to the responsible technician.
- Identify conditions that should trigger escalation when work remains unresolved.
- Preserve the reason and actor when a priority is changed.
- Ensure overdue status does not silently replace the original priority.
- Verify that operational summaries distinguish urgent open work from routine backlog.


## Spare Parts and Warranty Tracking

For each maintainable asset, capture part number, compatible equipment, supplier, warranty period, and reorder threshold. Keep stock movements auditable and distinguish a warranty-covered replacement from a normal spare-parts issue. Validate that part usage can be traced to the related maintenance request.


## Vendor Service Workflow

Track vendor service requests with the affected asset, reported issue, assigned vendor, expected response, and completion evidence. Make status transitions explicit and retain the service outcome and cost against the asset history. Prevent duplicate active requests for the same unresolved issue.


## Maintenance Cost Tracking

Record labor, parts, vendor charges, and other expenses against the maintenance job that caused them. Keep estimated and actual costs separate, preserve the cost history after a job closes, and make totals traceable to individual entries. Validate currency and non-negative amount inputs before saving.


## Asset Warranty Expiry Workflow

Track warranty start and end dates for each asset and make upcoming expiries visible before they pass. Distinguish warranty coverage from an active maintenance contract, and retain claim references and outcomes against the asset record. Validate date ranges and avoid treating an expired warranty as eligible for a new claim.


## Preventive Inspection Scheduling

Define inspection intervals by asset type or risk level and calculate the next due date from the last completed inspection. Surface overdue and upcoming inspections separately, retain completion notes, and avoid generating duplicate schedules when an inspection is rescheduled. Validate interval and date inputs before saving.


## Asset Handover Tracking

Record asset handovers with the releasing person, receiving person, timestamp, condition, and relevant notes. Require confirmation from the responsible parties where the process calls for it, and retain the handover history for audits. Validate that the asset is eligible for transfer before changing its assigned custodian or location.


## Maintenance Downtime Reporting

Track downtime from the point an asset becomes unavailable until it is returned to service. Separate planned maintenance windows from unplanned breakdowns, record the cause and resolution, and calculate downtime using consistent timestamps. Use the history to identify recurring failures and assets with unusually high service interruptions.


## Maintenance Service-Level Tracking

Define response and resolution targets for maintenance requests according to priority and service agreement. Record the timestamps used for each target, identify paused periods consistently, and surface approaching or breached deadlines to the responsible team. Keep the target and actual duration visible in maintenance history for review.


## Spare Part Reorder Thresholds

Set reorder thresholds for frequently used spare parts using expected usage and replenishment lead time. Show current available stock separately from reserved quantities, and flag items that fall below their reorder point. Validate stock adjustments and avoid creating duplicate purchase requests for the same shortage.


## Asset Condition Assessment

Capture an asset's condition during inspection using a consistent set of condition states and supporting notes. Record the assessor and assessment date, preserve previous assessments for trend review, and trigger follow-up when a critical issue is found. Keep condition status distinct from operational availability.


## Asset Disposal and Retirement

Treat asset retirement as a controlled lifecycle transition with a reason, approval where required, and an effective date. Prevent retired assets from appearing in active maintenance queues while retaining their service and cost history. Record disposal or transfer details so reports can distinguish inactive assets from assets temporarily unavailable.
