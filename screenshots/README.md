# Screenshots

All images are real captures from the EVE-NG lab on 2026-12-06. Console captures were taken through the EVE-NG HTML5 console. They contain no passwords or keys.

## Firewall Policy page (GUI)

Taken from the FortiGate web GUI on a LAN PC (admin login over HTTP), 2026-12-07, Firefox at 50 % zoom, *By Sequence* view.

| File | What it shows |
| --- | --- |
| [`FGT-HQ-firewall-policies.png`](FGT-HQ-firewall-policies.png) | FGT-HQ from PC-HQ1: HQ-to-BR-WEB-Auth (group HQ-Users, HTTP + WEB-8080), HQ-to-BR, BR-to-HQ, HQ-to-Internet (NAT enabled), Implicit Deny (logging enabled). AV-LAB, WF-LAB and certificate-inspection on every accept policy |
| [`FGT-BR-firewall-policies.png`](FGT-BR-firewall-policies.png) | FGT-BR from PC-BR2: HQ-to-BR (includes WEB-8080), BR-to-HQ, BR-to-Internet (NAT enabled), Implicit Deny |

## Other GUI pages

| File | What it shows |
| --- | --- |
| [`gui/fgt-hq-sdwan-zones.png`](gui/fgt-hq-sdwan-zones.png) | FGT-HQ *Network > SD-WAN*: zone VPN_OVERLAY with members VPN1 and VPN2 |
| [`gui/fgt-hq-sdwan-performance-sla.png`](gui/fgt-hq-sdwan-performance-sla.png) | FGT-HQ Performance SLAs: HC_VPN1 (172.16.1.2) and HC_VPN2 (172.16.2.2), 0 % packet loss, ~1-2 ms latency |
| [`gui/fgt-hq-ipsec-tunnels.png`](gui/fgt-hq-ipsec-tunnels.png) | FGT-HQ *VPN > IPsec Tunnels*: VPN1 on WAN1 (port2) and VPN2 on WAN2 (port3), both Up |
| [`gui/fgt-hq-webfilter-wf-lab.png`](gui/fgt-hq-webfilter-wf-lab.png) | WF-LAB profile: static URL filter `*blocked*`, Wildcard, Block (opened in the editor and cancelled, nothing changed) |
| [`gui/fgt-hq-user-groups.png`](gui/fgt-hq-user-groups.png) | FGT-HQ user group HQ-Users with member hquser (used by the authentication policy) |
| [`gui/fgt-hq-dns-dynamic-from-port4.png`](gui/fgt-hq-dns-dynamic-from-port4.png) | FGT-HQ *Network > DNS*: static 96.45.45.45 / 96.45.46.46, and 192.168.248.2 obtained dynamically on INTERNET (port4) - the server the LAN clients receive |
| [`gui/fgt-br-sdwan-zones.png`](gui/fgt-br-sdwan-zones.png) | FGT-BR SD-WAN zone VPN_OVERLAY with VPN1 and VPN2 |
| [`gui/fgt-br-network-dashboard.png`](gui/fgt-br-network-dashboard.png) | FGT-BR network dashboard: 11 routes, 2 DHCP clients, 2 SD-WAN members, VPN1 to 10.0.0.1 and VPN2 to 10.0.1.1 up |
| [`gui/fgt-br-dhcp-leases-reserved.png`](gui/fgt-br-dhcp-leases-reserved.png) | FGT-BR DHCP leases: 192.168.20.100 (PC-BR2, not reserved) and PC-BR1 50:00:00:05:00:00 **Reserved** (the GUI shows its IP by the address-object name BR-WEB = 192.168.20.10) |

The red "FortiGate time is out of sync" banner appears because the VMs have no NTP/FortiGuard access; it does not affect the lab.

## Evidence

