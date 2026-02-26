# IP Addressing Scheme

## Network Summary
| Field | Value |
|---|---|
| LAN Subnet | TBD (e.g. 192.168.1.0/24) |
| Gateway / Router | TBD |
| DNS (Pi-hole) | TBD |
| DHCP Range | TBD |

> Update this table once ISP router/gateway is confirmed and Pi-hole static IP is assigned.

## Static IP Assignments
| Hostname | Device | IP Address | MAC Address | Notes |
|---|---|---|---|---|
| pi-homelab | Raspberry Pi 5 | TBD | TBD | Docker host, Pi-hole |

## VLAN Plan (Future)
| VLAN ID | Name | Subnet | Purpose |
|---|---|---|---|
| 1 | Default | — | Untagged management |
| 10 | Servers | TBD | Pi and any future servers |
| 20 | IoT | TBD | Smart home / POE devices |
| 30 | Trusted | TBD | Personal devices |
| 40 | Guest | TBD | Isolated guest Wi-Fi |

> VLANs require configuring the TP-Link switch and a VLAN-capable router/AP.
> This is a Phase 2 item — get the flat network stable first.

## Port Assignments (TP-Link TL-SG1218MPE)
| Port | Connected Device | Speed | POE | Notes |
|---|---|---|---|---|
| 1 | Raspberry Pi 5 | 1G | No | Uplink to server |
| 2–17 | TBD | — | Yes (POE+) | Available for devices |
| 17–18 | TBD | 10G SFP+ | No | Uplink / future use |
