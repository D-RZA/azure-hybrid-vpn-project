# Testing and validation

## Point-to-Site

| Check | Evidence / observed result |
|---|---|
| Azure VPN Client connection | Connected |
| Assigned VPN client address | `172.20.0.2` |
| Tunnel type | OpenVPN (SSL) |
| Authentication | Azure certificate |
| Client routes | Azure network and P2S pool routes shown in client properties |

## Site-to-Site

| Check | Evidence / observed result |
|---|---|
| Azure S2S connection | `conn-hub-to-branch` showed Connected |
| strongSwan status | Established IKE/IPsec security association |
| Tunnel selectors | `192.168.100.0/24` and `10.20.0.0/16` |
| Branch route table | `10.20.0.0/16` via `192.168.100.4` |
| TCP/22 from branch appliance to workload | Successful |
| SSH login from branch appliance to workload | User confirmed successful after providing the correct private key |

TCP check performed on the branch VPN appliance:

```bash
nc -zv 10.20.1.4 22
```

Observed output:

```text
Connection to 10.20.1.4 22 port [tcp/ssh] succeeded!
```

SSH login target:

```bash
ssh -i ~/WORKLOAD-PRIVATE-KEY.pem azureadmin@10.20.1.4
```

## BGP status

BGP configuration was inspected and enabled during troubleshooting, with ASN `65515` and peer address `10.20.255.30` displayed in the gateway configuration. The BGP peers and learned routes views showed no established peer or learned route in the captured evidence. BGP is therefore not recorded as validated. The tested branch route was a static UDR.

## Evidence limitations

The successful final SSH login was confirmed by the user in the lab session, but the current screenshot set does not contain a screenshot of that final authenticated shell. The TCP port test and preceding SSH authentication troubleshooting are captured separately.
