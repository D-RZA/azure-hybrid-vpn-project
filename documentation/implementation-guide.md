# Implementation notes

## 1. Azure hub and Point-to-Site access

The Azure hub VNet is `vnet-enterprise-hub` with address space `10.20.0.0/16`. The VPN Gateway `vpngw-enterprise-p2s` was configured for P2S access.

P2S configuration:
- Tunnel type: OpenVPN (SSL)
- Authentication: Azure certificate
- Address pool: `172.20.0.0/24`
- Root certificate name: `P2SRootCert`

The Azure VPN Client was installed and configured on the Windows client. The connection was established and the client was assigned `172.20.0.2`.

## 2. Branch network and VPN appliance

The branch VNet is `vnet-branch-office` with address space `192.168.100.0/24`. The LAN subnet shown in the route-table association is `snet-branch-lan`, range `192.168.100.32/27`.

The branch VPN appliance is an Ubuntu 24.04 VM:
- VM: `vm-branch-vpn-appliance-01`
- Private IP: `192.168.100.4`
- Public IP: `4.222.234.1`

strongSwan was used for the IKEv2/IPsec connection. The appliance status output showed an established security association and the traffic selectors `192.168.100.0/24` and `10.20.0.0/16`.

## 3. Azure Site-to-Site connection

The Azure VPN Gateway public IP is `20.87.61.180`. The Azure connection `conn-hub-to-branch` showed status **Connected**. The Local Network Gateway represented the branch VPN endpoint and branch network.

## 4. Branch routing

The route table `rt-branch-to-azure` contains `route-to-azure`:
- Destination: `10.20.0.0/16`
- Next hop type: Virtual appliance
- Next hop: `192.168.100.4`

The route table was associated with `snet-branch-lan`.

## 5. Azure workload

The private workload VM is `vm-vpn-workload-01`, with private IP `10.20.1.4` in `snet-workload`. It was reached from the branch VPN appliance over the S2S path using SSH.
