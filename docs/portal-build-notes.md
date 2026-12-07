# Recorded Portal configuration

These historical notes summarize the completed deployment. The lab resources were later removed; the notes do not deploy or rebuild them. Region, address and size choices below describe the recorded resources, rather than a guarantee of availability in a different subscription.

## Numbered lab workflow

Recorded sequence for this completed module. Resource reuse and scope are identified below.

### 1. Resource groups, networks and virtual machines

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

[All lab workflows](lab-workflows.md)

## Networks and administration

| Portal resource or field | Recorded configuration |
|---|---|
| Resource group | rg-azure-branch-lab |
| Sydney VNet | vnet-sydney, Australia East, 10.10.0.0/16 |
| Sydney subnets | tech 10.10.10.0/24; management 10.10.20.0/24 |
| Victoria VNet | vnet-victoria, Australia Southeast, 10.20.0.0/16 |
| Victoria subnets | Tech 10.20.10.0/24; management 10.20.20.0/24 |
| Subnet NSGs | nsg-sydney-tech; nsg-sydney-management; nsg-victoria-tech; nsg-victoria-management |
| VM public IP | None |
| NIC-level NSG | None in the recorded design; department controls applied at subnet scope |
| Inter-region link | Global VNet peering, both directions reported Connected |
| Administration | Bastion Developer in each VNet, local VM user labadmin, existing SSH key |

## VM choices

| Creation section | Recorded setting |
|---|---|
| Basics / Image | Ubuntu Server 24.04 LTS |
| Basics / Size | Sydney: Standard_B2ats_v2; Victoria: Standard_D2as_v5 |
| Authentication | SSH public key; username labadmin |
| Public inbound ports | None |
| Disks | At original creation: 64 GiB Premium SSD OS disk; the later temporary recovered disk is recorded in the Backup report |
| Networking | Existing branch VNet and department subnet; no public IP |
| Management | Automatic shutdown at 23:00 Sydney time |
| Guest application | branchlab-web service; HTTPS on TCP 443 tested with the lab CA |

The [README inventory](../README.md) records the four static private addresses. The exact Victoria Tech subnet spelling is `Tech`; the table above records the final VM sizes.

## Security and test boundaries

Department NSGs and guest iptables enforce the application policy. The final custom outbound deny was reported as `DenyOtherOutbound`. The saved test results identify the evaluated flows; this draft does not invent a full exported NSG rule table.

The completed linked tests cover HTTPS with CA verification. They do not establish HTTP, ICMP, internet egress, department-to-department SSH or P2S VPN test results by themselves. The separate completed [Sydney P2S report](vpn-p2s-results.md) records the later VPN test. Global peering is not an IPsec VPN. The [scope record](roadmap.md) separates completed work from excluded extras and owner lifecycle actions. Completed governance is recorded in [Policy results](policy-results.md).

No private key or rendered cloud-init is included. Keep the original private bundle offline and outside a repository. Any future rebuild should review current quota, SKU availability, pricing and the intended NSG rules before provisioning.
