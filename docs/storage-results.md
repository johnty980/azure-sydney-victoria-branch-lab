# Storage results — 28 November 2026

The Blob Storage and Azure Files Portal baseline is complete. Configuration screenshots, successful operations, intentional authorization denials and the operator's final content confirmations support the results below. Optional Windows SMB mounting was not performed.

## Numbered lab workflow

Recorded sequence for this completed module. Resource reuse and scope are identified below.

### 7. Blob Storage and data access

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

### 8. Azure Files Portal operations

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

[All lab workflows](lab-workflows.md)

## Account and service configuration

| Setting | Recorded value |
|---|---|
| Resource group / region | rg-branchlab-storage / Australia East |
| Account model | StorageV2 (general-purpose v2), Standard, LRS; provisioning Succeeded |
| Blob tier | Hot |
| Tags | Environment=Lab; Project=BranchLab |
| Blob anonymous access | Disabled |
| Secure transfer / minimum TLS | Enabled / 1.2 |
| Blob and container soft delete | Enabled, seven days |
| Hierarchical namespace, NFS v3, versioning and change feed | Disabled |
| Cross-tenant replication / infrastructure encryption | Disabled / Disabled |
| Baseline network | Public network access enabled from all networks; authenticated data access |
| Account key access | Enabled for the administrator's Files baseline |

The container is branchlab-docs. Its actual uploaded object is **branchlab-upload.txt.txt**, a 38 B Block blob, Hot (Inferred). The double extension is the actual name; it was retained throughout testing. Account-wide anonymous access was disabled; the container's access-level field has no separate screenshot. Account names, subscription/object identifiers, personal sign-in details and SAS values are omitted from the publication tree.

## Data roles and access checks

| Principal | Recorded assignment | Scope evidence |
|---|---|---|
| Original administrator | Owner; Storage Blob Data Contributor | Owner inherited from subscription; Blob Contributor inherited from parent resource |
| Tech Operators group | Reader; Storage Blob Data Reader | Reader inherited from parent; Blob Reader directly on branchlab-docs |
| Management Readers group | Reader | Inherited from parent; no Blob data role assigned for this test |

The administrator supplied an account-scope role-review path. The container IAM screenshot shows inherited parent roles without expanded parent paths, and direct Blob Reader at This resource. Management-plane Reader and Blob data access are separate permissions.

| Test | Actual result | Evidence strength |
|---|---|---|
| Administrator Blob upload/list | 38 B object present; Microsoft Entra user account authentication selected | Portal capture |
| Tech download | Download completed, 38 B | Tech-session capture with completed downloads |
| Tech new-file upload | Authorization denied: This request is not authorized to perform this operation using this permission. | Actual attempted operation; no HTTP status supplied |
| Management Blob list | Microsoft Entra data-list authorization denied | Capture supplied for the requested Management test; account header cropped, so identity attribution uses test context |
| Read-only SAS | Known sample rendered over HTTPS | Operator reported SAS read worked; configuration and browser-content captures supplied |

The Tech read/write distinction and Management-context data denial are intended access-control outcomes supported by evidence. No HTTP code is invented. An aggregate Storage center dashboard is not used as proof of user permissions.

## Short-lived SAS read

The captured configuration used Read permission, HTTPS only, no IP restriction and a 15-minute window. User-bound SAS was Disabled. The signing selector is outside the captured area; no stronger signing-type claim is made from that image alone. The read returned **Sydney and Victoria Azure Storage lab.** A signed-out browser state, expiry denial and write denial were not separately established. Token strings, signed URLs, principal identifiers and original browser captures stay outside this tree.

## Soft-delete recovery

A separate disposable object, **branchlab-delete-demo.txt.txt**, was shown as Deleted while the original upload remained Current version. The Portal filter was **Show active and deleted blobs**. It showed six retention days remaining; the configured policy remained seven days. A subsequent success message confirmed Undelete. Restored properties showed a 25 B Block blob, Hot, server encrypted=true and text/plain. The operator confirmed the downloaded restored text matched **Recovery test successful.** That last content comparison is an operator confirmation rather than a screenshot of the opened file.

## Azure Files

| Setting or result | Actual observation |
|---|---|
| Share | branchlab-share, SMB Classic file share |
| Model / tier | Existing Standard StorageV2 pay-as-you-go / Transaction optimized |
| Maximum storage | 102400 GiB as displayed; a capacity ceiling, not a purchase of provisioned capacity |
| Share soft delete | Seven days |
| Backup / snapshots | Not configured / zero at capture |
| Directory service | Not configured |
| Data authorization method | Access key, explicitly shown; no key value included |
| Upload and listing | branchlab-upload.txt.txt, 38 B, successful 38 B / 38 B upload |
| Readback | Operator confirmed downloaded text matched Sydney and Victoria Azure Storage lab. |

The captured view includes a parent-directory entry, but the current directory's name is outside the crop. No independently observed directory name is claimed. This is a Portal data operation; no Windows SMB mount or identity-based SMB authentication was implemented. Blob data roles do not grant Azure Files SMB access.

## Lifecycle

The account, container, share and test grants were used in the completed 1 December DNS/Blob-private-access session. Public network access was saved Disabled during the 1 December DNS session. On 2 December the operator confirmed removal of the four lab groups, including Storage; see [DNS results](private-dns-results.md) for the private-read and PC observations and their evidence limit. Backup/file recovery is complete; Site Recovery was not executed before this project test scope closed. Owner publication is pending. Outside-group removals and lab identity/Policy closure are operator-confirmed; three Network Watchers were retained and cost review was skipped at the owner's request. Permanent retention purge is not claimed. Group deletion is recorded in the [cleanup outcome](cleanup.md).

## Microsoft references

- [Storage account creation](https://learn.microsoft.com/en-us/azure/storage/common/storage-account-create)
- [Blob data roles](https://learn.microsoft.com/en-us/azure/storage/blobs/assign-azure-role-data-access)
- [SAS overview](https://learn.microsoft.com/en-us/azure/storage/common/storage-sas-overview)
- [Manage soft-deleted blobs](https://learn.microsoft.com/en-us/azure/storage/blobs/soft-delete-blob-manage)
- [Classic file shares](https://learn.microsoft.com/en-us/azure/storage/files/create-classic-file-share)
- [Azure Files billing](https://learn.microsoft.com/en-us/azure/storage/files/understanding-billing)
