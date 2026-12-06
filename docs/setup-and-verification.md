# Setup and verification

Results are marked **Actual** (captured from the lab on 2026-12-06, with the output or screenshot linked) or **Expected** (the check to run and what it should show; not yet captured).

## Setup order

1. **Import the lab** - [`topology/README.md`](../topology/README.md#import). Start all six nodes.
2. **First login on each FortiGate** - console, user `admin`, empty password; FortiOS forces a new password. Choose your own; it is not stored in this repository.
3. **Apply the FortiGate CLI scripts** - paste [`FGT-HQ.cli`](../configs/fortigate/FGT-HQ.cli) into FGT-HQ and [`FGT-BR.cli`](../configs/fortigate/FGT-BR.cli) into FGT-BR, one numbered section at a time. Replace every `<PLACEHOLDER>` with your own value as you type it. When `purge` asks *Do you want to continue? (y/n)*, answer `y`.
4. **Bring the PCs onto DHCP** - on each PC run `nmcli connection up netplan-eth0` (see [`configs/linux`](../configs/linux)).
5. **Start the Branch web server** on PC-BR1 - [`PC-BR1.md`](../configs/linux/PC-BR1.md#web-server-content-test-only).
6. **Run the checks below.**

Tips from the build:

- The console logs out after 5 minutes idle until `admintimeout 60` is applied; apply section 1 first.
- Long pastes into the EVE telnet console can drop or merge characters. Paste a section, then run `show <that section>` to confirm.
- The GUI only works over **HTTP** (`http://192.168.10.1`, `http://192.168.20.1`) from a LAN PC: the evaluation licence runs in low-encryption mode and the HTTPS admin page drops the TLS handshake.

## Design choices forced by the evaluation licence

| Item | Lab value | Production value |
| --- | --- | --- |
| IPsec encryption | `des-sha256` (only DES is offered in low-encryption mode) | `aes256-sha256` or AES-GCM |
| IPsec authentication | Factory certificate `Fortinet_Factory`, `peertype any` (accepts any genuine FortiGate certificate) | Pre-shared key, or a private CA with `peertype peer` |
| Admin GUI | HTTP on the LAN only | HTTPS with a trusted certificate |

No pre-shared key exists in this lab, so none needed removing from the published files.

---

## 1. Interfaces and WAN links

| Check | Command | Result |
| --- | --- | --- |
| WAN path 1 | `FGT-BR # execute ping 10.0.0.1` | **Actual**: 5/5, 0% loss |
| WAN path 2 | `FGT-BR # execute ping 10.0.1.1` | **Actual**: 5/5, 0% loss |
| Internet uplink HQ | `get system interface physical port4` | **Actual**: `mode: dhcp`, `ip: 192.168.248.137 255.255.255.0`, `status: up` |
| Internet uplink BR | same on FGT-BR | **Actual**: `ip: 192.168.248.138 255.255.255.0`, `status: up` |

## 2. DHCP

| Check | Command | Result |
| --- | --- | --- |
| Branch leases | `FGT-BR # execute dhcp lease-list` | **Actual**: 192.168.20.10 → 50:00:00:05:00:00, 192.168.20.100 → 50:00:00:06:00:00 ([09](../screenshots/evidence/09-fgt-br-dhcp-leases.png)) |
| PC-BR1 reservation | `ip addr` on PC-BR1 | **Actual**: `inet 192.168.20.10/24 ... dynamic` ([06](../screenshots/evidence/06-pc-br1-dhcp-reservation.png)) |
| HQ clients | `ip -br addr; ip route` on PC-HQ1 / PC-HQ2 | **Actual**: 192.168.10.101/24 and 192.168.10.100/24, `default via 192.168.10.1 proto dhcp` |
| HQ leases | `FGT-HQ # execute dhcp lease-list` | **Actual**: 192.168.10.100 → 50:00:00:04:00:00 (PC-HQ2), 192.168.10.101 → 50:00:00:03:00:00 (PC-HQ1), server ID 2 ([evidence](evidence/internet-and-deny-fgt-hq.txt)) |
| Reservation survives renew | PC-BR1: `nmcli connection down netplan-eth0; nmcli connection up netplan-eth0`, with `ip -br addr show eth0` before, between and after | **Actual**: 192.168.20.10 before; no IPv4 address while down; 192.168.20.10 again after the new DHCP exchange, `default via 192.168.20.1 proto dhcp` ([24](../screenshots/evidence/24-pc-br1-reservation-after-renew.png)) |
| Client DNS | `nmcli -g ip4.dns device show eth0` | **Actual**: `192.168.248.2` on PC-BR1 ([24](../screenshots/evidence/24-pc-br1-reservation-after-renew.png)). FGT-BR `get system dns` shows 96.45.45.45 / 96.45.46.46, so the client is getting the DNS server port4 learned from the upstream DHCP server (FortiOS uses it when `dns-server-override` is left at its default, enable) |

## 3. VPN, routing and inter-site traffic

| Check | Command | Result |
| --- | --- | --- |
| Tunnels up | `get vpn ipsec tunnel summary` | **Actual**: VPN1 and VPN2 `selectors(total,up): 1/1` ([02](../screenshots/evidence/02-fgt-br-tunnels-sdwan-health.jpg)) |
| SD-WAN members | `diagnose sys sdwan member` | **Actual**: `Member(1): interface: VPN1 ... priority: 1`, `Member(2): interface: VPN2 ... priority: 10` |
| Routes | `get router info routing-table all` | **Actual**: `192.168.10.0/24 [1/0] via VPN1 tunnel 10.0.0.1, [1/0]` and `via VPN2 tunnel 10.0.1.1, [10/0]` on FGT-BR ([03](../screenshots/evidence/03-fgt-br-routing-table.jpg)) |
| Site to site | `FGT-HQ # execute ping-options source 192.168.10.1` then `execute ping 192.168.20.1` | **Actual**: 5/5, 0% loss ([04](../screenshots/evidence/04-site-to-site-ping.jpg)) |
| PC to PC | From PC-BR1: `ping -c 2 192.168.20.100; ping -c 2 192.168.10.100; ping -c 2 192.168.10.101` | **Actual**: all 0% loss, TTL 62 across the VPN ([11](../screenshots/evidence/11-ping-all-pcs-from-pc-br1.png)); PC-HQ1 → PC-HQ2 also 0% loss |

## 4. Approved and blocked traffic

| Check | How | Result |
| --- | --- | --- |
| Login required for BR-WEB | PC-HQ1 Firefox → `http://192.168.20.10:8080` | **Actual**: FortiGate "Authentication Required" page ([08](../screenshots/evidence/08-auth-portal-pc-hq1.png)) |
| Approved after login | Log in as `hquser` | **Actual**: PC-BR1 server log `192.168.10.101 - - "GET / HTTP/1.1" 200` ([10](../screenshots/evidence/10-auth-success-web-server-log.png)) |
| Web Filter blocks a URL | `http://192.168.20.10:8080/blocked/` | **Actual**: block page "Local URLfilter Block"; FGT-HQ log `user="hquser" group="HQ-Users" policyid=1 profile="WF-LAB" action="blocked"` ([15](../screenshots/evidence/15-webfilter-block-page.png), [16](../screenshots/evidence/16-webfilter-log.png)) |
| Antivirus blocks a file | `http://192.168.20.10:8080/eicar.com` | **Actual**: connection reset; FGT-BR log `virus="EICAR_TEST_FILE" profile="AV-LAB" action="blocked"` ([17](../screenshots/evidence/17-antivirus-eicar-reset.png), [18](../screenshots/evidence/18-antivirus-log-fgt-br.png)) |
| Service not in any policy | From PC-HQ1: `nc -vz -w 3 192.168.20.10 3389` | **Actual**: `timed out`; FGT-HQ traffic log `dstport=3389 dstintf="VPN1" action="deny" policyid=0 service="RDP"` ([19](../screenshots/evidence/19-pc-hq1-dhcp-dns-implicit-deny.png), [evidence](evidence/internet-and-deny-fgt-hq.txt)) |

Reading the logs on a FortiGate without a disk:

```
execute log filter reset
execute log filter device memory
execute log filter category 3      # 3 = web filter, 2 = antivirus, 0 = traffic
execute log display
```

## 5. Internet access at both sites

| Check | How | Result |
| --- | --- | --- |
| FGT-HQ reaches the Internet | `execute ping-options reset` then `execute ping 8.8.8.8` | **Actual**: 4/5 replies, ~52 ms |
| FGT-BR reaches the Internet | same on FGT-BR | **Actual**: 4/5 replies, ~52 ms |
| Default route | `get router info routing-table all` | **Actual**: `S* 0.0.0.0/0 [5/0] via 192.168.248.2, port4` on FGT-HQ |
| HQ client DNS + HTTP | PC-HQ1: `getent hosts example.com` then `wget --server-response --spider example.com/` | **Actual**: resolves (2606:4700:10::6814:179a ...), `HTTP/1.1 200 OK` from 104.20.23.154 ([20](../screenshots/evidence/20-pc-hq1-internet-http-200.png)) |
| HQ client ping | PC-HQ1: `ping -c 3 8.8.8.8` | **Actual**: 3/3, 0% loss, ttl 127 ([21](../screenshots/evidence/21-pc-hq1-internet-blocked-and-ping.png)) |
| HQ source NAT | `diagnose sys session filter src 192.168.10.101`, `filter dst 8.8.8.8`, `diagnose sys session list` | **Actual**: `act=snat 192.168.10.101:3905->8.8.8.8:8(192.168.248.137:64321)`, `policy_id=4` ([evidence](evidence/internet-and-deny-fgt-hq.txt)) |
| HQ Web Filter on Internet traffic | PC-HQ1: `wget --server-response --spider example.com/blocked` | **Actual**: `HTTP/1.1 403 Forbidden` (FortiGate block page); FGT-HQ log `policyid=4 dstintf="port4" profile="WF-LAB" action="blocked" url="http://example.com/blocked"` ([21](../screenshots/evidence/21-pc-hq1-internet-blocked-and-ping.png)) |
| Branch client DNS + HTTP | PC-BR2: same commands | **Actual**: resolves, `HTTP/1.1 200 OK` ([22](../screenshots/evidence/22-pc-br2-dhcp-dns-internet-blocked.png), [23](../screenshots/evidence/23-pc-br2-internet-http-200-and-ping.png)) |
| Branch client ping | PC-BR2: `ping -c 3 8.8.8.8` | **Actual**: 2/3; a 90-ping run got 80/90 (11% loss). PC-HQ1's 90-ping run got 78/90 (13% loss). Cause of the Internet-side loss not investigated ([23](../screenshots/evidence/23-pc-br2-internet-http-200-and-ping.png)) |
| Branch source NAT | same session filter with `src 192.168.20.100` on FGT-BR | **Actual**: `act=snat 192.168.20.100:2916->8.8.8.8:8(192.168.248.138:63332)`, `policy_id=3` ([evidence](evidence/internet-fgt-br.txt)) |
| Branch Web Filter on Internet traffic | PC-BR2: `wget --server-response --spider example.com/blocked` | **Actual**: `HTTP/1.1 403 Forbidden`; FGT-BR log `policyid=3 profile="WF-LAB" action="blocked"` ([22](../screenshots/evidence/22-pc-br2-dhcp-dns-internet-blocked.png), [evidence](evidence/internet-fgt-br.txt)) |

Note: `wget -S` is written as `--server-response` because the VNC console drops the Shift key.

## 6. SD-WAN failover and recovery

### Proving the traffic changes tunnels

Three independent signals, all captured on FGT-HQ while pinging from the HQ LAN address 192.168.10.1 to PC-BR1 (192.168.20.10). Full output: [`evidence/sdwan-failover-fgt-hq.txt`](evidence/sdwan-failover-fgt-hq.txt).

1. **Per-tunnel counters** - `get vpn ipsec tunnel summary` before and after each 50-ping run. Both tunnels always carry health-check probes, so compare the difference between them.
2. **Session egress interface** - `diagnose sys session filter dst 192.168.20.10`, `filter proto 1`, `diagnose sys session list`; read `dev=0->N`. Map N with `diagnose netlink interface list VPN1` (index 17) and `VPN2` (index 18).
3. **SD-WAN state** - `diagnose sys sdwan health-check` and the routing table.

Failure is simulated by disabling the VPN1 underlay: `config system interface` → `edit port2` → `set status down`.

| Phase | Health checks | Route to 192.168.20.0/24 | Tunnel counters during 50 pings | Session egress | Pings | Result |
| --- | --- | --- | --- | --- | --- | --- |
| Both up | both alive | VPN1 [1/0] and VPN2 [10/0] | VPN1 tx +246, VPN2 tx +196 (≈50 extra on VPN1) | `dev=0->17` = **VPN1** | 50/50 | **Actual** |
| port2 down | `HC_VPN1 state(dead) packet-loss(100%)`, `HC_VPN2 alive` | VPN2 only | VPN1 rx +0, VPN2 rx +277 | `dev=0->18` = **VPN2** | 50/50 | **Actual** |
| port2 up | both alive | VPN1 primary again | VPN1 re-negotiated (counters restart at 96) | `dev=0->17` = **VPN1** | 30/30 | **Actual** |

Client view of the same behaviour, run earlier with FGT-BR port2 down and up: PC-BR1 → PC-HQ1, 60 pings, 56 received (6% loss across failover and recovery) ([12](../screenshots/evidence/12-sdwan-failover-vpn1-dead.png), [13](../screenshots/evidence/13-sdwan-recovery-vpn1-primary.png), [14](../screenshots/evidence/14-sdwan-failover-ping-loss.png)).

Always restore the link afterwards: `set status up` on port2.
