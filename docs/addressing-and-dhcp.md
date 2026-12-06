# Addressing and DHCP

## Address plan

| Segment | Subnet | HQ side | Branch side | Notes |
| --- | --- | --- | --- | --- |
| HQ-LAN | 192.168.10.0/24 | FGT-HQ port1 .1 | - | DHCP pool .100-.199 |
| BR-LAN | 192.168.20.0/24 | - | FGT-BR port1 .1 | DHCP pool .100-.199, PC-BR1 reserved at .10 |
| WAN (path 1) | 10.0.0.0/30 | port2 .1 | port2 .2 | Underlay for VPN1 |
| WAN2 (path 2) | 10.0.1.0/30 | port3 .1 | port3 .2 | Underlay for VPN2 |
| VPN1 tunnel | 172.16.1.0/30 (/32 each end) | 172.16.1.1 | 172.16.1.2 | Health-check target `HC_VPN1` |
| VPN2 tunnel | 172.16.2.0/30 (/32 each end) | 172.16.2.1 | 172.16.2.2 | Health-check target `HC_VPN2` |
| Internet uplink | DHCP from EVE Cloud0 | port4 192.168.248.137/24 | port4 192.168.248.138/24 | Default route via 192.168.248.2 |

Static addresses: every FortiGate LAN, WAN and tunnel interface. Dynamic: the four PCs (DHCP) and the two Internet uplinks (DHCP from the EVE host).

## DHCP servers

| Setting | FGT-HQ | FGT-BR |
| --- | --- | --- |
| Server ID | 2 (ID 1 is the factory FortiLink server) | 2 |
| Interface | port1 | port1 |
| Pool | 192.168.10.100 - 192.168.10.199 | 192.168.20.100 - 192.168.20.199 |
| Gateway | 192.168.10.1 | 192.168.20.1 |
| Netmask | 255.255.255.0 | 255.255.255.0 |
| DNS | `dns-service default` (the FortiGate's system DNS) | same |
| Lease time | 604800 s (default) | 604800 s (default) |
| Reservation | none | PC-BR1, MAC 50:00:00:05:00:00 → 192.168.20.10 |

### The PC-BR1 reservation

PC-BR1 is the Branch web server. The `BR-WEB` object (192.168.20.10/32) and FGT-HQ policy 1 depend on that exact address. The reservation keeps the web server's identity fixed while the PC still uses DHCP. Policies that cover a whole LAN use `HQ-LAN` / `BR-LAN` instead, so dynamic clients never need their own objects.

The reserved address is outside the dynamic pool. FortiOS 7.0.12 accepted it without error and handed it out. Fortinet documents that a reservation only needs to be inside the interface subnet ([Fortinet KB](https://community.fortinet.com/t5/FortiGate/Technical-Tip-DHCP-reservation-outside-the-DHCP-range-but-within/ta-p/408262)); this lab confirms it on 7.0.12.

## Leases seen in the lab (actual output, 2026-12-06)

FGT-BR `execute dhcp lease-list` ([screenshot](../screenshots/evidence/09-fgt-br-dhcp-leases.png)):

```
port1
  IP              MAC-Address        Hostname   ...  SERVER-ID  Expiry
  192.168.20.100  50:00:00:06:00:00  ubuntu          2          Sun Dec 13 11:38:51 2026
  192.168.20.10   50:00:00:05:00:00  ubuntu          2          Sun Dec 13 11:38:49 2026
```

Client side:

| PC | Address | Gateway | Source |
| --- | --- | --- | --- |
| PC-HQ1 | 192.168.10.101/24 | 192.168.10.1 (proto dhcp) | `ip -br addr`, `ip route` on PC-HQ1 |
| PC-HQ2 | 192.168.10.100/24 | 192.168.10.1 (proto dhcp) | `ip -br addr`, `ip route` on PC-HQ2 |
| PC-BR1 | 192.168.20.10/24 (dynamic) | 192.168.20.1 | [screenshot 06](../screenshots/evidence/06-pc-br1-dhcp-reservation.png) |
| PC-BR2 | 192.168.20.100 | 192.168.20.1 | FGT-BR lease list |

Server-side lease lists for both sites are in [`evidence/internet-and-deny-fgt-hq.txt`](evidence/internet-and-deny-fgt-hq.txt) and [`evidence/internet-fgt-br.txt`](evidence/internet-fgt-br.txt).

Name resolution works on the clients (`getent hosts example.com`). With `dns-service default` the clients get the FortiGate's DNS server. On PC-BR1 that is `192.168.248.2`, the upstream NAT gateway that port4 learned by DHCP; the static system DNS (96.45.45.45 / 96.45.46.46) is not what clients receive while port4 is a DHCP client.

PC-BR1 keeps its reservation after a forced renew (connection down and up): [screenshot 24](../screenshots/evidence/24-pc-br1-reservation-after-renew.png).

Per-PC setup and checks: [`configs/linux`](../configs/linux).
