# Sydney–Victoria Azure lab: network test results

Test session: 22 November 2026 (Australia/Sydney).

## Numbered lab workflow

Recorded sequence for this completed module. Resource reuse and scope are identified below.

### 2. Global peering and connectivity tests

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

[All lab workflows](lab-workflows.md)

## Result

The operator reported all 16 HTTPS connectivity outcomes matching the configured department policy. Three complete tester outputs were supplied in the walkthrough; the Victoria Tech run was confirmed by the operator. Four cross-branch outbound NSG checks were also confirmed to match the expected deny rule.

This records the completed networking phase. Identity/RBAC, health/metrics, saved Service Health alert configuration and Policy governance are recorded in separate reports. Selected extensions are complete within their recorded scope. The four lab groups were later operator-confirmed deleted on 2 December.

## Deployed addressing

| VM | Region | Size selected during setup | Private IP |
|---|---|---|---|
| vm-sydney-tech | Australia East | Standard_B2ats_v2 | 10.10.10.101 |
| vm-sydney-management | Australia East | Standard_B2ats_v2 | 10.10.20.101 |
| vm-victoria-tech | Australia Southeast | Standard_D2as_v5 | 10.20.10.101 |
| vm-victoria-management | Australia Southeast | Standard_D2as_v5 | 10.20.20.101 |

- Resource group: `rg-azure-branch-lab`.
- Sydney VNet: `vnet-sydney`, `10.10.0.0/16`.
- Victoria VNet: `vnet-victoria`, `10.20.0.0/16`.
- Tech subnet in each branch: `10.<site>.10.0/24`; Management subnet: `10.<site>.20.0/24`, where site is 10 for Sydney and 20 for Victoria.
- Both peering directions were reported Connected. This phase uses global VNet peering.
- Administration used Bastion Developer and the existing SSH key. No VM public IP was used.

## Policy tested

These expectations apply to newly initiated HTTPS connections on TCP port 443:

- A VM can reach its own HTTPS service.
- Management can reach Tech within the same branch.
- Tech cannot initiate HTTPS to Management.
- Matching departments can communicate across the two branches.
- Different departments cannot initiate HTTPS connections across branches.

The matrix below combines the tester results. Allow means a successful HTTPS response verified using the lab CA. Deny means the client request timed out; the NSG checks below provide additional evidence about Azure filtering.

| Source → destination | Sydney Tech | Sydney Management | Victoria Tech | Victoria Management |
|---|---|---|---|---|
| Sydney Tech | Allow — PASS | Timeout — PASS | Allow — PASS | Timeout — PASS |
| Sydney Management | Allow — PASS | Allow — PASS | Timeout — PASS | Allow — PASS |
| Victoria Tech* | Allow — PASS | Timeout — PASS | Allow — PASS | Timeout — PASS |
| Victoria Management | Timeout — PASS | Allow — PASS | Allow — PASS | Allow — PASS |

*Victoria Tech's four matching results were confirmed by the operator; its raw output was not pasted into the walkthrough.

## Representative cross-branch HTTPS result

Command run from Sydney Tech:

```bash
curl --noproxy '*' --cacert /etc/branchlab/ca.crt --max-time 10 https://10.20.10.101/
```

Response supplied:

```json
{"vm": "vm-victoria-tech", "department": "tech", "private_ip": "10.20.10.101", "client_ip": "10.10.10.101", "tls": true}
```

`private_ip` identifies the responding server. `client_ip` identifies the client seen by that server. The curl command enabled certificate verification against the lab CA.

## Tester command

The following command was run in each VM's Bastion terminal:

```bash
python3 /opt/branchlab/test.py --phase linked
```

Each run saves its actual JSON results on that VM at:

```text
/home/labadmin/branchlab-linked-results.json
```

The path is the same on four separate VMs. These files have not been exported into this draft. The raw per-VM JSON files were not exported before cleanup. The supplied transcripts and saved written results are the retained evidence; no new test is required.

