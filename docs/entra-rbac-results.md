# Sydney Victoria Microsoft Entra ID and Azure RBAC Test Results

**Date:** 22 November 2026, Australia/Sydney  
**Lab resource group:** `rg-azure-branch-lab`  
**Method:** Azure Portal configuration and tests confirmed during the guided walkthrough.

## Numbered lab workflow

Recorded sequence for this completed module. Resource reuse and scope are identified below.

### 3. Microsoft Entra ID and Azure RBAC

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

[All lab workflows](lab-workflows.md)

## Outcome

Two Microsoft Entra test users and two security groups were created. Both groups received Reader on the lab resource group. The Tech Operators group also received Virtual Machine Contributor on the two Tech VM resources.

The Tech account successfully started and stopped both Tech VMs. Its Start control was disabled on both Management VMs. The Management account showed Reader and a disabled Start control on Sydney Tech. Removing the Tech user's group membership was followed by a failed direct VM page load for that user while the administrator could still open the VM. After membership was restored, the Tech account successfully repeated the Sydney Tech start/stop test.

All four VMs were returned to **Stopped (deallocated)** through the confirmed workflow.

## Identity setup

The tenant showed **Microsoft Entra ID Free**. The original administrator showed **Global Administrator** in Microsoft Entra ID and **Owner inherited from the subscription** in Azure IAM. Directory permissions allowed user/group administration; the Azure Owner assignment allowed Azure role assignments.

The tenant domain is represented as `<tenant-domain>` below so this report can be reused in a public repository.

| User principal name | Display name | User type | Department | Final group membership |
|---|---|---|---|---|
| `lab-tech@<tenant-domain>` | BranchLab Tech User | Member | Tech | `grp-branchlab-tech-operators` |
| `lab-management@<tenant-domain>` | BranchLab Management User | Member | Management | `grp-branchlab-management-readers` |

Both groups use **Security** as the group type and **Assigned** membership. The Microsoft Entra role-assignable group option was left at **No**. Azure roles were assigned through the resource's **Access control (IAM)** page.

## Azure role assignments

Four role assignments define the lab access model:

| Principal | Azure role | Assignment scope |
|---|---|---|
| `grp-branchlab-tech-operators` | Reader | Resource group: `rg-azure-branch-lab` |
| `grp-branchlab-management-readers` | Reader | Resource group: `rg-azure-branch-lab` |
| `grp-branchlab-tech-operators` | Virtual Machine Contributor | VM resource: `vm-sydney-tech` |
| `grp-branchlab-tech-operators` | Virtual Machine Contributor | VM resource: `vm-victoria-tech` |

Reader provides viewing access to resource configuration. Virtual Machine Contributor provides broad VM management permissions, including start/stop, configuration changes, deletion and Run Command. Assigning this role at a VM resource restricts where those permissions apply.

On a VM's IAM page, **This resource** identifies a role assigned on that VM. Reader assigned at the resource group is inherited by its VMs. Azure RBAC combines applicable role permissions, so Reader and Virtual Machine Contributor can appear together.

### Configured effective access

| VM | Tech Operators group | Management Readers group |
|---|---|---|
| `vm-sydney-tech` | Reader + Virtual Machine Contributor | Reader |
| `vm-sydney-management` | Reader | Reader |
| `vm-victoria-tech` | Reader + Virtual Machine Contributor | Reader |
| `vm-victoria-management` | Reader | Reader |

This table describes the configured scope and inheritance. The observations below identify the actions exercised in the walkthrough.

## Recorded test results

| Test | Account | Target or action | Observed result |
|---|---|---|---|
| 1 | `lab-management` | Open lab resource group and View my access | User confirmed sign-in and Reader shown. |
| 2 | `lab-management` | Start Sydney Tech | User confirmed Start disabled in the Portal. |
| 3 | `lab-tech` | Start and stop Sydney Tech | User confirmed successful start/stop through the workflow ending at Stopped (deallocated). |
| 4 | `lab-tech` | Management VMs in Sydney and Victoria | User confirmed Start disabled on both after the Reader checks. |
| 5 | `lab-tech` | Start and stop Victoria Tech | User confirmed successful start/stop through the workflow ending at Stopped (deallocated). |
| 6 | Administrator and `lab-tech` | Remove Tech group membership, sign in again, open Sydney Tech directly | User reported that the Tech VM page could not load; the administrator could still open the VM. A supplied screenshot also showed the Tech account's Recent resources list empty. |
| 7 | Administrator | Restore Tech group membership | User confirmed that the Tech user was added back. |
| 8 | `lab-tech` | Fresh sign-in, role check and Sydney Tech start/stop after restoration | User confirmed: Tech access restored, VM stopped. |

The disabled Start results record Portal controls being unavailable. The removal test records a VM page load failure and the administrator comparison; an exact authorization error or HTTP status was not supplied. The empty Recent resources screenshot provides context for the session and is not sufficient on its own to prove revocation.

