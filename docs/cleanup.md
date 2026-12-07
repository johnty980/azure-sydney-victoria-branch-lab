# Completed lab cleanup record

**Closed 2 December 2026, Australia/Sydney, from operator confirmations.** The documented lab tests are finished. The cleanup confirmations below establish the reported resource removals; they are not a claim of independently inspected final billing or permanent retention purge.

| Item | Final recorded outcome |
|---|---|
| rg-branchlab-backup-sydney | Deleted, operator-confirmed |
| rg-branchlab-storage | Deleted, operator-confirmed |
| rg-branchlab-restore | Deleted, operator-confirmed |
| rg-azure-branch-lab | Deleted, operator-confirmed |
| Backup data and Recovery Services vault | Deleted, operator-confirmed |
| Outside-group restore-point collection | Removed after the All resources review, operator-confirmed |
| Old public IP and NSG from the outside-group inventory | Removed, operator-confirmed |
| Lab test users and security groups | Removed, operator-confirmed |
| Lab Policy assignments | No lab policies remaining, operator-confirmed |
| Three Network Watcher instances | Intentionally retained as shared regional services |
| Final cost review | Skipped at the owner's request |

The reviewed groups contained the original four VMs and disks, NICs, VNets, NSGs, Bastions, monitoring configuration, Storage/private-access resources, staging account, recovered disk and recovery network. The named temporary VPN gateway and public IP were absent from the earlier supplied inventory. The recovery filesystem was unmounted and its temporary disk detached before the broader resource cleanup.

The All resources capture was taken before the final outside-group deletions. Their subsequent removal and the identity/Policy outcomes are operator confirmations. No new post-deletion screenshot, permanent soft-delete purge result or zero final bill is asserted. Deletion of any empty service-created resource-group containers was not separately evidenced.

The pre-deletion vault report showed 14-day soft-delete retention. Resource deletion and retained soft-delete state are separate concepts; this project does not claim a verified retention purge. No further cost check or lab action is requested for final documentation.

## Numbered lab workflow

Recorded sequence for this completed module. Resource reuse and scope are identified below.

### 12. Final cleanup and documentation

Close the lab resources and preserve the completed project evidence.

**Resources:** Use the saved evidence and review ownership of the original and extension resources.

1. Finish the successful Sydney VPN session and save its result evidence.
2. Review the resource inventory and the temporary gateway/public-IP state.
3. Delete the protected Backup data and the Recovery Services vault through the chosen Portal route.
4. Remove the four reviewed lab resource groups and resolve their remaining child-resource dependencies.
5. Review All resources for project leftovers outside those groups.
6. Remove the identified restore-point collection, old public IP and old NSG.
7. Retain the three shared Network Watcher instances intentionally.
8. Remove the two lab test users and groups, then confirm no lab Policy assignments remain.
9. Finalize the evidence, CV section, diagrams and GitHub documentation from confirmed outcomes.

**Recorded outcome:** Requested active-resource, identity and Policy cleanup outcomes were operator-confirmed.

**Scope:** Cost review was skipped at user request. Permanent soft-delete purge and a zero final bill were unverified.

[All lab workflows](lab-workflows.md)

## References

- [Microsoft: resource-group deletion](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/delete-resource-group)
- [Microsoft: Backup secure defaults and retention](https://learn.microsoft.com/en-us/azure/backup/secure-by-default)