### Sydney Tech — supplied output

```text
PASS | allow | vm-sydney-tech
PASS | deny | vm-sydney-management | <urlopen error timed out>
PASS | allow | vm-victoria-tech
PASS | deny | vm-victoria-management | <urlopen error timed out>
```

### Sydney Management — supplied output

```text
PASS | allow | vm-sydney-tech
PASS | allow | vm-sydney-management
PASS | deny | vm-victoria-tech | <urlopen error timed out>
PASS | allow | vm-victoria-management
```

### Victoria Management — supplied output

```text
PASS | deny | vm-sydney-tech | <urlopen error timed out>
PASS | allow | vm-sydney-management
PASS | allow | vm-victoria-tech
PASS | allow | vm-victoria-management
```

## Cross-branch NSG checks

Network Watcher IP flow verify was configured with TCP, Outbound, local port 60000 and remote port 443. The operator confirmed that all four cases returned Access denied with DenyOtherOutbound in the corresponding source subnet NSG.

| Source VM / local IP | Remote IP | Source subnet NSG | Reported result |
|---|---|---|---|
| vm-sydney-tech / 10.10.10.101 | 10.20.20.101 | nsg-sydney-tech | Access denied — DenyOtherOutbound |
| vm-sydney-management / 10.10.20.101 | 10.20.10.101 | nsg-sydney-management | Access denied — DenyOtherOutbound |
| vm-victoria-tech / 10.20.10.101 | 10.10.20.101 | nsg-victoria-tech | Access denied — DenyOtherOutbound |
| vm-victoria-management / 10.20.20.101 | 10.10.10.101 | nsg-victoria-management | Access denied — DenyOtherOutbound |

The source port 60000 is a representative client port used for the rule evaluation; it is not a captured source port from the earlier curl requests. The configured final outbound deny applies to all remaining source ports, destination ports and protocols.

IP flow verify evaluates applied Azure security rules. It is not a packet capture or a guest-firewall counter measurement. The successful HTTPS controls show that the destination services and cross-branch paths worked for approved connections.

## Evidence to preserve before final cleanup

- Portal screenshots showing Connected peering status on both VNets.
- Successful HTTPS terminal output, including source and destination addresses.
- The four raw per-VM JSON result files, using distinct filenames.
- IP flow verify screenshots showing the selected tuple, Access denied, rule name and NSG.
- A cleanup record after the Azure resources and any later lab-only directory objects are removed.

Review screenshots and files before publishing: exclude passwords, SSH private keys, TLS private keys, signed URLs and account/billing identifiers.

## Scope and next stages

This record covers HTTPS connectivity. It does not establish test results for SSH between department VMs, HTTP, ICMP, internet egress, VPN/P2S, Docker or Entra-based VM sign-in. The tested inter-site path is global VNet peering; no IPsec VPN result is claimed.

The later Entra/RBAC phase is recorded in [its results report](entra-rbac-results.md). Health/metrics and the created/Enabled Service Health configuration are recorded in [monitoring results](monitoring-results.md); the governance exercise is in [Policy results](policy-results.md). The four lab groups were operator-confirmed deleted after the selected extensions. Owner publication is pending. The outside-group and identity cleanup outcomes are recorded in the completed cleanup record; cost review was skipped at the owner's request. Terraform remains deferred. Separate app/container projects are outside this project's scope.

## Microsoft references

- [Virtual network peering](https://learn.microsoft.com/en-us/azure/virtual-network/virtual-network-peering-overview)
- [NSG rules and stateful connections](https://learn.microsoft.com/en-us/azure/virtual-network/network-security-groups-overview)
- [IP flow verify](https://learn.microsoft.com/en-us/azure/network-watcher/ip-flow-verify-overview)
- [VM states and billing](https://learn.microsoft.com/en-us/azure/virtual-machines/states-billing)
