# FleetOps

A declarative Salesforce application for managing fleet vehicles, repair requests, vendor assignments and warranty claims.

![Salesforce API](https://img.shields.io/badge/Salesforce_API-v66.0-00A1E0?logo=salesforce&logoColor=white)
![Flow](https://img.shields.io/badge/Automation-Salesforce_Flow-5A4FCF)
![Approvals](https://img.shields.io/badge/Process-Multi--step_Approval-1798C1)
![Declarative](https://img.shields.io/badge/Build-100%25_Declarative-2E844A)

## Contents

- [Overview](#overview)
- [Key features](#key-features)
- [Architecture](#architecture)
- [Data model](#data-model)
- [Implementation details](#implementation-details)
- [Security model](#security-model)
- [Project structure](#project-structure)
- [Installation and setup](#installation-and-setup)
- [Testing](#testing)
- [Known limitations](#known-limitations)
- [Planned improvements](#planned-improvements)
- [Author](#author)

## Overview

When a vehicle breaks down, someone has to record the problem, decide whether it is worth the cost, check the warranty and choose a vendor. FleetOps brings those steps together on the Salesforce Platform and routes each repair to the right approver.

It is designed for fleet managers, finance approvers, fleet auditors and the staff who report vehicle issues. Everything is built with configuration; there is no Apex or custom Lightning component.

## Key features

- **Guided issue reporting.** Two screen flows create a service request: one lets the user pick a vehicle, and the other starts from the vehicle's record page.
- **Warranty check while reporting.** The reporter sees whether the vehicle is under warranty before submitting.
- **Automatic approval submission.** A record-triggered flow submits each new request.
- **Conditional approval routing.** Warranty status, cost and vendor rating decide who reviews a request.
- **Calculated insights.** Formula fields provide a vehicle risk score, warranty status and an SLA breach flag.
- **Data quality rules.** Seven validation rules protect costs, dates, vendor choice and warranty claims.
- **Slack action.** The Vehicle record page includes the action that opens a Slack record channel.

## Architecture

```mermaid
flowchart TD
    User([Reporter]) --> F1[Screen flow: choose a vehicle]
    User --> F2[Screen flow: from the Vehicle page]
    F1 --> SR[(Service_Request__c)]
    F2 --> SR
    SR -->|created as New| Auto[Auto-submit flow]
    Auto --> M{Out of warranty<br/>or cost above 500?}
    M -->|No| OK[Vendor Assigned]
    M -->|Yes| S1[Fleet managers queue]
    S1 -->|Approved| F{Out of warranty<br/>and cost above 500?}
    F -->|No| OK
    F -->|Yes| S2[Finance Approvals queue]
    S2 -->|Approved| V{Vendor rating<br/>below 3?}
    V -->|Yes| S3[Fleet Auditors queue]
    V -->|No| OK
    S3 -->|Approved| OK
    S1 -->|Rejected| X[Cancelled]
    S2 -->|Rejected| X
    S3 -->|Rejected| X
```

## Data model

```mermaid
erDiagram
    Vehicle__c ||--o{ Vehicle_Assignment__c : "master-detail"
    Driver__c ||--o{ Vehicle_Assignment__c : "lookup"
    Vehicle__c ||--o{ Service_Request__c : "lookup"
    Vendor__c ||--o{ Service_Request__c : "lookup"
    Driver__c ||--o{ Service_Request__c : "reported by"
    Service_Request__c ||--o{ Warranty_Claim__c : "master-detail"
    Vehicle__c ||--o{ Warranty_Claim__c : "lookup"
```

| Object | Purpose |
|---|---|
| `Vehicle__c` | Vehicle details, mileage, warranty limits and risk score |
| `Driver__c` | Department, contact and licence details, with an optional link to a user |
| `Vehicle_Assignment__c` | Which driver has which vehicle, and when |
| `Vendor__c` | Repair vendors, their region and a reliability rating from 1 to 5 |
| `Service_Request__c` | A reported issue, its estimated cost and its approval status |
| `Warranty_Claim__c` | A claim raised against a service request |

## Implementation details

### Automation

| Component | Type | Purpose |
|---|---|---|
| `Flow_for_reporting_he_issue_in_fleet_opps` | Screen flow | Report an issue after choosing a vehicle |
| `Flow_t_report_the_vehicle_issue_in_the_record` | Screen flow | Report an issue from the Vehicle page |
| `Auto_Submit_Service_Request_For_Approval` | Record-triggered flow, after save | Submits new requests for approval |
| `Service_Request_Approval` | Approval process | Routes the request and updates its status |

### Business rules

| Rule | Behaviour |
|---|---|
| Vendor reliability | A request above 2,000 needs a vendor rated 3 or higher |
| Warranty claims | Blocked if the vehicle is not under warranty |
| Amounts | Estimated cost and claim amount must be above zero |
| Dates | Reported and claim dates cannot be in the future, and an assignment cannot end before it starts |

### Calculated fields

- **`Is_Under_Warranty__c`** is true when both the expiry date and the mileage limit have not been passed.
- **`Risk_Score__c`** adds two points for each year of age and one for every 10,000 of mileage.
- **`SLA_breach__c`** flags requests that stay in `Vendor Assigned` too long. The limit runs from 2 days for a vendor rated 5 up to 7 days for one rated 1 or not rated.

## Security model

| Control | Configuration |
|---|---|
| Roles | Fleet Director, with Fleet Manager and Fleet Auditor reporting to it |
| Queues | `Fleet_managers` and `Fleet_Auditors`, filled through roles |
| Permission set | `Permission_t_the_fleet_Opps` gives create, read and edit access to five objects, without delete |
| Organisation-wide defaults | Vehicle, Driver, Vendor and Service Request are Public Read/Write. Assignments and claims are controlled by their parent |

Approval locks the record so that only administrators can edit it during review.

## Project structure

```text
fleet-Opps/
└── force-app/main/default/
    ├── applications/         Fleet Ops Lightning app
    ├── approvalProcesses/    Service Request Approval
    ├── aiAuthoringBundles/   Agentforce agent scaffold
    ├── flexipages/           Record pages and utility bar
    ├── flows/                Two screen flows and one record-triggered flow
    ├── objects/              Six custom objects, fields and validation rules
    ├── permissionsets/       Application access
    ├── queues/ and roles/    Approval ownership
    ├── reportTypes/          Vehicles, requests and claims
    └── workflows/            Status updates used by the approval process
```

## Installation and setup

**Prerequisites:** [Salesforce CLI](https://developer.salesforce.com/tools/salesforcecli), Git, and a Developer Edition or sandbox org. The Slack action also needs Salesforce for Slack.

1. Clone the repository and authorize an org.

   ```bash
   git clone https://github.com/Yugendrarepo/fleet-Opps.git
   cd fleet-Opps
   sf org login web --alias fleetops-dev
   ```

2. Resolve the references that belong to the original org:

   | Reference | What to do |
   |---|---|
   | `Finance_Approvals` queue | Add a queue file modelled on `queues/Fleet_Auditors.queue-meta.xml` |
   | `Home_Page_Default4` | Remove this home page override from `applications/Fleet_Ops.app-meta.xml` |
   | `CEO` role | Create it, or change the parent role of `Fleet_Director` |
   | `flowtests/` | Exclude it: the flow it tests is not in the repository |
   | `aiAuthoringBundles/` and `Fleet_opps1811160758_Permissions` | Exclude them: they name an agent user from the original org |

   To exclude an item, add its path to `.forceignore`.

3. Validate, then deploy.

   ```bash
   sf project deploy start --dry-run --source-dir force-app --target-org fleetops-dev
   sf project deploy start --source-dir force-app --target-org fleetops-dev
   ```

4. Assign access, then add users to the three roles or queues.

   ```bash
   sf org assign permset --name Permission_t_the_fleet_Opps --target-org fleetops-dev
   ```

## Testing

The project has no Apex, so it has no Apex tests or code coverage. These manual checks cover the approval paths:

| Scenario | Expected result |
|---|---|
| Under warranty, cost 300 | Approved automatically |
| Under warranty, cost 800 | Fleet manager approval only |
| Out of warranty, cost 300 | Fleet manager approval only |
| Out of warranty, cost 800 | Fleet manager, then finance |
| Out of warranty, cost 800, vendor rated 2 | Fleet manager, finance, then auditors |
| Cost 2,500, vendor rated 2 | Save blocked |

The expected results come from the approval and validation metadata. No test run is recorded in the repository.

## Known limitations

- The screen flows do not ask for a vendor, although final approval sets the status to `Vendor Assigned`.
- The low-rating review applies only to requests that also needed finance approval.
- The permission set does not cover `Vehicle_Assignment__c` or any tabs.
- The Agentforce bundle is a generated starting point with no FleetOps topics or actions yet.

## Planned improvements

These are ideas and are **not implemented**:

- Capture or assign a vendor before final approval.
- Tighten organisation-wide defaults and add sharing rules by role.
- Add reports and dashboards for repair cost and SLA performance.
- Give the agent topics for reporting issues and checking request status.

## Author

**Yugendra** · [GitHub](https://github.com/Yugendrarepo)
