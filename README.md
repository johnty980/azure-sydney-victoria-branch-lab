# ☁️ Sydney and Victoria Azure Infrastructure Lab

![Sydney and Victoria Azure Infrastructure Lab](./Azure_Infrastructure_Preview.png)

![ Microsoft Azure ](https://img.shields.io/badge/Microsoft%20Azure-0078D4) ![ Linux ](https://img.shields.io/badge/Linux-363636) ![ Networking ](https://img.shields.io/badge/Networking-006B75) ![ Cloud Infrastructure ](https://img.shields.io/badge/Cloud%20Infrastructure-5C2D91)

## Project Overview

I built a four-VM Azure lab to model a Sydney and Victoria branch network, with separate Tech and Management subnets at each site.

## Project Objectives

- Connect both sites and verify which traffic the network security rules allow or deny.
- Test what Tech and Management users can do with Azure role assignments.
- Practise monitoring, backup, restore and resource cleanup.

## Lab documentation

- [Architecture Diagram](#initial-network-diagram)
- [Technologies Used](#skills-i-practised)
- [Implementation Workflow](#numbered-lab-workflows)
- [Configuration Screenshots](#backup-and-private-storage-evidence)
- [Cost Management and Resource Cleanup](#cleanup)

## Testing and Validation

My connectivity tests confirmed that Management could reach Tech at each site and that Sydney Tech could reach Victoria Tech after peering. The rules blocked Sydney Tech from reaching the Management VMs.

## Troubleshooting

I used the expected allow and deny results to compare traffic direction and identify where outbound network security rules applied.

## Lessons Learned

VNet peering provided connectivity between sites. Network security rules and Azure RBAC controlled two different things: traffic between workloads and what users could do with Azure resources.

## Related Azure projects

- [Azure Container Apps Deployment and Rollback Lab](https://github.com/johnty980/azure-container-apps-lab)
- [Family Trip Budget on Azure](https://github.com/johnty980/azure-family-trip-budget)


*Project overview and completed results*

Personal hands-on project, November–December 2026. I completed the selected lab tests on 2 December 2026.

## What the project is about

I built a small Azure environment representing two cloud branches, one in Sydney and one in Victoria. Each branch had a Tech VM and a Management VM on separate private subnets. My goal was to control which departments could communicate, limit resource-management access by role and scope, and practise storage, recovery and secure remote access.

I configured the resources through the Azure Portal and used Ubuntu terminal commands and Windows PowerShell to check the results. After completing the lab, I saved the evidence and removed the lab resources.

## Recorded VM inventory

| VM | Azure region | Private IP | VM size |
|---|---|---|---|
| Sydney Tech | Australia East | 10.10.10.101 | B2ats_v2 |
| Sydney Management | Australia East | 10.10.20.101 | B2ats_v2 |
| Victoria Tech | Australia Southeast | 10.20.10.101 | D2as_v5 |
| Victoria Management | Australia Southeast | 10.20.20.101 | D2as_v5 |

All four VMs used Ubuntu 24.04 LTS, private addressing and 64 GiB Premium SSD OS disks. I used Bastion Developer in each VNet to administer the VMs.

## Skills I practised

- Virtual networks, subnets and global VNet peering.
- Subnet NSGs and guest firewall controls.
- Microsoft Entra ID and scoped Azure RBAC.
- Azure health views, VM metrics and Service Health alert configuration.
- Azure Policy, tags and resource locks.
- Blob Storage and Azure Files.
- Managed identities, private endpoints and Private DNS.
- Azure Backup and file recovery.
- Microsoft Entra-authenticated OpenVPN point-to-site access.

## Initial network diagram

![Initial Sydney and Victoria branch network](docs/diagrams/initial-network-baseline.png)

This diagram shows the network I built before adding the Storage, Backup and VPN exercises.

### Department policy for new HTTPS requests

| Request | Policy |
|---|---|
| Local Management to local Tech | Allow |
| Tech to Management | Deny |
| Same department across regions | Allow through global peering |
| Different departments across regions | Deny |

All 16 expected connectivity outcomes matched the department policy. I saved three full tester outputs and confirmed the Victoria Tech run. I also confirmed four outbound NSG deny evaluations. The network report includes the test matrix and evidence details. [Network results](docs/network-results.md).

## Completed modules and design

| Module | What I completed |
|---|---|
| Network and RBAC | Four private VMs, peering and department controls, scoped group roles, VM power-control checks and group-membership access restoration. |
| Monitoring | VM health, CPU and network observations. A Service Health rule created and Enabled with saved filters, a Global action group and a Verified receiver. |
| Policy and Storage | Tag compliance, scoped Policy assignment and Delete-lock checks. Blob and Files operations, data roles, read-only SAS access and soft-delete recovery. |
| Backup, DNS and VPN | A completed VM backup and recovered-file checksum match, private Blob DNS and managed-identity reads, and Sydney P2S access with private HTTPS returning HTTP 200. |

![Completed VPN, private Blob and backup recovery paths](docs/diagrams/completed-extension-paths.png)

I tested these three extension paths separately. For file recovery, I attached the recovered disk to the existing VM and read the recovery marker from it.

## Backup and private storage evidence

### Backup and file recovery

![Completed Configure backup and Backup jobs](docs/screenshots/closeout/backup-completed.png)

Both Configure backup and Backup reached Completed. My first on-demand backup took 00:41:14.

I mounted the recovered ext4 partition read-only with `ro,noload`. The recovery marker's SHA-256 matched the value I recorded before backup. I then unmounted the filesystem, detached the temporary disk and stopped the VM.

```text
fb6e51f9ed0a86e889eb94ffb6137748f71afa76432182445208be021f2cdd41
```

My validation covered backup completion and recovered-file integrity. I did not perform a separate restored-VM boot or service test because my Australia East vCPU quota was 4/4. [Backup and recovery results](docs/backup-recovery-results.md).

### Private Blob access

![Private DNS address and successful authenticated Blob read](docs/screenshots/closeout/private-blob-read.png)

The Blob hostname resolved to private endpoint address `10.10.30.4`. I used Sydney Management's managed identity with a container-scoped Storage Blob Data Reader role to read the sample Blob.

The reads returned HTTP 200 before and after I saved public network access as Disabled. My PC then showed a network-related 403. I did not capture a fresh same-account PC read immediately before changing that setting. [Private DNS and Blob access results](docs/private-dns-results.md).

## Sydney VPN evidence

![Azure VPN Client connected to Sydney using Microsoft Entra ID](docs/screenshots/closeout/vpn-connected-redacted.png)

Azure VPN Client showed Connected with Microsoft Entra ID authentication, VPN address `10.99.0.2` and the Sydney routes.

My Windows `Test-NetConnection` check to `10.10.10.101` on port 443 showed interface `vnet-sydney`, source address `10.99.0.2` and `TcpTestSucceeded` as True.

The HTTPS request returned `HTTP/1.0 200 OK` with this response.

```json
{
  "vm": "vm-sydney-tech",
  "department": "tech",
  "private_ip": "10.10.10.101",
  "client_ip": "10.99.0.2",
  "tls": true
}
```

The matching client address showed that the request reached the VM through my VPN connection.

I kept CA and endpoint-name verification in the successful request. I used the certificate name `vm-sydney-tech`, mapped it to the private IP for that request with `--resolve`, and used best-effort revocation checking. Unavailable revocation information remained unverified.

I completed the VPN test for Sydney and decided to skip Victoria transit and the extra Management-deny test. Site Recovery, IPsec/BGP and NAT were outside the completed scope. [Sydney VPN results](docs/vpn-p2s-results.md).

### Screenshots

The repository includes ten screenshots of the lab results. Personal identifiers have been cropped or covered where needed. The diagrams explain the recorded configuration, and the screenshots show the results from the lab sessions. [Evidence index](docs/evidence-index.md).

## Cleanup

On 2 December 2026, I deleted the Backup data, Recovery Services vault and all four lab resource groups. During my final resource review, I found a restore-point collection, an old public IP and an old NSG, which I also removed.

I removed the lab test users and groups and checked that no lab Policy assignments remained. I intentionally kept three shared Network Watcher instances. I confirmed the final removals during cleanup, without taking another post-deletion screenshot.

I chose to skip the final cost review. Permanent soft-delete purge and a zero final bill were not verified. [Cleanup record](docs/cleanup.md).

## Project summary

I built a two-region Azure branch lab with four private Ubuntu VMs. I separated departments with subnets and NSG/guest rules, tested the expected HTTPS matrix and scoped management roles to the Tech VMs. I then completed storage permissions and recovery, private Blob access through DNS and managed identity, backup file recovery by checksum, and Microsoft Entra-authenticated VPN access from my PC.

For Service Health, I created and enabled the rule with its saved configuration and checked that the receiver showed Verified. Email delivery and incident firing were not verified.

## Project documents

| Document | Contents |
|---|---|
| [Project overview](docs/Sydney_Victoria_Project_Overview.pdf) | The original overview with diagrams and selected screenshots. |
| [Architecture](docs/architecture.md) | Initial network and completed extension paths. |
| [Network results](docs/network-results.md) | HTTPS test matrix, terminal outputs and NSG evaluations. |
| [Identity and RBAC](docs/entra-rbac-results.md) | Groups, role scopes and access checks. |
| [Monitoring](docs/monitoring-results.md) | Health, CPU and network observations. |
| [Service Health alert](docs/alert-session-2026-11-24.md) | Saved alert and action-group configuration. |
| [Azure Policy](docs/policy-results.md) | Tags, compliance, Policy and lock checks. |
| [Blob Storage and Azure Files](docs/storage-results.md) | Data operations, permissions, SAS access and recovery. |
| [Backup and recovery](docs/backup-recovery-results.md) | Backup completion and recovered-file verification. |
| [Private DNS](docs/private-dns-results.md) | Private name resolution and managed-identity Blob access. |
| [Sydney P2S VPN](docs/vpn-p2s-results.md) | Client connection, TCP check and private HTTPS result. |
| [Cleanup](docs/cleanup.md) | Resource cleanup sequence and recorded outcomes. |

## Numbered lab workflows

These workflows show the sequence I followed for each lab, including the resources I created or reused. The linked result reports contain the detailed observations and evidence.

### 1. Resource groups, networks and virtual machines

Build two private Azure branches with separate Tech and Management networks.

**Resources** — The original administrator and the planned Sydney/Victoria address ranges.

1. Create the main resource group, rg-azure-branch-lab.
2. Create vnet-sydney in Australia East with address space 10.10.0.0/16.
3. Create Sydney Tech 10.10.10.0/24 and Management 10.10.20.0/24 subnets.
4. Create vnet-victoria in Australia Southeast with address space 10.20.0.0/16.
5. Create Victoria Tech 10.20.10.0/24 and Management 10.20.20.0/24 subnets.
6. Create four department NSGs, configure the intended rules and associate each with its subnet.
7. Create one private Ubuntu VM per subnet, using the recorded regional VM sizes.
8. Set the four static private addresses ending in .101 and configure automatic shutdown.
9. Configure Bastion Developer access in each VNet, connect to the VMs and check their guest setup and HTTPS service.

**Result** — Four private Ubuntu VMs and their subnet controls were built and recorded.

**Scope** — The actual Victoria sizes were D2as_v5. Sydney used B2ats_v2.

[Detailed results](docs/portal-build-notes.md)

### 2. Global peering and connectivity tests

Connect the two regions and validate the department HTTPS policy.

**Resources** — Reuse both VNets, all four VMs, the NSGs and the private TLS setup.

1. Record the expected allow/deny matrix for the four source and destination VMs.
2. Configure and review department rules in the subnet NSGs and guest iptables.
3. Create the Sydney-to-Victoria and Victoria-to-Sydney peering connections.
4. Check that both peering directions show Connected.
5. Run the linked HTTPS tester from each VM using the lab CA.
6. Compare all 16 outcomes with the expected department policy.
7. Use Network Watcher IP flow verify for the four cross-department outbound deny cases.
8. Save the outputs and my observations, then stop/deallocate the VMs.

**Result** — All 16 outcomes matched. I also confirmed four NSG deny evaluations.

**Scope** — I saved three full tester outputs and confirmed the Victoria Tech run.

[Detailed results](docs/network-results.md)

### 3. Microsoft Entra ID and Azure RBAC

Control VM management through group membership and resource-scoped roles.

**Resources** — Reuse the main resource group, existing VMs and original administrator.

1. Check the tenant licence and the administrator's directory and Azure permissions.
2. Create the lab-tech and lab-management test users.
3. Create the Tech Operators and Management Readers security groups and add their users.
4. Assign Reader to both groups at the main resource-group scope.
5. Assign Virtual Machine Contributor to Tech Operators on the two Tech VM resources.
6. Sign in as each test user and review the effective roles and VM power controls.
7. Verify Tech start/stop access and the recorded disabled controls on restricted resources.
8. Remove Tech group membership, refresh the test session and compare access with the administrator.
9. Restore membership, refresh the session and confirm Sydney Tech start/stop access returns.
10. Save the observations and return the VMs to Stopped (deallocated).

**Result** — I confirmed the scoped VM power controls and restored access through group membership.

**Scope** — Virtual Machine Contributor is a broad role restricted here by VM resource scope.

[Detailed results](docs/entra-rbac-results.md)

### 4. Azure health and VM metrics

Observe service health, VM resource health and host metrics.

**Resources** — Reuse the subscription and Sydney Tech VM as the monitoring scopes.

1. Open Service Health and select the recorded subscription and filters.
2. Review the current service-issue view and save the observation.
3. Open Sydney Tech Resource Health and review its availability history.
4. Open Metrics with the Virtual Machine Host namespace.
5. Select Percentage CPU, Avg, last 30 minutes and one-minute granularity.
6. Select Network In Total, Sum, using the same time range and granularity.
7. Capture both charts with their metric settings and displayed legends.
8. Record the end-of-session VM power state.

**Result** — Health observations and CPU/network metric screenshots were saved.

**Scope** — The charts show point-in-time observations. Network In does not identify an individual traffic source.

[Detailed results](docs/monitoring-results.md)

### 5. Service Health alert configuration

Save a subscription Service Health rule with an email action group.

**Resources** — Reuse the main resource group and my existing email receiver.

1. Create ag-branchlab-health in the main resource group with Global region.
2. Add the email receiver and complete the receiver verification.
3. Confirm that the action group is Enabled and the receiver shows Verified.
4. Create alert-branchlab-service-health with the lab subscription as its scope.
5. Select Service health, all services, all regions and all four event types.
6. Attach the existing Global action group and save the rule with severity 4 - Verbose.
7. Open the saved rule, confirm Enabled and capture its configuration.

**Result** — The rule was created and Enabled with the saved filters and a Verified receiver.

**Scope** — My recorded result covers the saved alert configuration and Verified receiver.

[Detailed results](docs/alert-session-2026-11-24.md)

### 6. Azure Policy, tags and Delete lock

Review tag compliance and practise scoped governance in a disposable sandbox.

**Resources** — Reuse the main lab for tag review. Create a separate Policy sandbox resource group.

1. Assign the tag requirement at the main resource-group scope with DoNotEnforce.
2. Review compliance and record the initial evaluation.
3. Save Environment=Lab and Project=BranchLab tags on Sydney Tech, preserving its purpose tag.
4. Review the VM's later compliance result.
5. Create rg-branchlab-policy-sandbox and scope Allowed locations to Australia East.
6. Create the allowed VNet in Australia East and record the deployment outcome.
7. Record the intended blocked deployment's policy-violation validation result and its attribution limit.
8. Add a Delete lock to the disposable VNet and observe the deletion-protection check.
9. Remove the lock, delete the test VNet and complete the sandbox cleanup.

**Result** — Tag correction, VM compliance, lock protection and sandbox cleanup were recorded.

**Scope** — The generic policy-violation capture does not identify the responsible assignment by itself.

[Detailed results](docs/policy-results.md)

### 7. Blob Storage and data access

Store a sample Blob and test data permissions, SAS access and recovery.

**Resources** — Reuse the lab users/groups. Create a dedicated Storage resource group and account.

1. Create rg-branchlab-storage in Australia East.
2. Create a Standard/LRS StorageV2 account with secure transfer, TLS 1.2 and anonymous access disabled.
3. Enable seven-day Blob and container soft delete.
4. Create branchlab-docs and upload the known sample file as the administrator.
5. Assign the recorded Blob data roles, including container-scoped Tech Blob Data Reader.
6. Check Tech download, Tech upload denial and the Management-context data-list denial.
7. Generate the short-lived read-only HTTPS SAS and verify the sample text loads.
8. Upload and soft-delete a disposable recovery-test Blob.
9. Undelete that Blob and confirm the restored text matches.
10. Save the successful results and retain the account for Files and private-access exercises.

**Result** — Blob operations, supported access controls, SAS read and soft-delete recovery completed.

**Scope** — SAS expiry and write-denial tests were not separately established.

[Detailed results](docs/storage-results.md)

### 8. Azure Files Portal operations

Create an SMB Classic share and verify Portal upload/download content.

**Resources** — Reuse rg-branchlab-storage and the existing StorageV2 account.

1. Open the existing account's classic file shares and create branchlab-share.
2. Select the recorded Transaction optimized tier and seven-day share soft delete.
3. Open Browse using the administrator's Access key authorization.
4. Upload the same sample file and confirm the 38 B listing and upload success.
5. Download the file and confirm its text matches the original sample.
6. Save the share settings and successful data-operation evidence.

**Result** — The Portal upload and listing succeeded. I downloaded the file and confirmed its text matched.

**Scope** — Windows SMB mounting and identity-based SMB login were outside the completed scope.

[Detailed results](docs/storage-results.md)

### 9. Azure Backup and file recovery

Complete a VM backup and recover a file with an exact checksum match.

**Resources** — Reuse Sydney Tech, its network and private administration access.

1. Create the backup resource group, rg-branchlab-backup-sydney.
2. Create rsv-branchlab-backup-syd, a Recovery Services vault in Australia East.
3. Create bp-branchlab-daily as a Standard Azure Virtual Machine backup policy.
4. Connect to Sydney Tech through Bastion, create the recovery marker and record its SHA-256 and service state.
5. Enable backup for Sydney Tech and confirm Configure backup completes.
6. Start the first backup and follow snapshot, transfer and validation through Backup Jobs to Completed.
7. Prepare rg-branchlab-restore and vnet-branchlab-restore with address space 10.40.0.0/16.
8. Prepare its default 10.40.0.0/24 and restore 10.40.10.0/24 subnets.
9. Prepare the staging storage account and select the completed backup's recovery point.
10. Choose Create new and Restore disks, targeting the restore group and staging account.
11. Attach the recovered disk copy to the existing Sydney Tech VM.
12. Identify the recovered ext4 partition and mount it read-only with ro,noload.
13. Read the recovered marker and compare its complete SHA-256 with the pre-backup value.
14. Unmount the recovered filesystem, detach the temporary disk and stop the source VM.
15. Record the completed file recovery and the later backup-data/vault/resource cleanup.

**Result** — The backup completed and the recovered marker matched its original checksum exactly.

**Scope** — I prepared the restore VNet for a separate VM restore, but the regional quota was 4/4. I verified the file using a recovered disk attached to the existing VM.

[Detailed results](docs/backup-recovery-results.md)

### 10. Private DNS and managed-identity Blob access

Resolve the Blob hostname privately and read data after public access is disabled.

**Resources** — Reuse Sydney Management, vnet-sydney, the Storage account and the existing sample Blob.

1. Create snet-private-endpoints in vnet-sydney with address range 10.10.30.0/24.
2. Enable Sydney Management's system-assigned managed identity.
3. Assign that identity Storage Blob Data Reader on branchlab-docs.
4. Create the Blob private endpoint in the new subnet and verify Succeeded and Approved.
5. Integrate privatelink.blob.core.windows.net and check the Sydney VNet link and 10.10.30.4 record.
6. Allow Management outbound TCP 443 to 10.10.30.4/32 at priority 240.
7. From Sydney Management, resolve the normal Blob hostname and perform the managed-identity read.
8. Save Public network access as Disabled on the Storage account.
9. Repeat the private read, record the PC denial and save the actual observations.
10. Stop the original VMs after the session and record the later final cleanup.

**Result** — Private DNS returned 10.10.30.4 and Blob reads returned HTTP 200 before and after restriction.

**Scope** — A fresh same-admin PC read immediately before the toggle was not separately captured.

[Detailed results](docs/private-dns-results.md)

### 11. Sydney point-to-site VPN

Connect the Windows PC to Sydney and verify private Tech HTTPS through the VPN.

**Resources** — Reuse vnet-sydney, Sydney Tech, the main lab group and the recorded CA certificate file.

1. Prepare GatewaySubnet in vnet-sydney with the observed 10.10.254.0/27 range.
2. Create vpngw-branchlab-sydney in Australia East with VpnGw1AZ, VPN and Route-based settings.
3. Open Point-to-site configuration and set address pool 10.99.0.0/24.
4. Select OpenVPN (SSL), Microsoft Entra ID and the recorded tenant/audience/issuer values.
5. Save the P2S configuration and obtain the gateway-specific VPN client package.
6. Import its AzureVPN XML profile into Azure VPN Client and connect with the tested account.
7. Record Connected, VPN address 10.99.0.2 and the displayed Sydney routes.
8. Run the PC TCP 443 check to Sydney Tech and record its VPN interface and source address.
9. Use the successful CA/name-verifying HTTPS command with per-request --resolve and best-effort revocation.
10. Save HTTP 200 and the server-observed VPN client address, then close testing for cleanup.

**Result** — Sydney Tech returned HTTP 200 with client_ip 10.99.0.2 and tls true.

**Scope** — Unavailable revocation status was unverified. I skipped Victoria and extra Management-deny testing.

[Detailed results](docs/vpn-p2s-results.md)

### 12. Final cleanup and documentation

Close the lab resources and preserve the completed project evidence.

**Resources** — Use the saved evidence and review ownership of the original and extension resources.

1. Finish the successful Sydney VPN session and save its result evidence.
2. Review the resource inventory and the temporary gateway/public-IP state.
3. Delete the protected Backup data and the Recovery Services vault through the chosen Portal route.
4. Remove the four reviewed lab resource groups and resolve their remaining child-resource dependencies.
5. Review All resources for project leftovers outside those groups.
6. Remove the identified restore-point collection, old public IP and old NSG.
7. Retain the three shared Network Watcher instances intentionally.
8. Remove the two lab test users and groups, then confirm no lab Policy assignments remain.
9. Finalize the evidence, CV section, diagrams and GitHub documentation from confirmed outcomes.

**Result** — I confirmed the resource and test-identity removals and checked that no lab Policy assignments remained.

**Scope** — I skipped the final cost review. Permanent soft-delete purge and a zero final bill were unverified.

[Detailed results](docs/cleanup.md)

