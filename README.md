# FleetOps

FleetOps is a Salesforce application for managing vehicles, drivers, service requests, vendors, assignments, and warranty claims. It demonstrates declarative Salesforce development through custom data models, validation rules, flows, approval automation, roles, queues, and Lightning record pages.

## Highlights

- Custom FleetOps objects: Vehicle, Driver, Vendor, Vehicle Assignment, Service Request, and Warranty Claim.
- Automated service-request reporting and approval flows.
- Validation rules that protect service and warranty data quality.
- Role-based queues, sharing rules, permissions, and FleetOps navigation.
- Salesforce Slack record-channel actions on Vehicle and Service Request pages for in-context collaboration.

## Project structure

- `force-app/main/default/objects` — custom objects, fields, validation rules, and list views.
- `force-app/main/default/flows` — process automation.
- `force-app/main/default/layouts`, `flexipages`, and `tabs` — user experience configuration.
- `force-app/main/default/permissionsets`, `roles`, `queues`, and `sharingRules` — access controls.

## Deploy

Install the Salesforce CLI, authenticate to a non-production org, then deploy the source:

```bash
sf org login web --alias fleetops-dev
sf project deploy start --source-dir force-app --target-org fleetops-dev
```

This repository intentionally excludes unrelated standard metadata retrieved from the source org.
