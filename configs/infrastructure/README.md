# Infrastructure (EVE-NG networks)

None of the infrastructure needs a configuration file. Everything outside the two FortiGates and the four PCs is an EVE-NG network object:

| EVE network | Type | Connected ports | Purpose | Configuration |
| --- | --- | --- | --- | --- |
| SW1 | bridge | FGT-HQ port1, PC-HQ1 e0, PC-HQ2 e0 | HQ-LAN 192.168.10.0/24 | None (Layer-2 bridge) |
| SW2 | bridge | FGT-BR port1, PC-BR1 e0, PC-BR2 e0 | BR-LAN 192.168.20.0/24 | None (Layer-2 bridge) |
| WAN | bridge | FGT-HQ port2, FGT-BR port2 | WAN path 1, 10.0.0.0/30, carries VPN1 | None |
| WAN2 | bridge | FGT-HQ port3, FGT-BR port3 | WAN path 2, 10.0.1.0/30, carries VPN2 | None |
| Internet-HQ | pnet0 (Cloud0) | FGT-HQ port4 | Internet uplink, DHCP from the EVE host network | None in the lab; relies on the EVE host |
| Internet-BR | pnet0 (Cloud0) | FGT-BR port4 | Internet uplink, DHCP from the EVE host network | None in the lab; relies on the EVE host |

## Upstream for the Internet clouds

In this lab, EVE-NG runs as a VMware VM whose management interface (pnet0) is on a VMware NAT network:

| Item | Value seen in the lab |
| --- | --- |
| EVE-NG host | 192.168.248.136 |
| NAT gateway / DHCP | 192.168.248.2 (VMware NAT) |
| FGT-HQ port4 lease | 192.168.248.137/24, default route via 192.168.248.2 (distance 5) |
| FGT-BR port4 lease | 192.168.248.138/24, default route via 192.168.248.2 (distance 5) |

If your EVE host uses a different network, the FortiGates simply take whatever DHCP lease pnet0 provides. Nothing in the FortiGate scripts depends on the 192.168.248.0/24 range.

## Changes made to the original lab

1. Added network **WAN2** and connected port3 on both FortiGates (second WAN path for SD-WAN).
2. Added **Internet-HQ** and **Internet-BR** (pnet0) and connected port4 on both FortiGates.
3. An earlier `WAN-TEST` Linux node that was cabled to FGT-HQ port3/port4 is no longer part of the lab; those ports are now used by WAN2 and Internet-HQ.

EVE-NG attached the new links while the FortiGates were running. Both FortiGates saw the ports come up without a reboot.
