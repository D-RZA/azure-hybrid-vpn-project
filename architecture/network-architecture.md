# Network architecture

The lab contains two separate access scenarios that use the Azure VPN Gateway:

- **P2S:** a remote Windows client connects to Azure using Azure VPN Client, OpenVPN (SSL), and Azure certificate authentication.
- **S2S:** the branch-office network connects to Azure through an IPsec/IKEv2 tunnel. The branch VPN endpoint is an Ubuntu VM running strongSwan.

```mermaid
flowchart TB
    PC["Remote administrator<br/>Windows client"]
    subgraph AZ["Azure"]
      GW["VPN Gateway<br/>20.87.61.180"]
      P2S["P2S: OpenVPN / certificate<br/>172.20.0.0/24"]
      subgraph VNET["vnet-enterprise-hub<br/>10.20.0.0/16"]
        NSG["Workload NSG"]
        VM["vm-vpn-workload-01<br/>10.20.1.4"]
        NSG --> VM
      end
      GW --- P2S
      GW --- VNET
    end
    subgraph BR["Branch office"]
      LAN["192.168.100.0/24"]
      AP["Ubuntu strongSwan appliance<br/>192.168.100.4<br/>4.222.234.1 public"]
      TEST["Branch test VM<br/>192.168.100.36"]
      UDR["UDR: 10.20.0.0/16<br/>next hop 192.168.100.4"]
      LAN --- AP
      LAN --- TEST
      UDR --> AP
    end
    PC -->|"P2S VPN"| GW
    AP <-->|"S2S IPsec / IKEv2"| GW
```

## Addressing

| Network / endpoint | Address |
|---|---|
| Azure hub | `10.20.0.0/16` |
| Azure workload VM | `10.20.1.4` |
| Branch VNet | `192.168.100.0/24` |
| Branch LAN subnet | `192.168.100.32/27` |
| Branch VPN appliance | `192.168.100.4` |
| Branch VPN appliance public IP | `4.222.234.1` |
| Branch test VM | `192.168.100.36` |
| P2S pool | `172.20.0.0/24` |
| Observed P2S client address | `172.20.0.2` |

This is a logical diagram, not a resource-export diagram. It shows the two VPN access paths and the key private networks without implying that BGP was established.
