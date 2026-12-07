# Azure Policy, tags and a Delete lock

**Recorded: 24 November 2026, Australia/Sydney.** The governance exercise used a non-enforcing tag review on the original lab and a disposable location-policy/lock sandbox. Results below distinguish captured settings, observed outcomes and operator-confirmed cleanup.

## Numbered lab workflow

Recorded sequence for this completed module. Resource reuse and scope are identified below.

### 6. Azure Policy, tags and Delete lock

Review tag compliance and practise scoped governance in a disposable sandbox.

**Resources:** Reuse the main lab for tag review. Create a separate Policy sandbox resource group.

1. Assign the tag requirement at the main resource-group scope with DoNotEnforce.
2. Review compliance and record the initial evaluation.
3. Save Environment=Lab and Project=BranchLab tags on Sydney Tech, preserving its purpose tag.
4. Review the VM's later compliance result.
5. Create rg-branchlab-policy-sandbox and scope Allowed locations to Australia East.
6. Create the allowed VNet in Australia East and record the deployment outcome.
7. Record the intended blocked deployment's policy-violation validation result and its attribution limit.
8. Add a Delete lock to the disposable VNet and observe the deletion-protection check.
9. Remove the lock, delete the test VNet and complete the sandbox cleanup.

**Recorded outcome:** Tag correction, VM compliance, lock protection and sandbox cleanup were recorded.

**Scope:** The generic policy-violation capture does not identify the responsible assignment by itself.

[All lab workflows](lab-workflows.md)

## Tag review on the original lab

| Item | Recorded result |
|---|---|
| Assignment | branchlab-environment-tag-review |
| Scope | rg-azure-branch-lab |
| Built-in definition | Require a tag and its value on resources |
| Version | 1.*.* |
| Assignment enforcement | DoNotEnforce |
| Definition effect | Deny |
| First RG evaluation | 0 compliant and 22 non-compliant resources |
| Resource corrected | vm-sydney-tech |
| Saved VM tags | Environment=Lab; Project=BranchLab; existing purpose=azure-branch-learning preserved |
| Later VM result | Compliant; 0 non-compliant policies out of 1 |
| Evaluation time | 24 November 2026, 5:49:21 pm AEDT |

![Saved tags on Sydney Tech](screenshots/policy/01-sydney-tech-tags.png)

The tag image shows No changes and the saved tag values. The separate resource-compliance capture showed the later Compliant result. That result is for this VM and this one requirement; no updated overall resource-group count is inferred. The Deny definition effect is distinct from the assignment's DoNotEnforce setting.

## Sandbox location policy

The final **Allowed locations** assignment was scoped to **rg-branchlab-policy-sandbox**, with version 1.*.*, enforcement Default, **Australia East** as the allowed location, **Deny** as the effect and no exclusions.

An allowed VNet, **vnet-policy-allowed**, was created in the sandbox in Australia East with address space **10.60.0.0/16**, Azure-provided DNS and Environment=Lab / Project=BranchLab tags. Its Overview reported **2 subnets**; subnet names/prefixes are not inferred. Firewall, DDoS and peering capability cards were Not configured.

![VNet deployment validation reporting a policy violation](screenshots/policy/02-policy-violation-validation.png)

The intended blocked-deployment capture reports validation stopped because of a **policy violation**. It does not display the responsible assignment, target region, resource group or resource name, so it establishes a policy-violation block without independently attributing it to the sandbox location assignment.

## Delete-lock protection and cleanup

![Delete lock on the disposable VNet](screenshots/policy/03-delete-lock.png)

The captured lock is **branchlab-delete-demo**, type **Delete**, scoped to **vnet-policy-allowed**, with notes **Policy lab deletion-protection exercise**. The Portal separately refused deletion because the VNet had a lock. This was the expected protection check.

The operator then confirmed **Test VNet deleted**, followed by **Policy cleanup done — sandbox deleted**. These cleanup results are operator-confirmed. The main tag-review assignment was retained at the Policy session closeout. Deletion of the original lab group was later operator-confirmed on 2 December. The final 2 December review reported no remaining lab Policy assignments by operator confirmation.

## What this demonstrates

- Configuration compliance and a resource-specific tag correction.
- The distinction between a definition effect and assignment enforcement.
- A location assignment limited to a disposable resource group.
- Delete-lock protection, followed by removal of the disposable test resources.

## Microsoft references

- [Policy assignment through the Portal](https://learn.microsoft.com/en-us/azure/governance/policy/assign-policy-portal)
- [Assignment versions and enforcement mode](https://learn.microsoft.com/en-us/azure/governance/policy/concepts/assignment-structure)
- [Policy compliance evaluation](https://learn.microsoft.com/en-us/azure/governance/policy/how-to/get-compliance-data)
- [Resource locks](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/lock-resources)
