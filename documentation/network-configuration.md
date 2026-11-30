# Network configuration reference

| Item | Value |
|---|---|
| Azure hub VNet | `vnet-enterprise-hub` |
| Azure hub CIDR | `10.20.0.0/16` |
| Azure VPN Gateway | `vpngw-enterprise-p2s` |
| Azure VPN Gateway public IP | `20.87.61.180` |
| Azure S2S connection | `conn-hub-to-branch` |
| Branch VNet | `vnet-branch-office` |
| Branch VNet CIDR | `192.168.100.0/24` |
| Branch LAN subnet | `snet-branch-lan` |
| Branch LAN subnet CIDR | `192.168.100.32/27` |
| Branch VPN appliance | `vm-branch-vpn-appliance-01` |
| Branch appliance private IP | `192.168.100.4` |
| Branch appliance public IP | `4.222.234.1` |
| Branch test VM | `vm-branch-test-01` |
| Branch test VM private IP | `192.168.100.36` |
| Azure workload VM | `vm-vpn-workload-01` |
| Azure workload private IP | `10.20.1.4` |
| P2S address pool | `172.20.0.0/24` |
| Observed P2S client IP | `172.20.0.2` |

## User-defined route

| Property | Value |
|---|---|
| Route table | `rt-branch-to-azure` |
| Route | `route-to-azure` |
| Destination prefix | `10.20.0.0/16` |
| Next hop type | Virtual appliance |
| Next hop IP | `192.168.100.4` |
| Associated subnet | `snet-branch-lan` |

## Important routing distinction

The branch VPN appliance public IP `4.222.234.1` is the IPsec tunnel endpoint address. It is not the source address used by the workload NSG for traffic that has been decrypted and forwarded from the branch LAN. The workload NSG rule therefore allows the branch private network `192.168.100.0/24`, rather than the appliance's public IP.
