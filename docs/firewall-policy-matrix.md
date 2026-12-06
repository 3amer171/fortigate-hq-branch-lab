# Firewall policy matrix

Policies are evaluated top to bottom; the first match wins. Anything that matches no policy hits the implicit deny (policy 0), which is logged on both FortiGates (`set fwpolicy-implicit-log enable`).

## FGT-HQ

| Seq | ID | Name | From → To | Source → Destination | Services | Action | NAT | Auth | Security profiles |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | HQ-to-BR-WEB-Auth | port1 → VPN_OVERLAY | HQ-LAN → BR-WEB | HTTP, WEB-8080 | Accept | Off | Group `HQ-Users` | WF-LAB, AV-LAB, SSL certificate-inspection |
| 2 | 2 | HQ-to-BR | port1 → VPN_OVERLAY | HQ-LAN → BR-LAN | PING, SSH, HTTP, HTTPS | Accept | Off | - | WF-LAB, AV-LAB |
| 3 | 3 | BR-to-HQ | VPN_OVERLAY → port1 | BR-LAN → HQ-LAN | PING, SSH, HTTP, HTTPS | Accept | Off | - | WF-LAB, AV-LAB |
| 4 | 4 | HQ-to-Internet | port1 → port4 | HQ-LAN → all | DNS, HTTP, HTTPS, PING | Accept | **Source NAT** (port4 address) | - | WF-LAB, AV-LAB |
| - | 0 | Implicit deny | any → any | all → all | ALL | Deny | - | - | Logged |

## FGT-BR

| Seq | ID | Name | From → To | Source → Destination | Services | Action | NAT | Auth | Security profiles |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | HQ-to-BR | VPN_OVERLAY → port1 | HQ-LAN → BR-LAN | PING, SSH, HTTP, HTTPS, WEB-8080 | Accept | Off | - | WF-LAB, AV-LAB |
| 2 | 2 | BR-to-HQ | port1 → VPN_OVERLAY | BR-LAN → HQ-LAN | PING, SSH, HTTP, HTTPS | Accept | Off | - | WF-LAB, AV-LAB |
| 3 | 3 | BR-to-Internet | port1 → port4 | BR-LAN → all | DNS, HTTP, HTTPS, PING | Accept | **Source NAT** (port4 address) | - | WF-LAB, AV-LAB |
| - | 0 | Implicit deny | any → any | all → all | ALL | Deny | - | - | Logged |

All accept policies: schedule `always`, `logtraffic all`. Inter-site traffic is not NATed, so each site sees the real LAN source address.

## What each flow does

