# PC-HQ2

HQ client. First PC moved to DHCP; also used to open the FGT-HQ GUI.

| Item | Value |
| --- | --- |
| Site | HQ (192.168.10.0/24) |
| OS | Ubuntu Linux desktop (EVE image `linux-ubuntu-18.04-server`, MATE desktop), user `eve` |
| Interface | `eth0`, NetworkManager profile `netplan-eth0` |
| MAC (EVE first-MAC) | `50:00:00:04:00:00` |
| IPv4 | 192.168.10.100 via DHCP |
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
| Before DHCP existed | `eth0 UP` with no IPv4 address, profile `netplan-eth0` already `ipv4.method auto` | lab output |
| Lease | `eth0 UP 192.168.10.100/24`, `default via 192.168.10.1 dev eth0 proto dhcp` | lab output |
| Gateway | `ping -c 3 192.168.10.1` - 0% loss | lab output |
| Reached from Branch | PC-BR1 `ping -c 2 192.168.10.100` - 0% loss, TTL 62 | [11](../../screenshots/evidence/11-ping-all-pcs-from-pc-br1.png) |
| Internet (DNS + HTTP) | Not run from this PC; tested from PC-HQ1 and PC-BR2 | see docs/setup-and-verification.md |

## Console notes (EVE-NG HTML5 VNC)

- The VNC console drops Shift, Ctrl and sometimes the first character of fast input. Characters such as `: | > $ ( )` do not arrive.
- For long or shifted text, open the console's top tab (`•••••`) and use **Paste clipboard**.
- The desktop locks after a few minutes idle (user `eve`). To stop that during a demo: `gsettings set org.mate.screensaver lock-enabled false`.
