# Azure Hybrid Connectivity: Point-to-Site and Site-to-Site VPN

## Project overview

This project builds and validates two ways to connect to a private Azure network:

1. **Point-to-Site (P2S)** — a remote Windows administrator connects to Azure using Azure VPN Client, OpenVPN (SSL), and certificate authentication.
2. **Site-to-Site (S2S)** — a simulated branch-office network connects to Azure through an IPsec/IKEv2 tunnel. The branch VPN endpoint is an Ubuntu Linux VM running strongSwan.

The project demonstrates hybrid connectivity, private addressing, routing, network security groups, Linux VPN administration, and SSH access to a private Azure workload.

## Architecture

```mermaid
flowchart TB
    ADMIN["Remote administrator<br/>Windows + Azure VPN Client"]
    subgraph AZ["Microsoft Azure"]
      GW["Azure VPN Gateway<br/>20.87.61.180"]
      P2S["P2S configuration<br/>OpenVPN (SSL)<br/>Azure certificate<br/>Pool: 172.20.0.0/24"]
      subgraph HUB["Enterprise hub VNet<br/>10.20.0.0/16"]
        WORK["Workload VM<br/>10.20.1.4"]
        NSG["Workload NSG<br/>SSH allow rules"]
        NSG --> WORK
      end
      GW --- P2S
      GW --- HUB
    end
    subgraph BR["Branch office simulation"]
      LAN["Branch network<br/>192.168.100.0/24"]
      APPL["Ubuntu VPN appliance<br/>192.168.100.4<br/>Public: 4.222.234.1"]
      BVM["Branch test VM<br/>192.168.100.36"]
      RT["Branch UDR<br/>10.20.0.0/16 → 192.168.100.4"]
      LAN --- APPL
      LAN --- BVM
      RT --- APPL
    end
    ADMIN -->|"P2S VPN"| GW
    APPL <-->|"S2S IPsec / IKEv2"| GW
```

The diagram is a logical view of the implemented design. It does not imply that BGP was operational or that every possible traffic path was tested.

## Addressing and key resources

| Component | Name / address |
|---|---|
| Azure hub VNet | `vnet-enterprise-hub` |
| Azure hub address space | `10.20.0.0/16` |
| Azure VPN Gateway | `vpngw-enterprise-p2s` |
| Azure VPN Gateway public IP | `20.87.61.180` |
| Workload VM | `vm-vpn-workload-01` |
| Workload private IP | `10.20.1.4` |
| Workload subnet | `snet-workload` |
| Branch VNet | `vnet-branch-office` |
| Branch address space | `192.168.100.0/24` |
| Branch LAN subnet | `192.168.100.32/27` |
| Branch VPN appliance | `vm-branch-vpn-appliance-01` |
| VPN appliance private IP | `192.168.100.4` |
| VPN appliance public IP | `4.222.234.1` |
| Branch test VM | `vm-branch-test-01` |
| Branch test VM private IP | `192.168.100.36` |
| P2S address pool | `172.20.0.0/24` |
| Observed P2S client address | `172.20.0.2` |

## Point-to-Site implementation

- Configured the Azure VPN Gateway for Point-to-Site access.
- Selected OpenVPN (SSL) as the tunnel type.
- Selected Azure certificate authentication.
- Configured the client address pool as `172.20.0.0/24`.
- Added the root certificate `P2SRootCert`.
- Downloaded and imported the Azure VPN Client configuration.
- Connected from the Windows client and verified the assigned client address `172.20.0.2`.
- Verified that the client received routes for the Azure network.

## Site-to-Site implementation

- Created the branch VNet and branch LAN subnet.
- Deployed an Ubuntu 24.04 Linux VM as the branch VPN appliance.
- Used strongSwan to establish an IKEv2/IPsec tunnel to the Azure VPN Gateway.
- Configured the Azure Local Network Gateway with the branch VPN appliance public IP `4.222.234.1` and branch address space.
- Created the Azure S2S connection.
- Confirmed the Azure connection status was **Connected**.
- Confirmed strongSwan showed an established IKE/IPsec security association and a tunnel selector for `192.168.100.0/24` and `10.20.0.0/16`.

## Routing

A user-defined route table named `rt-branch-to-azure` was created for the branch LAN subnet.

| Setting | Value |
|---|---|
| Route name | `route-to-azure` |
| Destination | `10.20.0.0/16` |
| Next hop type | Virtual appliance |
| Next hop address | `192.168.100.4` |
| Associated subnet | `snet-branch-lan` |
| Subnet range | `192.168.100.32/27` |

The route sends Azure-bound branch traffic to the Linux VPN appliance. The appliance then forwards eligible traffic through the IPsec tunnel.

## Security controls

The workload VM has an NSG with these custom inbound SSH rules:

| Rule | Priority | Source | Protocol / port | Action |
|---|---:|---|---|---|
| `Allow-SSH-From-P2S-VPN` | 100 | `172.20.0.2/32` | TCP 22 | Allow |
| `Allow-SSH-From-Branch-LAN` | 110 | `192.168.100.0/24` | TCP 22 | Allow |

SSH authentication to the workload VM uses its configured public-key authentication. The branch VPN appliance required the workload VM's matching private key for the direct SSH login test.

## Validation results

### P2S

- Azure VPN Client showed the connection as **Connected**.
- The client was assigned `172.20.0.2`.
- The VPN client displayed the expected Azure and VPN address routes.
- Earlier P2S testing showed successful SSH access to the private Azure workload.

### S2S

- Azure S2S connection status showed **Connected**.
- strongSwan reported an established IKE/IPsec security association.
- The branch VPN appliance successfully reached the workload VM's SSH port:

```bash
nc -zv 10.20.1.4 22
```

Observed result:

```text
Connection to 10.20.1.4 22 port [tcp/ssh] succeeded!
```

- SSH authentication initially failed because the branch appliance did not have the workload VM's matching private key.
- After locating and transferring the correct workload key, the user confirmed successful SSH login from the branch VPN appliance to `azureadmin@10.20.1.4`.

The final successful SSH login was confirmed during the lab session. A separate screenshot of that successful shell is not currently included in the evidence folder.

## BGP scope

BGP was inspected and partially configured on the Azure VPN Gateway during troubleshooting. The gateway configuration displayed ASN `65515` and BGP peer address `10.20.255.30`. However, the BGP peers and learned-routes views showed no established peers or learned routes in the captured evidence. Therefore, this project documents the validated S2S routing as static routing; it does not claim successful BGP route exchange.

## Repository contents

- `architecture/` — logical architecture diagram source.
- `documentation/` — implementation, addressing, security, validation, and closeout notes.
- `screenshots/` — captured portal and terminal evidence from the lab.

## Cleanup

The Azure lab resources are intended to be deleted after the documentation and evidence have been reviewed, to avoid ongoing consumption of the Azure subscription quota and resources. Confirm the resource group contents before deleting it so unrelated resources are not removed.

## Skills demonstrated

Azure networking, VPN Gateway, P2S and S2S VPN, IPsec/IKEv2, strongSwan, Ubuntu Linux, VNet addressing, UDRs, NSGs, SSH key authentication, routing, and network troubleshooting.
