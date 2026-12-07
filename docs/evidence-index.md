# Evidence index

The records identify pasted terminal output, operator confirmation and captured Portal settings separately. Expected blocked actions are documented at the strength supported by their evidence.

| Item | Available record | Interpretation |
|---|---|---|
| HTTPS policy | Three full tester transcripts and a representative curl response; Victoria Tech run operator-confirmed | Reported matching results, with raw-output availability distinguished |
| Four cross-branch NSG decisions | Operator-confirmed IP flow verify: DenyOtherOutbound | Security-rule evaluations, not packet captures or guest counters |
| VM RBAC | Group scopes and confirmed positive/disabled-control/membership tests | Disabled controls remain UI evidence; no invented HTTP response |
| CPU | 03-sydney-tech-cpu.png | Avg legend 2.3630%, point-in-time chart |
| Network In | 04-sydney-tech-network-in.png | Sum legend 484.3 KiB; traffic source not inferred |
| Action group | 06-action-group-created.png | Enabled and 1 Email; saved Overview also showed Global/Verified |
| Service Health rule | 07-service-health-rule-created-2026-11-24.jpg | Created and Enabled; saved filters/action group recorded separately |
| VM tags | policy/01-sydney-tech-tags.png | Saved Environment/Project/purpose values |
| VM compliance | Separate resource-compliance observation recorded in policy-results.md | Compliant for one VM/one requirement; overall RG total not inferred |
| Policy-violation block | policy/02-policy-violation-validation.png | Validation reports a policy violation; specific assignment attribution is not visible |
| Delete lock | policy/03-delete-lock.png and separate Portal protection observation | Lock details captured; intended deletion protection observed |
| Storage account and Blob | Created StorageV2 Standard/LRS account; Entra listing and 38 B upload | Saved Portal observations summarized in storage-results.md |
| Blob read-only roles | Tech download allowed, actual upload denied; Management-context list denied | Expected supported authorization controls; no invented HTTP status or uncropped identity claim |
| SAS read | Read/HTTPS/15-minute settings and rendered sample | Successful read; no expiry/write-denial claim or signed URL retained here |
| Blob Undelete | Deleted item and successful Undelete; restored text matched | Final content comparison operator-confirmed |
| Azure Files | Access key upload/listing of 38 B; downloaded text matched | Portal data baseline; no SMB mount/Entra SMB claim |
| Policy sandbox cleanup | Operator confirmation | Disposable VNet and sandbox deleted; final original-lab cleanup is separate |
| Backup completion | Configure/Backup Jobs Completed; first backup duration 00:41:14 | Final job capture, separate from intermediate progress |
| Recovered marker | Pre-backup and recovered-filesystem SHA-256 outputs match exactly; timestamp read back | Actual supplied terminal transcript; separate VM boot not checked due to regional quota 4/4 |
| Recovery attachment closeout | User confirmation: unmounted, detached, stopped | Attachment closeout, not Azure resource/data deletion |
| Blob private DNS and read | Supplied terminal captures: normal hostname resolves 10.10.30.4; managed-identity HTTP 200/sample before and after saved public access Disabled | Actual DNS and authenticated read; account identifiers omitted |
| Public data restriction | Saved Disabled setting and subsequent PC 403/networking diagnostic | Observed restriction; fresh same-admin PC pre-toggle read not separately captured, generic403 not a unique diagnosis |
| Sydney P2S | Connected-client capture, VPN-interface TCP output and actual HTTP 200/Tech JSON | VPN source 10.99.0.2 reached10.10.10.101; CA/name checks with request-specific resolve and best-effort revocation |
| DNS session closeout | Operator confirmation: all four original VMs stopped | Explicit retained-resource pause, not endpoint/zone/grant deletion |

The original seven monitoring/governance images remain unchanged. Three additional images reuse previously prepared evidence crops: [Backup Completed](screenshots/closeout/backup-completed.png), [private Blob read](screenshots/closeout/private-blob-read.png) and [connected VPN](screenshots/closeout/vpn-connected-redacted.png). These show actual outputs; cropping excludes account/local-path details and the VPN gateway hostname is covered. The full source originals remain private.

The [architecture diagrams](architecture.md) are explanatory reconstructions from recorded configuration, not screenshots or proof of additional execution. The [cleanup record](cleanup.md) distinguishes operator confirmations, the pre-deletion inventory capture and intentionally retained shared services. No completed action needs repeating solely to recreate evidence.
