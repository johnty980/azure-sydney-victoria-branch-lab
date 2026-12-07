# Sydney point-to-site VPN results

Recorded 2 December 2026, Australia/Sydney. The completed scope is a Windows PC connection to Sydney through an OpenVPN point-to-site tunnel authenticated with Microsoft Entra ID, followed by private HTTPS access to Sydney Tech.

## Numbered lab workflow

Recorded sequence for this completed module. Resource reuse and scope are identified below.

### 11. Sydney point-to-site VPN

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

[All lab workflows](lab-workflows.md)

## Saved configuration and connected client

| Item | Observed result |
|---|---|
| Gateway | vpngw-branchlab-sydney; Australia East; VpnGw1AZ; VPN; Route-based |
| Network | Existing vnet-sydney; named gateway public-IP association visible |
| P2S configuration | 10.99.0.0/24, OpenVPN (SSL), Microsoft Entra ID; Microsoft-registered audience; tenant/issuer URLs entered, issuer trailing slash |
| Saved state | Operator reported Saved successfully |
| Client profile | Gateway-specific AzureVPN XML selected and saved in Azure VPN Client |
| Connection | vnet-sydney Connected; Microsoft Entra ID; VPN address 10.99.0.2 |
| Displayed routes | 10.10.0.0/16 and 10.99.0.0/24 |

The connected session used the main account shown in the private original. No lab-tech-specific sign-in or group-restricted VPN access is claimed. Generation, active-active, BGP and public-IP allocation settings are not inferred from the gateway Overview. Tenant/account identifiers and the unique gateway hostname are excluded here.

## TCP and HTTPS evidence

The supplied Windows PowerShell TCP result was:

```text
ComputerName     : 10.10.10.101
RemoteAddress    : 10.10.10.101
RemotePort       : 443
InterfaceAlias   : vnet-sydney
SourceAddress    : 10.99.0.2
TcpTestSucceeded : True
```

A read-only inspection from the Sydney Tech terminal showed Subject CN=vm-sydney-tech and Subject Alternative Names DNS:vm-sydney-tech and IP Address:10.10.10.101.

The successful Windows request used the following options. Only the public-CA path is generalized for privacy; this is a normalized record of the command, not a new execution:

```powershell
curl.exe --noproxy "*" --ssl-revoke-best-effort --resolve "vm-sydney-tech:443:10.10.10.101" --cacert "<path-to-public-ca.crt>" --max-time 10 --include https://vm-sydney-tech/
```

The actual supplied response was HTTP/1.0 200 OK with:

```json
{"vm": "vm-sydney-tech", "department": "tech", "private_ip": "10.10.10.101", "client_ip": "10.99.0.2", "tls": true}
```

Together, the VPN interface/source and the server-observed client address establish the tested PC-to-private-VM path through the VPN. The HTTP response identifies the intended Tech workload.

## Verification scope

The successful request kept CA and endpoint-name verification enabled. Its request-specific resolve option mapped the independently observed certificate DNS name to the known private IP; it did not modify DNS or the hosts file and is not a DNS-resolution test. Schannel used best-effort revocation: unavailable revocation information was tolerated, so revocation status is not claimed as verified. No insecure flag was used.

The displayed routes support a split-tunnel interpretation: the private Sydney destination uses the VPN, while Azure Portal and ordinary public-web access normally use the PC's regular internet route. Portal access itself is not a VPN connectivity test.

## Completion and lifecycle

Testing closed at the successful Sydney result at the operator's request. Victoria VPN transit and an additional live Management-deny control were skipped. Site Recovery was not executed and is outside this completed portfolio.

The named VPN gateway/PIP were absent from the pre-deletion inventory. Removal of the main lab resource group and the three extension groups is operator-confirmed on 2 December. See the separate [cleanup record](cleanup.md). Subsequent cleanup confirmations are recorded separately. Cost review was skipped at the owner's request; no daily price or final bill is asserted.

Evidence is the connected-client capture and user-pasted command outputs. A cropped copy with the gateway hostname covered is included below; the account-bearing original remains private.

![Connected Sydney VPN client with server identifier covered](screenshots/closeout/vpn-connected-redacted.png)

The crop preserves Connected, Microsoft Entra ID, VPN address and displayed routes. It is the previously reviewed evidence crop, not a recreated interface.

## Technical references

- [Microsoft: Entra-authenticated P2S setup](https://learn.microsoft.com/en-us/azure/vpn-gateway/point-to-site-entra-gateway)
- [Microsoft: Azure VPN Client routing](https://learn.microsoft.com/en-us/azure/vpn-gateway/azure-vpn-client-optional-configurations)
- [curl: request-specific address mapping](https://curl.se/docs/manpage.html#--resolve)
- [curl: best-effort revocation](https://curl.se/docs/manpage.html#--ssl-revoke-best-effort)
