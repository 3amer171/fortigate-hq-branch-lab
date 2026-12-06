# Enterprise Site-to-Site Connectivity: HQ to Branch Deployment with FortiGate

FortiGate HQ–Branch network lab built in EVE-NG. Two FortiGate firewalls connect the HQ and BR sites over **two WAN paths** with **two IPsec tunnels joined by SD-WAN** (primary/backup with health checks), **local Internet access with source NAT at each site**, **DHCP for the LAN clients**, realistic firewall policies, captive-portal user authentication, and **Web Filter** and **Antivirus** security profiles. Verified with ping, routing tables, per-tunnel counters, log entries and blocked-page tests. High Availability is out of scope.

Graduation project, FortiOS Administrator course (Creativa, 13 Oct – 3 Dec 2026).

![Topology](topology/topology.png)

## Contents

| Path | What it holds |
| --- | --- |
| [`topology/`](topology/) | Labelled topology image, raw EVE canvas, EVE-NG lab export ([`eve-ng-lab.zip`](topology/eve-ng-lab.zip)), cabling guide |
| [`configs/fortigate/`](configs/fortigate/) | CLI scripts [`FGT-HQ.cli`](configs/fortigate/FGT-HQ.cli) and [`FGT-BR.cli`](configs/fortigate/FGT-BR.cli) |
| [`configs/linux/`](configs/linux/) | DHCP setup and checks per PC: [`PC-HQ1`](configs/linux/PC-HQ1.md), [`PC-HQ2`](configs/linux/PC-HQ2.md), [`PC-BR1`](configs/linux/PC-BR1.md) (web server), [`PC-BR2`](configs/linux/PC-BR2.md) |
| [`configs/infrastructure/`](configs/infrastructure/) | EVE bridge and Cloud0 networks (cabling only) |
| [`docs/addressing-and-dhcp.md`](docs/addressing-and-dhcp.md) | Address plan, DHCP servers, the PC-BR1 reservation |
| [`docs/firewall-policy-matrix.md`](docs/firewall-policy-matrix.md) | Policies on both FortiGates, NAT, auth, where WF/AV apply, deny behaviour |
| [`docs/setup-and-verification.md`](docs/setup-and-verification.md) | Build order and every test, marked Actual or Expected |
| [`screenshots/`](screenshots/) | Real lab captures with captions, including the Firewall Policy GUI page of [FGT-HQ](screenshots/FGT-HQ-firewall-policies.png) and [FGT-BR](screenshots/FGT-BR-firewall-policies.png) |

## Design at a glance

| Area | HQ (FGT-HQ) | Branch (FGT-BR) |
| --- | --- | --- |
| LAN (port1) | 192.168.10.0/24, gateway .1 | 192.168.20.0/24, gateway .1 |
| DHCP | Pool .100–.199 | Pool .100–.199, **PC-BR1 reserved at .10** (Branch web server) |
| WAN path 1 (port2) | 10.0.0.1/30 | 10.0.0.2/30 |
| WAN path 2 (port3) | 10.0.1.1/30 | 10.0.1.2/30 |
| Internet (port4) | DHCP from EVE Cloud0, source NAT | DHCP from EVE Cloud0, source NAT |
| VPN | VPN1 over port2 (**primary**), VPN2 over port3 (**backup**), IKEv2, route-based | mirror |
| SD-WAN | Zone `VPN_OVERLAY`, ping health check per tunnel | mirror |
| Routing | Other LAN via the SD-WAN zone + blackhole at distance 254; default route from DHCP on port4 | mirror |
| Authentication | Group `HQ-Users` must log in to reach the Branch web server | - |
| Security profiles | `WF-LAB` (local URL filter), `AV-LAB` (HTTP antivirus) on every accept policy | same |
| Accounts | Hostname, 60-min admin timeout, read-only `auditor` (profile `Auditor-RO`) | same |

## Device inventory

| Device | Software | Interfaces used | Role |
| --- | --- | --- | --- |
| FGT-HQ | FortiGate-VM64-KVM, **FortiOS v7.0.12 build 0523 (GA)**, evaluation licence | port1–port4 | HQ firewall, DHCP server, VPN/SD-WAN hub end, captive portal |
| FGT-BR | same | port1–port4 | Branch firewall, DHCP server (with reservation), VPN/SD-WAN end |
| PC-HQ1, PC-HQ2 | Ubuntu Linux desktop (EVE image `linux-ubuntu-18.04-server`) | eth0 | HQ clients |
| PC-BR1 | same | eth0 | Branch web server `BR-WEB` (Python `http.server` on TCP 8080) |
| PC-BR2 | same | eth0 | Branch client |
| SW1, SW2, WAN, WAN2 | EVE-NG bridge networks | - | Layer-2 segments, no configuration |
| Internet-HQ, Internet-BR | EVE-NG `pnet0` (Cloud0) | - | Internet uplinks via the EVE host's NAT (192.168.248.2 in this lab) |

