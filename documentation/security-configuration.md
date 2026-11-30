# Security configuration

## Workload network security group

The workload VM's NSG contains the following custom inbound SSH rules:

| Rule name | Priority | Source | Destination port | Protocol | Action |
|---|---:|---|---:|---|---|
| `Allow-SSH-From-P2S-VPN` | 100 | `172.20.0.2/32` | 22 | TCP | Allow |
| `Allow-SSH-From-Branch-LAN` | 110 | `192.168.100.0/24` | 22 | TCP | Allow |

The first rule permits SSH from the observed P2S client address. The second permits SSH from the branch private network over the S2S connection.

## SSH authentication

The workload VM uses public-key SSH authentication. The branch VPN appliance initially reached TCP port 22 but the SSH login was rejected because it did not have the private key corresponding to the workload VM's authorized public key. After the correct workload key was made available to the branch appliance, the user confirmed that SSH login succeeded.

## IP address roles

- `4.222.234.1`: branch VPN appliance public endpoint used by the S2S VPN.
- `192.168.100.4`: branch VPN appliance private address and UDR next hop.
- `192.168.100.0/24`: branch network source range allowed by the workload NSG.
- `172.20.0.2`: observed P2S client address.

## Key handling

Private keys and certificate private material are not included in this repository. The Azure lab resources are scheduled for deletion after documentation review.
