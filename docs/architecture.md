# Architecture and initial diagram

## Initial completed baseline

![Initial two-region network baseline](diagrams/initial-network-baseline.png)

This reconstructed diagram records the completed four-VM baseline. Each region has a separate Tech and Management subnet with its own subnet NSG. Guest iptables adds host filtering. Global VNet peering links the regions; Bastion Developer provides private administration in each VNet. No VM has a public IP. Arrows describe placement or connectivity, not unrestricted application access.

| Region | VNet | Tech subnet and VM | Management subnet and VM |
|---|---|---|---|
| Sydney, Australia East | 10.10.0.0/16 | 10.10.10.0/24; 10.10.10.101 | 10.10.20.0/24; 10.10.20.101 |
| Victoria, Australia Southeast | 10.20.0.0/16 | 10.20.10.0/24; 10.20.10.101 | 10.20.20.0/24; 10.20.20.101 |

| New HTTPS request | Recorded policy |
|---|---|
| Local Management to local Tech | Allow |
| Tech to Management | Deny |
| Same department across regions | Allow through global peering |
| Different departments across regions | Deny |

## Completed extensions

![Completed VPN, private Blob and recovery paths](diagrams/completed-extension-paths.png)

The three rows are separate exercises. Sydney P2S authentication used Microsoft Entra ID. Private Blob access used the Management VM's managed identity and a container-scoped data role. Backup recovery used a read-only recovered filesystem attached to the existing Tech VM; a separate restored VM was not boot-tested because reported regional vCPU quota was 4/4.

The VPN request used a certificate DNS-name mapping for that request; this is separate from the Blob DNS-resolution exercise. No VPN-client-to-Blob route, Victoria P2S, IPsec/BGP or NAT result is implied.

## Diagram sources and lifecycle

The diagrams reconstruct the recorded addressing, resource placement and successful outputs in the linked results reports. They are explanatory figures, not screenshots. SVG versions are supplied alongside PNGs for reuse. Lab resources were later removed by operator confirmation; these diagrams describe the completed historical lab, not a live service.

The original 10 November planning illustration is retained privately and unchanged. It includes unexecuted optional paths, so this completed-results repository uses the reconstructed baseline instead.
