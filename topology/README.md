# Topology guide

![Labelled topology](topology.png)

`topology.png` is the real EVE-NG canvas with labels added. The unlabelled capture is [`eve-ng-canvas.png`](eve-ng-canvas.png).

## Lab export

[`eve-ng-lab.zip`](eve-ng-lab.zip) contains `Project.unl`, exported from EVE-NG with **Export** on 2026-12-06 (8,137 bytes, CRC-32 `0xf5ca8564`, same as the original export).

- It holds the topology only: nodes, networks, cabling and canvas positions.
- Every node has `config="0"`, so no startup configuration, password or key is inside. It was checked before upload.
- It does **not** contain VM images or licences. You need your own images (see below).
- The lab description text inside the file is the original task text written when the lab was created ("WAN routers ... Linux desktop"). The final design has no routers; see the table below.

### Import

1. EVE-NG web UI → **File manager** → **Import** → choose `eve-ng-lab.zip`.
2. Open the lab "Project".
3. Make sure these images exist on the EVE-NG host (names must match):
   - `fortinet-FGT-v7.0.12.M-build0523` (FortiGate-VM KVM image, from Fortinet; not included)
   - `linux-ubuntu-18.04-server` (Ubuntu desktop image; not included)
4. The `Internet-HQ` and `Internet-BR` clouds are EVE `pnet0` (Cloud0) networks. They only give Internet access if your EVE host's pnet0 bridge has a DHCP server and NAT upstream (in this lab: VMware NAT, gateway 192.168.248.2).
5. Start all nodes, then apply the FortiGate CLI scripts in [`../configs/fortigate`](../configs/fortigate).

## Devices and networks

| Name | EVE type | Image / network type | Role | Needs configuration |
| --- | --- | --- | --- | --- |
| FGT-HQ | qemu, 1 vCPU, 1 GB | fortinet-FGT-v7.0.12.M-build0523 | HQ firewall | Yes: [`FGT-HQ.cli`](../configs/fortigate/FGT-HQ.cli) |
| FGT-BR | qemu, 1 vCPU, 1 GB | fortinet-FGT-v7.0.12.M-build0523 | Branch firewall | Yes: [`FGT-BR.cli`](../configs/fortigate/FGT-BR.cli) |
| PC-HQ1 | qemu, 2 vCPU, 4 GB | linux-ubuntu-18.04-server | HQ client | DHCP only: [`PC-HQ1.md`](../configs/linux/PC-HQ1.md) |
| PC-HQ2 | qemu, 2 vCPU, 4 GB | linux-ubuntu-18.04-server | HQ client | DHCP only: [`PC-HQ2.md`](../configs/linux/PC-HQ2.md) |
| PC-BR1 | qemu, 2 vCPU, 4 GB | linux-ubuntu-18.04-server | Branch web server (BR-WEB) | DHCP reservation + web server: [`PC-BR1.md`](../configs/linux/PC-BR1.md) |
| PC-BR2 | qemu, 2 vCPU, 4 GB | linux-ubuntu-18.04-server | Branch client | DHCP only: [`PC-BR2.md`](../configs/linux/PC-BR2.md) |
| SW1 | network, bridge | EVE bridge | HQ LAN segment | No, cabling only |
| SW2 | network, bridge | EVE bridge | Branch LAN segment | No, cabling only |
| WAN | network, bridge | EVE bridge | WAN path 1, carries VPN1 | No, cabling only |
| WAN2 | network, bridge | EVE bridge | WAN path 2, carries VPN2 | No, cabling only |
| Internet-HQ | network, pnet0 | EVE Cloud0 | HQ Internet uplink | No (upstream = EVE host NAT) |
| Internet-BR | network, pnet0 | EVE Cloud0 | Branch Internet uplink | No (upstream = EVE host NAT) |

There is no switch or router image in the design. SW1, SW2, WAN and WAN2 are plain Layer-2 bridges inside EVE-NG. The only upstream router is the EVE host's NAT gateway behind Cloud0.

## Cabling

| Device | Port | EVE network | Address |
| --- | --- | --- | --- |
| FGT-HQ | port1 | SW1 | 192.168.10.1/24 |
| FGT-HQ | port2 | WAN | 10.0.0.1/30 |
| FGT-HQ | port3 | WAN2 | 10.0.1.1/30 |
| FGT-HQ | port4 | Internet-HQ (Cloud0) | DHCP, got 192.168.248.137/24 |
| FGT-BR | port1 | SW2 | 192.168.20.1/24 |
| FGT-BR | port2 | WAN | 10.0.0.2/30 |
| FGT-BR | port3 | WAN2 | 10.0.1.2/30 |
| FGT-BR | port4 | Internet-BR (Cloud0) | DHCP, got 192.168.248.138/24 |
| PC-HQ1 | e0 | SW1 | DHCP 192.168.10.101 |
| PC-HQ2 | e0 | SW1 | DHCP 192.168.10.100 |
| PC-BR1 | e0 | SW2 | DHCP reservation 192.168.20.10 |
| PC-BR2 | e0 | SW2 | DHCP 192.168.20.100 |

port5 and port6 on both FortiGates are not connected.

## Logical overlay

| Tunnel | Underlay | HQ end | Branch end | SD-WAN role |
| --- | --- | --- | --- | --- |
| VPN1 | WAN (port2) | 172.16.1.1 | 172.16.1.2 | Primary, priority 1, health check `HC_VPN1` |
| VPN2 | WAN2 (port3) | 172.16.2.1 | 172.16.2.2 | Backup, priority 10, health check `HC_VPN2` |

Both tunnels belong to SD-WAN zone `VPN_OVERLAY`. Inter-site policies and routes point at the zone, not at a single tunnel.
