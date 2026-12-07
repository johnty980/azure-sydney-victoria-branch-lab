# Saved Service Health alert configuration

**Recorded: 24 November 2026, Australia/Sydney.** The Service Health alert was created and listed as Enabled. Its saved Overview confirmed the subscription scope, filters and existing action group.

## Numbered lab workflow

Recorded sequence for this completed module. Resource reuse and scope are identified below.

### 5. Service Health alert configuration

Save a subscription Service Health rule with an email action group.

**Resources:** Reuse the main resource group and the owner's existing receiver.

1. Create ag-branchlab-health in the main resource group with Global region.
2. Add the email receiver and complete the receiver verification.
3. Confirm that the action group is Enabled and the receiver shows Verified.
4. Create alert-branchlab-service-health with the lab subscription as its scope.
5. Select Service health, all services, all regions and all four event types.
6. Attach the existing Global action group and save the rule with severity 4 - Verbose.
7. Open the saved rule, confirm Enabled and capture its configuration.

**Recorded outcome:** The rule was created and Enabled with the saved filters and a Verified receiver.

**Scope:** The recorded result covers the saved configuration and receiver verification.

[All lab workflows](lab-workflows.md)

| Field | Saved configuration |
|---|---|
| Rule | alert-branchlab-service-health |
| Resource group / region | rg-azure-branch-lab / Global |
| Scope | Lab subscription |
| Signal | Service health |
| Services / regions | All / All |
| Event types | All four: Service issue, Planned maintenance, Health advisories, Security advisory |
| Action group | ag-branchlab-health, Global, Enabled, 1 Email |
| Receiver | Existing owner-email showed Verified; address omitted |
| Severity | 4 — Verbose |
| State | Created and Enabled |

![Service Health alert rule listed as Enabled](screenshots/monitoring/07-service-health-rule-created-2026-11-24.jpg)

The rule-list image shows Enabled. Full filters and action-group selection were inspected separately in the saved Overview; some list columns are truncated. This records the saved alert configuration.

[Microsoft: create Service Health alerts](https://learn.microsoft.com/en-us/azure/service-health/alerts-activity-log-service-notifications-portal)
