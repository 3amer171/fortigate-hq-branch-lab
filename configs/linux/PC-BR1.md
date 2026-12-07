# PC-BR1

**Branch web server (BR-WEB).** It always receives 192.168.20.10 from a DHCP reservation on FGT-BR, so the `BR-WEB` address object and FGT-HQ policy 1 (authenticated HQ access) keep matching it even though the PC uses DHCP.

| Item | Value |
| --- | --- |
| Site | Branch (192.168.20.0/24) |
| OS | Ubuntu Linux desktop (EVE image `linux-ubuntu-18.04-server`, MATE desktop), user `eve` |
| Interface | `eth0`, NetworkManager profile `netplan-eth0` |
| MAC (EVE first-MAC) | `50:00:00:05:00:00` |
| IPv4 | 192.168.20.10 (reserved) via DHCP |
| Gateway / DHCP server | 192.168.20.1 (FGT-BR port1, DHCP server ID 2, pool 192.168.20.100-199) |
| DNS | Handed out by FGT-BR (`dns-service default` = the FortiGate's own system DNS) |
| EVE connection | `e0` to SW2 |

## DHCP setup

The PC uses NetworkManager. Its existing profile `netplan-eth0` is already set to DHCP, so no static address is configured.

```bash
# 1. Identify the active connection and interface
nmcli -t -f NAME,DEVICE,TYPE connection show --active
nmcli device status

# 2. Confirm (or set) IPv4 to DHCP
nmcli -g ipv4.method,ipv4.addresses,ipv4.gateway connection show netplan-eth0
sudo nmcli connection modify netplan-eth0 ipv4.method auto ipv4.addresses "" ipv4.gateway "" ipv4.dns ""

# 3. Request or renew the lease
nmcli connection up netplan-eth0
# or, to force a fresh lease:
sudo nmcli connection down netplan-eth0 && sudo nmcli connection up netplan-eth0
```

In the lab, `nmcli connection up netplan-eth0` worked without `sudo` from the desktop session.

## Verification

```bash
ip -br addr show eth0          # address and prefix
ip route show default          # default gateway
nmcli -g IP4.DNS device show eth0
nmcli -f DHCP4 device show eth0  # subnet_mask, routers, domain_name_servers, lease time
```

Check the lease on the FortiGate as well:

```
FGT-BR # execute dhcp lease-list port1
```

## Why the reservation matters

`BR-WEB` (192.168.20.10/32) is used by FGT-HQ policy 1 `HQ-to-BR-WEB-Auth`: HQ users must log in before they reach the web server. If PC-BR1 took a random address from the pool, that policy would point at the wrong host. The reservation is keyed on the MAC address, which EVE-NG keeps fixed as the node's first MAC.

```
config system dhcp server
    edit 2
        config reserved-address
            edit 1
                set type mac
                set ip 192.168.20.10
                set mac 50:00:00:05:00:00
                set action reserved
                set description "PC-BR1-BR-WEB"
            next
        end
    next
end
```

The reserved address sits outside the dynamic pool. FortiOS 7.0.12 accepted it and handed it out (lease list above). It is handed out again after a forced renew (`nmcli connection down netplan-eth0; nmcli connection up netplan-eth0`): [24](../../screenshots/evidence/24-pc-br1-reservation-after-renew.png).

Find the MAC three ways: `ip -br link show eth0` on the PC, `get system arp` on FGT-BR after a ping, or the node's **First Eth MAC Address** in EVE-NG.

## Web server content (test only)

```bash
cd ~ ; mkdir -p www/blocked ; cd www
echo 'Branch web server OK (PC-BR1)' > index.html
echo 'This page should be BLOCKED' > blocked/index.html
# eicar.com = the standard EICAR antivirus test string from https://www.eicar.org (68 bytes + newline)
# expected md5sum of the file: 69630e4574ec6798239b091cda43dca0
python3 -m http.server 8080
```

The EICAR file is not stored in this repository so that GitHub and local antivirus do not flag it.

## Results from the lab (2026-12-06)

| Check | Result | Evidence |
| --- | --- | --- |
| Reservation | `eth0 ... link/ether 50:00:00:05:00:00 ... inet 192.168.20.10/24 ... dynamic` | [06](../../screenshots/evidence/06-pc-br1-dhcp-reservation.png) |
| Lease on FGT-BR | `192.168.20.10  50:00:00:05:00:00  ubuntu` in `execute dhcp lease-list` | [09](../../screenshots/evidence/09-fgt-br-dhcp-leases.png) |
| Web server | `python3 -m http.server 8080` - `Serving HTTP on 0.0.0.0 port 8080` | [10](../../screenshots/evidence/10-auth-success-web-server-log.png) |
| Pings | PC-BR2, PC-HQ2, PC-HQ1 - 0% loss | [11](../../screenshots/evidence/11-ping-all-pcs-from-pc-br1.png) |
| SD-WAN failover (client view) | 60 pings to PC-HQ1 across failover and recovery - 56 received (6% loss) | [14](../../screenshots/evidence/14-sdwan-failover-ping-loss.png) |
| Internet (DNS + HTTP) | Not run from this PC; tested from PC-HQ1 and PC-BR2 | see docs/setup-and-verification.md |

## Console notes (EVE-NG HTML5 VNC)

- The VNC console drops Shift, Ctrl and sometimes the first character of fast input. Characters such as `: | > $ ( )` do not arrive.
- For long or shifted text, open the console's top tab (`•••••`) and use **Paste clipboard**.
- The desktop locks after a few minutes idle (user `eve`). To stop that during a demo: `gsettings set org.mate.screensaver lock-enabled false`.