The Management account's VM action check was performed on Sydney Tech. Its Reader access to the other lab resources follows the configured resource-group assignment; separate action tests from that account on every VM were not recorded.

## Membership removal and restoration

The Tech group supplies both the user's resource-group Reader permission and its VM Contributor permissions. Removing the user therefore removes both sources of access after the change is reflected in its session and authorization checks.

The tested sequence was:

1. Complete positive VM start/stop tests as the Tech user.
2. In the administrator session, open the Tech group and remove `lab-tech` from Members.
3. Sign out of the Tech session, close the Incognito windows and sign in again.
4. Try the Sydney Tech VM's direct Portal address. The user reported that it could not load.
5. Confirm that the original administrator can still open the same VM.
6. Add `lab-tech` back to the group's Members.
7. Sign in again as Tech, check the restored roles and repeat the Sydney Tech start/stop test.

The final group membership and role model match the intended configuration. For delayed permission updates, refresh the sign-in session and allow time for propagation before changing the role design.

## Portal procedure for repeating this lab

1. **Create the users:** Microsoft Entra ID > Users > New user > Create new user. Use the usernames and display names above, select the existing tenant domain, enable the accounts, keep user type Member, set the departments, and save generated passwords privately.
2. **Create the groups:** Microsoft Entra ID > Groups > All groups > New group. Use Security and Assigned, then add each corresponding user as a member.
3. **Assign Reader:** Open `rg-azure-branch-lab` > Access control (IAM) > Add role assignment. Choose Reader and select both groups as members, then Review + assign.
4. **Assign VM permissions:** On each Tech VM's IAM page, assign Virtual Machine Contributor to `grp-branchlab-tech-operators`. Confirm the scope is This resource on the intended VM.
5. **Check effective access:** Sign in as each test user in an Incognito window. On the target resource, use IAM > Check access > View my access. Exercise the relevant viewing and power controls.
6. **Test group-based revocation and restoration:** Follow the sequence above using the separate administrator and Tech sessions.
7. **Finish with deallocation:** Stop each test VM through the Portal and verify Stopped (deallocated).

## Evidence for GitHub

This written test record preserves the actions and observations confirmed in the walkthrough. Some results are operator-confirmed rather than screenshot transcripts, as identified in the table.

The directory overview and empty Recent resources screenshots were supplied during the walkthrough, but are not included in this publication folder because the account details need review. Additional images below remain optional supporting evidence. Do not repeat completed resource actions merely to recreate missing screenshots.

| Suggested screenshot | Session | What to show |
|---|---|---|
| `01-reader-group-assignments.png` | Administrator | Lab resource group IAM role assignments with both groups assigned Reader. |
| `02-tech-vm-effective-access.png` | Tech user | Sydney Tech View my access showing inherited Reader and VM-scoped Virtual Machine Contributor. |
| `03-tech-management-start-disabled.png` | Tech user | A Management VM's name, stopped state and disabled Start control. |

Also retain earlier running-state and membership-test screenshots when available. These filenames are an optional collection checklist; this report does not embed those images.

Keep passwords, MFA setup codes and private keys outside the repository. Obscure personal email addresses and tenant/subscription identifiers in public screenshots.

## Relationship to the network lab

Azure RBAC governs management actions through the Portal and Azure Resource Manager. The existing NSGs and guest firewall rules govern VM network traffic. SSH administration continues through the existing `labadmin` account and SSH key. The HTTPS connectivity results are recorded in the separate Sydney/Victoria network test report.

## State at the RBAC session closeout and later cleanup

- Both test users are members of their intended groups.
- Both groups have resource-group Reader.
- The Tech group has VM Contributor on the two Tech VM resources.
- All four VMs are stopped/deallocated following the confirmed tests.
- The original administrator retains its administrative access.

Deallocation ends the VM's compute allocation; disks and other provisioned resources can still incur charges. The later 2 December cleanup removed the lab test users/groups and main resource group by operator confirmation. The final cleanup record includes the outside-group removals, retained Network Watchers and user-requested cost-review skip.

## Microsoft references

- [Create users in Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-create-delete-users)
- [Manage groups and group membership](https://learn.microsoft.com/en-us/entra/fundamentals/how-to-manage-groups)
- [Assign Azure roles using the Portal](https://learn.microsoft.com/en-us/azure/role-based-access-control/role-assignments-portal)
- [Reader role](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/general#reader)
- [Virtual Machine Contributor role](https://learn.microsoft.com/en-us/azure/role-based-access-control/built-in-roles/compute#virtual-machine-contributor)
- [Azure RBAC scope](https://learn.microsoft.com/en-us/azure/role-based-access-control/scope-overview)
- [Check effective resource access](https://learn.microsoft.com/en-us/azure/role-based-access-control/check-access)
- [Azure RBAC troubleshooting and refresh delays](https://learn.microsoft.com/en-us/azure/role-based-access-control/troubleshooting#symptom---role-assignment-changes-are-not-being-detected)
- [VM states and billing](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing)