| # | File | What it shows |
| --- | --- | --- |
| 00 | [00-eve-topology-before-internet.png](evidence/00-eve-topology-before-internet.png) | EVE canvas after WAN2 was added, before the Internet clouds. Current topology: [../topology/topology.png](../topology/topology.png) |
| 01 | [01-fgt-hq-policy-cli.jpg](evidence/01-fgt-hq-policy-cli.jpg) | FGT-HQ `show firewall policy`: policies 2 `HQ-to-BR` and 3 `BR-to-HQ`, WF-LAB + AV-LAB, logging |
| 02 | [02-fgt-br-tunnels-sdwan-health.jpg](evidence/02-fgt-br-tunnels-sdwan-health.jpg) | FGT-BR: VPN1/VPN2 selectors 1/1, both health checks alive, members priority 1 and 10 |
| 03 | [03-fgt-br-routing-table.jpg](evidence/03-fgt-br-routing-table.jpg) | FGT-BR routing table: 192.168.10.0/24 via VPN1 (priority 1) and VPN2 (priority 10) |
| 04 | [04-site-to-site-ping.jpg](evidence/04-site-to-site-ping.jpg) | FGT-HQ pings 192.168.20.1 from 192.168.10.1 through the VPN, 0% loss |
| 05 | [05-fgt-hq-auth-group-policy.jpg](evidence/05-fgt-hq-auth-group-policy.jpg) | `HQ-Users` contains `hquser`; policy 1 requires the group for BR-WEB on HTTP/8080 |
| 06 | [06-pc-br1-dhcp-reservation.png](evidence/06-pc-br1-dhcp-reservation.png) | PC-BR1 `ip addr`: MAC 50:00:00:05:00:00, 192.168.20.10/24 dynamic |
| 07 | [07-fgt-hq-gui-policies-partial.png](evidence/07-fgt-hq-gui-policies-partial.png) | Early FGT-HQ GUI view from PC-HQ1 (columns cut off; taken before the Internet policy) |
| 08 | [08-auth-portal-pc-hq1.png](evidence/08-auth-portal-pc-hq1.png) | PC-HQ1 opening BR-WEB gets the FortiGate "Authentication Required" page |
| 09 | [09-fgt-br-dhcp-leases.png](evidence/09-fgt-br-dhcp-leases.png) | FGT-BR lease list: .10 (PC-BR1, reserved) and .100 (PC-BR2) |
| 10 | [10-auth-success-web-server-log.png](evidence/10-auth-success-web-server-log.png) | PC-BR1 web server log after login: `192.168.10.101 ... GET / 200` |
| 11 | [11-ping-all-pcs-from-pc-br1.png](evidence/11-ping-all-pcs-from-pc-br1.png) | PC-BR1 pings PC-BR2, PC-HQ2, PC-HQ1, 0% loss |
| 12 | [12-sdwan-failover-vpn1-dead.png](evidence/12-sdwan-failover-vpn1-dead.png) | FGT-BR with port2 down: `HC_VPN1 dead`, route to HQ via VPN2 only |
| 13 | [13-sdwan-recovery-vpn1-primary.png](evidence/13-sdwan-recovery-vpn1-primary.png) | After port2 is restored: VPN1 back as the priority-1 route |
| 14 | [14-sdwan-failover-ping-loss.png](evidence/14-sdwan-failover-ping-loss.png) | Continuous ping PC-BR1 → PC-HQ1 during failover and recovery: 56/60 |
| 15 | [15-webfilter-block-page.png](evidence/15-webfilter-block-page.png) | PC-HQ1 gets the Web Filter block page for `/blocked/` |
| 16 | [16-webfilter-log.png](evidence/16-webfilter-log.png) | FGT-HQ web filter log: user hquser, group HQ-Users, policy 1, WF-LAB, blocked |
| 17 | [17-antivirus-eicar-reset.png](evidence/17-antivirus-eicar-reset.png) | PC-HQ1 download of `eicar.com` is reset |
| 18 | [18-antivirus-log-fgt-br.png](evidence/18-antivirus-log-fgt-br.png) | FGT-BR antivirus log: `EICAR_TEST_FILE`, AV-LAB, blocked |
| 19 | [19-pc-hq1-dhcp-dns-implicit-deny.png](evidence/19-pc-hq1-dhcp-dns-implicit-deny.png) | PC-HQ1: DHCP address and route, DNS lookup, RDP to PC-BR1 times out (implicit deny), 8080 connects |
| 20 | [20-pc-hq1-internet-http-200.png](evidence/20-pc-hq1-internet-http-200.png) | PC-HQ1 reaches `example.com` over the Internet: `HTTP/1.1 200 OK` |
| 21 | [21-pc-hq1-internet-blocked-and-ping.png](evidence/21-pc-hq1-internet-blocked-and-ping.png) | PC-HQ1: `example.com/blocked` gets the FortiGate 403 block page; ping 8.8.8.8 3/3 |
| 22 | [22-pc-br2-dhcp-dns-internet-blocked.png](evidence/22-pc-br2-dhcp-dns-internet-blocked.png) | PC-BR2: DHCP address and route, DNS lookup, `example.com/blocked` blocked |
| 23 | [23-pc-br2-internet-http-200-and-ping.png](evidence/23-pc-br2-internet-http-200-and-ping.png) | PC-BR2: `HTTP/1.1 200 OK` from `example.com`; ping 8.8.8.8 2/3 |
| 24 | [24-pc-br1-reservation-after-renew.png](evidence/24-pc-br1-reservation-after-renew.png) | PC-BR1: connection down and up, address returns as reserved 192.168.20.10; client DNS server 192.168.248.2 |

Text output of the per-tunnel SD-WAN test is in [../docs/evidence/sdwan-failover-fgt-hq.txt](../docs/evidence/sdwan-failover-fgt-hq.txt).
