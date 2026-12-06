# PC-HQ1

HQ client. Used for the authentication, Web Filter and Antivirus tests and to reach the FGT-HQ GUI at `http://192.168.10.1`.

| Item | Value |
| --- | --- |
| Site | HQ (192.168.10.0/24) |
| OS | Ubuntu Linux desktop (EVE image `linux-ubuntu-18.04-server`, MATE desktop), user `eve` |
| Interface | `eth0`, NetworkManager profile `netplan-eth0` |
| MAC (EVE first-MAC) | `50:00:00:03:00:00` |
| IPv4 | 192.168.10.101 via DHCP |
| Gateway / DHCP server | 192.168.10.1 (FGT-HQ port1, DHCP server ID 2, pool 192.168.10.100-199) |
| DNS | Handed out by FGT-HQ (`dns-service default` = the FortiGate's own system DNS) |
| EVE connection | `e0` to SW1 |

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
FGT-HQ # execute dhcp lease-list port1
```

## Results from the lab (2026-12-06)

| Check | Result | Evidence |
| --- | --- | --- |
| Lease | `eth0 UP 192.168.10.101/24`, `default via 192.168.10.1 dev eth0 proto dhcp` | lab output 2026-12-06 |
| Gateway | `ping -c 2 192.168.10.1` - 0% loss | lab output |
| Same LAN | `ping -c 3 192.168.10.100` (PC-HQ2) - 0% loss | lab output |
| Authentication | Opening `http://192.168.20.10:8080` shows the FortiGate login page; after `hquser` logs in the page loads | [screenshots/evidence/08](../../screenshots/evidence/08-auth-portal-pc-hq1.png), [10](../../screenshots/evidence/10-auth-success-web-server-log.png) |
| Web Filter | `http://192.168.20.10:8080/blocked/` is blocked by `WF-LAB` | [15](../../screenshots/evidence/15-webfilter-block-page.png), [16](../../screenshots/evidence/16-webfilter-log.png) |
| Antivirus | Download of `eicar.com` is reset by `AV-LAB` | [17](../../screenshots/evidence/17-antivirus-eicar-reset.png), [18](../../screenshots/evidence/18-antivirus-log-fgt-br.png) |
| Internet (DNS + HTTP) | Resolves `example.com`, `HTTP/1.1 200 OK`, ping 8.8.8.8 3/3; `/blocked` gets the FortiGate block page; source-NATed to 192.168.248.137 | [20](../../screenshots/evidence/20-pc-hq1-internet-http-200.png), [21](../../screenshots/evidence/21-pc-hq1-internet-blocked-and-ping.png) |
| Implicit deny | `nc -vz -w 3 192.168.20.10 3389` times out, logged `policyid=0` | [19](../../screenshots/evidence/19-pc-hq1-dhcp-dns-implicit-deny.png) |

## Console notes (EVE-NG HTML5 VNC)

- The VNC console drops Shift, Ctrl and sometimes the first character of fast input. Characters such as `: | > $ ( )` do not arrive.
- For long or shifted text, open the console's top tab (`•••••`) and use **Paste clipboard**.
- The desktop locks after a few minutes idle (user `eve`). To stop that during a demo: `gsettings set org.mate.screensaver lock-enabled false`.
