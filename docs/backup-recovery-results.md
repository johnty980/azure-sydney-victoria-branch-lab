# Backup and file recovery — 30 November 2026

**Completed scope:** protect Sydney Tech with Azure Backup, complete an on-demand backup, recover its disk and verify a pre-backup marker from the recovered filesystem. The separate restored-VM boot/service test was not checked because the operator-reported regional vCPU quota was **4/4**.

## Numbered lab workflow

Recorded sequence for this completed module. Resource reuse and scope are identified below.

### 9. Azure Backup and file recovery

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

[All lab workflows](lab-workflows.md)

## Recorded results

| Check | Observed result | Evidence |
|---|---|---|
| Recovery Services vault | Created in Australia East, separate backup resource group | Portal Overview and operator confirmation |
| VM backup policy | Named daily policy exists, Standard / Azure Virtual Machine | Portal policy list; schedule/retention not inferred from its name |
| Configure backup | Completed, duration 00:01:20 | Backup Jobs capture |
| First on-demand backup | Completed, duration 00:41:14 | Backup Jobs capture |
| Selected recovery point | 30 November 2026, 5:12:32 pm as displayed; Snapshot and Vault-Standard | Restore selection capture |
| Recovered filesystem | Separate 64G disk copy; ext4 root partition mounted with ro,noload on the existing Sydney Tech VM | Supplied block-device listing and accepted mount command |
| Marker integrity | Full recovered SHA-256 exactly matched the pre-backup value | Supplied terminal outputs from before backup and after disk recovery |
| Recovered marker content | 2026-11-30T06:04:05+00:00 | Supplied cat output from the recovered filesystem |
| Attachment closeout | Unmounted, detached and source VM stopped | Operator confirmation |

## Marker verification

The source marker was `/home/labadmin/branchlab-recovery-marker.txt`. The recovered copy was read at `/mnt/branchlab-restore-check/home/labadmin/branchlab-recovery-marker.txt`.

```text
Pre-backup SHA-256:
fb6e51f9ed0a86e889eb94ffb6137748f71afa76432182445208be021f2cdd41

Recovered-file SHA-256:
fb6e51f9ed0a86e889eb94ffb6137748f71afa76432182445208be021f2cdd41
```

The original root was /dev/sda1; the restored ext4 partition was /dev/sdb1. The matching checksum came from the recovered partition, not the running source root. The successful transcript used `sudo mount -t ext4 -o ro,noload /dev/sdb1 /mnt/branchlab-restore-check`, followed by sha256sum and cat of the recovered marker. These are historical results, not instructions to repeat the exercise.

## Scope and lifecycle

This demonstrates backup completion and recovered-file integrity. Separate restored-VM boot and service/application validation were **not performed because regional quota was 4/4**. Vault redundancy/security settings and detailed policy retention were outside the supplied configuration captures and are not asserted here.

The operator confirmed unmounting, detaching the restored data-disk copy and stopping the source. On 2 December the operator confirmed Backup data deleted, Vault deleted and removal of the four lab groups, including the backup, restore and staging scopes. The [cleanup record](cleanup.md) preserves the confirmed cleanup outcomes and retention limit. No Site Recovery or DNS runtime result is included in this completed exercise.

The results use supplied terminal output, a cropped Backup Jobs image and operator confirmations. Full account-bearing captures remain private.

## References

- [Azure Backup restore options](https://learn.microsoft.com/en-us/azure/backup/backup-azure-arm-restore-vms)
- [Regional and VM-family vCPU quotas](https://learn.microsoft.com/en-us/azure/virtual-machines/quotas)

## Selected evidence image

![Cropped original Backup Jobs capture showing Configure backup and Backup as Completed; private subscription fields are outside the crop.](screenshots/closeout/backup-completed.png)

Cropped original Backup Jobs capture showing Configure backup and Backup as Completed; private subscription fields are outside the crop.
