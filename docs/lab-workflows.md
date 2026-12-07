# Numbered workflows for each lab

Numbered workflow summaries added 3 December 2026, Australia/Sydney. They describe the completed lab work and its recorded results. Each module identifies the resources reused or created. The detailed result reports retain the evidence and scope limits.

## 1. Resource groups, networks and virtual machines

Build two private Azure branches with separate Tech and Management networks.

**Resources:** The original administrator and the planned Sydney/Victoria address ranges.

1. Create the main resource group, rg-azure-branch-lab.
2. Create vnet-sydney in Australia East with address space 10.10.0.0/16.
3. Create Sydney Tech 10.10.10.0/24 and Management 10.10.20.0/24 subnets.
4. Create vnet-victoria in Australia Southeast with address space 10.20.0.0/16.
5. Create Victoria Tech 10.20.10.0/24 and Management 10.20.20.0/24 subnets.
6. Create four department NSGs, configure the intended rules and associate each with its subnet.
7. Create one private Ubuntu VM per subnet, using the recorded regional VM sizes.
8. Set the four static private addresses ending in .101 and configure automatic shutdown.
9. Configure Bastion Developer access in each VNet, connect to the VMs and check their guest setup and HTTPS service.

**Recorded outcome:** Four private Ubuntu VMs and their subnet controls were built and recorded.

**Scope:** The actual Victoria sizes were D2as_v5. Sydney used B2ats_v2.

[Detailed result report](portal-build-notes.md)

## 2. Global peering and connectivity tests

Connect the two regions and validate the department HTTPS policy.

**Resources:** Reuse both VNets, all four VMs, the NSGs and the private TLS setup.

1. Record the expected allow/deny matrix for the four source and destination VMs.
2. Configure and review department rules in the subnet NSGs and guest iptables.
3. Create the Sydney-to-Victoria and Victoria-to-Sydney peering connections.
4. Check that both peering directions show Connected.
5. Run the linked HTTPS tester from each VM using the lab CA.
6. Compare all 16 outcomes with the expected department policy.
7. Use Network Watcher IP flow verify for the four cross-department outbound deny cases.
8. Save the outputs and operator confirmations, then stop/deallocate the VMs.

**Recorded outcome:** All 16 outcomes were reported matching. Four NSG deny evaluations were operator-confirmed.

**Scope:** Three full tester outputs were supplied. Victoria Tech's run was operator-confirmed.

[Detailed result report](network-results.md)

## 3. Microsoft Entra ID and Azure RBAC

Control VM management through group membership and resource-scoped roles.

**Resources:** Reuse the main resource group, existing VMs and original administrator.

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

**Recorded outcome:** Scoped VM power controls and group-membership access restoration were operator-confirmed.

**Scope:** Virtual Machine Contributor is a broad role restricted here by VM resource scope.

[Detailed result report](entra-rbac-results.md)

## 4. Azure health and VM metrics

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

[Detailed result report](monitoring-results.md)

## 5. Service Health alert configuration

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

[Detailed result report](alert-session-2026-11-24.md)

## 6. Azure Policy, tags and Delete lock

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

[Detailed result report](policy-results.md)

## 7. Blob Storage and data access

Store a sample Blob and test data permissions, SAS access and recovery.

**Resources:** Reuse the lab users/groups. Create a dedicated Storage resource group and account.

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

**Recorded outcome:** Blob operations, supported access controls, SAS read and soft-delete recovery completed.

**Scope:** SAS expiry and write-denial tests were not separately established.

[Detailed result report](storage-results.md)

## 8. Azure Files Portal operations

Create an SMB Classic share and verify Portal upload/download content.

**Resources:** Reuse rg-branchlab-storage and the existing StorageV2 account.

1. Open the existing account's classic file shares and create branchlab-share.
2. Select the recorded Transaction optimized tier and seven-day share soft delete.
3. Open Browse using the administrator's Access key authorization.
4. Upload the same sample file and confirm the 38 B listing and upload success.
5. Download the file and confirm its text matches the original sample.
6. Save the share settings and successful data-operation evidence.

**Recorded outcome:** Portal upload/listing succeeded and downloaded text matched by operator confirmation.

**Scope:** Windows SMB mounting and identity-based SMB login were outside the completed scope.

[Detailed result report](storage-results.md)

## 9. Azure Backup and file recovery

Complete a VM backup and recover a file with an exact checksum match.

**Resources:** Reuse Sydney Tech, its network and private administration access.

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

**Recorded outcome:** The backup completed and the recovered marker matched its original checksum exactly.

**Scope:** A separate restored-VM boot/service test was unperformed because reported regional quota was 4/4. The restore VNet was prepared for that route. File verification used a disk attached to the existing VM.

[Detailed result report](backup-recovery-results.md)

## 10. Private DNS and managed-identity Blob access

Resolve the Blob hostname privately and read data after public access is disabled.

**Resources:** Reuse Sydney Management, vnet-sydney, the Storage account and the existing sample Blob.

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

**Recorded outcome:** Private DNS returned 10.10.30.4 and Blob reads returned HTTP 200 before and after restriction.

**Scope:** A fresh same-admin PC read immediately before the toggle was not separately captured.

[Detailed result report](private-dns-results.md)

## 11. Sydney point-to-site VPN

Connect the Windows PC to Sydney and verify private Tech HTTPS through the VPN.

**Resources:** Reuse vnet-sydney, Sydney Tech, the main lab group and the recorded CA certificate file.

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

**Recorded outcome:** Sydney Tech returned HTTP 200 with client_ip 10.99.0.2 and tls true.

**Scope:** Unavailable revocation status was unverified. Victoria and extra Management-deny testing were skipped by request.

[Detailed result report](vpn-p2s-results.md)

## 12. Final cleanup and documentation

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

[Detailed result report](cleanup.md)

