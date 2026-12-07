# Private DNS and Blob private access — 1 December 2026

**Completed scope:** resolve an Azure Blob account hostname to its private endpoint from Sydney Management, read the existing test Blob using the VM's managed identity, disable public network access, and confirm the private read continues. All four original VMs were then operator-confirmed stopped. The optional Azure Files private endpoint was not performed.

## Numbered lab workflow

Recorded sequence for this completed module. Resource reuse and scope are identified below.

### 10. Private DNS and managed-identity Blob access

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

[All lab workflows](lab-workflows.md)

## Configuration and observations

| Area | Recorded result |
|---|---|
| Endpoint | Blob sub-resource; Australia East; provisioning Succeeded and connection Approved |
| Placement | Sydney VNet / dedicated private-endpoint subnet 10.10.30.0/24; endpoint IP 10.10.30.4 |
| Private DNS | privatelink.blob.core.windows.net; private account record to 10.10.30.4; Sydney VNet link Completed; auto-registration Disabled |
| Identity | Sydney Management system-assigned identity On; Storage Blob Data Reader directly at the test container scope |
| Network allowance | Management outbound TCP 443, source 10.10.20.0/24 to 10.10.30.4/32, Allow at priority240; final DenyOtherOutbound retained at4096 |
| Runtime DNS | getent for the normal Blob hostname returned 10.10.30.4 with its privatelink alias |
| Guest OUTPUT observation | Displayed policy was OUTPUT ACCEPT; no outbound guest firewall change was inferred or required |
| Authenticated read | Executed Python obtained a managed-identity token from IMDS and read the normal Blob HTTPS hostname; HTTP 200 and known text returned; token was not printed |
| Public setting | Networking > Public access showed Public network access Disabled |
| Private read after restriction | Repeated DNS 10.10.30.4, HTTP 200 and the same sample text |
| PC data-access observation | The container's PC Portal data view returned403 with a networking/firewall diagnostic after public access was disabled |

The object remained **branchlab-docs/branchlab-upload.txt.txt**, with known text **Sydney and Victoria Azure Storage lab.** The actual account name and tenant/subscription/principal/request identifiers are omitted here. The normal account hostname was used for the HTTPS request; private DNS supplied the endpoint address.

## Evidence and scope

Supplied Portal and terminal screenshots establish the saved settings and actual DNS/read outputs. The successful request was an inline Python command, not evidence that a separate helper file had been created. No static account key or SAS was used for this managed-identity read.

The saved disabled public endpoint, continued private success and PC denial support the observed private/public access restriction. A fresh same-administrator PC download immediately before the toggle was not separately captured, so this record does not claim that stronger controlled before/after comparison. The generic403 alone is not a unique diagnosis or a new RBAC/department-NSG test.

This is Blob private access. It does not establish a File private endpoint, Windows SMB mounting, identity-based SMB login, PC private DNS routing or a VPN connection. Raw screenshots remain outside the publication tree because they contain account/session identifiers and other personal setup details; these results are documented in text.

## Session closeout and retained resources

The operator confirmed all four original VMs stopped after the requested Portal deallocation workflow. No replacement VM-list screenshot, new poll or resource-deletion outcome is claimed.

At the 1 December session closeout these DNS/private-access resources were retained with public network access Disabled. On 2 December the operator confirmed deletion of all four lab groups, including the Storage/private-access and main network scopes. See the [cleanup record](cleanup.md) for the confirmed removal and remaining checks.

## Microsoft references

- [Storage private endpoints and DNS](https://learn.microsoft.com/en-us/azure/storage/common/storage-private-endpoints)
- [Default public-network access setting](https://learn.microsoft.com/en-us/azure/storage/common/storage-network-security-set-default-access)
- [Blob data-role assignments](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access)
- [VM managed-identity access tokens](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/how-to-use-vm-token)

## Selected evidence image

![Cropped original terminal output showing DNS IPv4 10.10.30.4, Blob HTTP status 200 and the sample text; the raw capture stays private.](screenshots/closeout/private-blob-read.png)

Cropped original terminal output showing DNS IPv4 10.10.30.4, Blob HTTP status 200 and the sample text; the raw capture stays private.