## Dependencies

- EVE-NG (Community edition used) with KVM.
- FortiGate-VM KVM image `fortinet-FGT-v7.0.12.M-build0523` and an Ubuntu desktop image `linux-ubuntu-18.04-server`. **Not included** - obtain them yourself; no vendor images or licences are stored here.
- An EVE host whose `pnet0` network gives DHCP and NAT to the Internet (for the Internet uplinks).
- A browser with access to EVE-NG for the HTML5 consoles.

## Reproduce it

1. Import [`topology/eve-ng-lab.zip`](topology/eve-ng-lab.zip) - steps in [`topology/README.md`](topology/README.md#import).
2. Start the nodes. Log in to each FortiGate console as `admin` and set your own password.
3. Paste [`FGT-HQ.cli`](configs/fortigate/FGT-HQ.cli) and [`FGT-BR.cli`](configs/fortigate/FGT-BR.cli) section by section, replacing the `<PLACEHOLDER>` values.
4. Put the PCs on DHCP (`nmcli connection up netplan-eth0`) and start the web server on PC-BR1 ([`PC-BR1.md`](configs/linux/PC-BR1.md)).
5. Run the checks in [`docs/setup-and-verification.md`](docs/setup-and-verification.md).

The `.cli` files are the command sets that were applied. The `.conf` files are the full running configuration of each FortiGate after all tests:

| File | Source | Sanitised |
| --- | --- | --- |
| [`FGT-HQ.conf`](configs/fortigate/FGT-HQ.conf) | `show` on the FGT-HQ console (FortiOS 7.0.12 build0523), 2026-12-06 | 25 `ENC` values replaced with `ENC <REMOVED>` |
| [`FGT-BR.conf`](configs/fortigate/FGT-BR.conf) | `show` on the FGT-BR console, 2026-12-06 | 24 `ENC` values replaced with `ENC <REMOVED>` |

`show` prints the same content and `#config-version` header as a GUI backup. The removed values are the encrypted admin, `auditor` and (on FGT-HQ) `hquser` passwords and the passphrases of the built-in certificates and SSH keys. The output contained no private keys. To restore one: put real passwords back in place of `<REMOVED>` (or delete those lines), then use *System > Configuration > Restore*.

## Results

| Test | Result |
| --- | --- |
| WAN paths, tunnels, routing, site-to-site ping | **Actual**: pass |
| DHCP leases and PC-BR1 reservation (also after a forced renew) | **Actual**: pass |
| Ping between all four PCs | **Actual**: pass, 0% loss |
| Authentication before reaching the Branch web server | **Actual**: pass |
| Web Filter block / Antivirus (EICAR) block | **Actual**: pass, with log entries |
| SD-WAN failover and recovery, proven with per-tunnel counters and session egress interface | **Actual**: pass ([details](docs/setup-and-verification.md#6-sd-wan-failover-and-recovery)) |
| Internet from both FortiGates | **Actual**: pass (ping 8.8.8.8) |
| Internet from LAN clients through source NAT (both sites) | **Actual**: pass - DNS, HTTP 200, ping, `act=snat` session ([details](docs/setup-and-verification.md#5-internet-access-at-both-sites)) |
| Web Filter on Internet traffic (both sites) | **Actual**: pass - `example.com/blocked` blocked, logged under the Internet policy |
| Implicit deny for unlisted services | **Actual**: pass - RDP to PC-BR1 dropped, logged `policyid=0 action="deny"` |

## Lab-specific limitations

- **DES only.** The evaluation licence is low-encryption, so IPsec uses `des-sha256` and the admin GUI works over HTTP only. Use AES and HTTPS with a full licence.
- **Certificate authentication with the factory certificate** (`peertype any`) instead of a pre-shared key. Fine for a lab; use a PSK or a private CA in production.
- **No FortiGuard.** Web Filter uses a local URL list; Antivirus uses the image's built-in signatures.

## Missing

Nothing from the publishing brief is outstanding. Out of scope by design: High Availability.

## Repository notes

The original empty placeholder file `Topology` was replaced by the `topology/` folder (a file and folder differing only in case break checkouts on Windows and macOS). The placeholders `Presentation` and `Configration file` are left as they were.