| Flow | Matches | Result | Tested |
| --- | --- | --- | --- |
| HQ PC → BR web server, HTTP/8080 | HQ policy 1, then BR policy 1 | Login page first; after login, allowed and scanned | **Actual**: login page shown, page loaded after `hquser` logged in ([08](../screenshots/evidence/08-auth-portal-pc-hq1.png), [10](../screenshots/evidence/10-auth-success-web-server-log.png)) |
| HQ PC → BR web server, banned URL `*blocked*` | HQ policy 1 + `WF-LAB` | Blocked, block page | **Actual**: "Local URLfilter Block", log shows `user="hquser" group="HQ-Users" policyid=1 action="blocked"` ([15](../screenshots/evidence/15-webfilter-block-page.png), [16](../screenshots/evidence/16-webfilter-log.png)) |
| HQ PC → BR web server, infected file | BR policy 1 + `AV-LAB` | Connection reset (flow-mode AV) | **Actual**: FGT-BR log `virus="EICAR_TEST_FILE" action="blocked"` ([17](../screenshots/evidence/17-antivirus-eicar-reset.png), [18](../screenshots/evidence/18-antivirus-log-fgt-br.png)) |
| HQ ↔ BR ping / SSH / HTTP(S) | HQ 2/3, BR 1/2 | Allowed over the SD-WAN zone | **Actual**: ping between all four PCs, 0% loss ([11](../screenshots/evidence/11-ping-all-pcs-from-pc-br1.png)) |
| HQ PC → Internet (DNS, HTTP, HTTPS, ping) | HQ policy 4 | Allowed, source-NATed to port4, WF + AV | **Actual**: PC-HQ1 DNS + `HTTP/1.1 200 OK` + ping 3/3; session `act=snat 192.168.10.101 → 192.168.248.137`, `policy_id=4`; `example.com/blocked` blocked by WF-LAB under policy 4 ([20](../screenshots/evidence/20-pc-hq1-internet-http-200.png), [21](../screenshots/evidence/21-pc-hq1-internet-blocked-and-ping.png), [evidence](evidence/internet-and-deny-fgt-hq.txt)) |
| BR PC → Internet (DNS, HTTP, HTTPS, ping) | BR policy 3 | Allowed, source-NATed to port4, WF + AV | **Actual**: PC-BR2 DNS + `HTTP/1.1 200 OK`; session `act=snat 192.168.20.100 → 192.168.248.138`, `policy_id=3`; `example.com/blocked` blocked under policy 3 ([22](../screenshots/evidence/22-pc-br2-dhcp-dns-internet-blocked.png), [23](../screenshots/evidence/23-pc-br2-internet-http-200-and-ping.png), [evidence](evidence/internet-fgt-br.txt)) |
| HQ PC → Internet, other service (e.g. SSH, SMTP) | no policy | Implicit deny, logged | **Expected** - not run |
| HQ PC → BR, other service (e.g. RDP 3389) | no policy | Implicit deny, logged | **Actual**: `nc` timed out; FGT-HQ log `dstport=3389 action="deny" policyid=0 service="RDP"` ([19](../screenshots/evidence/19-pc-hq1-dhcp-dns-implicit-deny.png), [evidence](evidence/internet-and-deny-fgt-hq.txt)) |
| Unauthenticated HQ PC → BR-WEB | HQ policy 1 | Redirected to the login page (8080 is an auth port) | **Actual** ([08](../screenshots/evidence/08-auth-portal-pc-hq1.png)) |

## Where Web Filter and Antivirus apply

| Profile | Applied on | Effect | Notes |
| --- | --- | --- | --- |
| `WF-LAB` (flow) | Every accept policy on both FortiGates | Local URL filter `LAB-URL-BLOCK` blocks `*blocked*` | FortiGuard category filters removed: the lab has no FortiGuard rating service, so category filters could block or mis-log ordinary sites |
| `AV-LAB` (flow) | Every accept policy on both FortiGates | Scans HTTP, blocks infected files | Built-in AV engine; signature DB from the image (no FortiGuard updates) |
| `certificate-inspection` | Every accept policy | SNI/certificate only, no decryption | HTTPS content is not scanned |

Because inter-site traffic passes two FortiGates, it is inspected twice: HQ → BR web traffic by HQ policy 1 and BR policy 1. In the EICAR test the Branch FortiGate blocked the file first.

## Authentication settings (FGT-HQ)

| Setting | Value |
| --- | --- |
| User / group | `hquser` in firewall group `HQ-Users` |
| Portal | `http://192.168.10.1:1000/fgtauth` |
| Extra auth port | TCP 8080 (`config user setting` → `config auth-ports`) |
| Auth timeout | 30 minutes |

## GUI screenshots

Firewall Policy page, *By Sequence* view:

- FGT-HQ: [`FGT-HQ-firewall-policies.png`](../screenshots/FGT-HQ-firewall-policies.png)
- FGT-BR: [`FGT-BR-firewall-policies.png`](../screenshots/FGT-BR-firewall-policies.png)

Both match the tables above, including NAT only on the Internet policies and logging on the implicit deny. More GUI pages (SD-WAN, IPsec, Web Filter, user groups, DHCP): [`screenshots/README.md`](../screenshots/README.md#other-gui-pages).

