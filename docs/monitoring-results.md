# Health, metrics and alert configuration

**Recorded: 23–24 November 2026, Australia/Sydney.** Completed observations cover Service Health, Resource Health, VM host metrics, an email action group and an Enabled Service Health rule.

## Numbered lab workflow

Recorded sequence for this completed module. Resource reuse and scope are identified below.

### 4. Azure health and VM metrics

Observe service health, VM resource health and host metrics.

**Resources:** Reuse the subscription and Sydney Tech VM as the monitoring scopes.

1. Open Service Health and select the recorded subscription and filters.
2. Review the current service-issue view and save the observation.
3. Open Sydney Tech Resource Health and review its availability history.
4. Open Metrics with the Virtual Machine Host namespace.
5. Select Percentage CPU, Avg, last 30 minutes and one-minute granularity.
6. Select Network In Total, Sum, using the same time range and granularity.
7. Capture both charts with their metric settings and displayed legends.
8. Record the end-of-session VM power state.

**Recorded outcome:** Health observations and CPU/network metric screenshots were saved.

**Scope:** The charts show point-in-time observations. Network In does not identify an individual traffic source.

[All lab workflows](lab-workflows.md)

## Health observations

Service Health showed **No active service issues** under the captured filters: Scope All, lab subscription selected, Region 2 of 59 selected, Service All, Event level All and Event tags All. The two region names were collapsed in that capture; this is a point-in-time result under those filters.

Sydney Tech Resource Health history showed **Unavailable: Stopping and deallocating (Customer Initiated)**. The explanation attributed the shutdown to an authorized user/process and said no other action was required. This identifies the cause of that history event; it does not establish a platform outage or a current power-state poll.

## VM host metrics

| Setting | CPU chart | Network chart |
|---|---|---|
| Scope | vm-sydney-tech | vm-sydney-tech |
| Namespace | Virtual Machine Host | Virtual Machine Host |
| Metric | Percentage CPU | Network In Total |
| Aggregation | Avg | Sum |
| Range / granularity | Last 30 minutes / 1 minute | Last 30 minutes / 1 minute |
| Displayed legend | 2.3630% | 484.3 KiB |

![Sydney Tech Percentage CPU](screenshots/monitoring/03-sydney-tech-cpu.png)

The CPU figure preserves the displayed settings and legend. Dotted chart segments are not interpreted as continuous observed samples.

![Sydney Tech Network In Total](screenshots/monitoring/04-sydney-tech-network-in.png)

The network figure shows incoming byte volume; it does not identify the traffic source or prove an individual application flow.

## Paused VM state

After the charts were captured on 23 November, the operator confirmed all four VMs stopped/deallocated. A supplied VM list supported this result with four stopped/deallocated rows and no public IPs; several columns were truncated. This is the recorded end-of-session state.

## Email action group

The recorded group is **ag-branchlab-health**, short name **branchhealth**, in **rg-azure-branch-lab**. The list shows Enabled with 1 Email. Its live Overview on 24 November showed Global and the existing receiver Verified.

![Enabled action group with one email receiver](screenshots/monitoring/06-action-group-created.png)

## Service Health rule

**alert-branchlab-service-health** was created and verified Enabled on 24 November. It covers the lab subscription, all services, all regions and all four Service Health event types; the existing Global action group is attached. See the [saved configuration and rule image](alert-session-2026-11-24.md).

## Microsoft references

- [VM monitoring](https://learn.microsoft.com/en-us/azure/virtual-machines/monitor-vm)
- [Resource Health](https://learn.microsoft.com/en-us/azure/service-health/resource-health-overview)
- [Action groups](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/action-groups)
- [Service Health alert creation](https://learn.microsoft.com/en-us/azure/service-health/alerts-activity-log-service-notifications-portal)
