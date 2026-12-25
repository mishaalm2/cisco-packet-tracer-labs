# cisco-packet-tracer-labs

Networks I built and configured in Cisco Packet Tracer 9.

Open [`dhcp-arp-and-vlan-labs.pkt`](dhcp-arp-and-vlan-labs.pkt) in Packet Tracer. It holds four small networks side by side. The bank project has [its own file](bank-network/al-noor-bank.pkt).

## Inter-VLAN routing (router-on-a-stick)

Two VLANs share one switch. The router joins them over a single trunk link, using one subinterface per VLAN.

```mermaid
graph TD
  R["Router 2811 · RLab7<br/>Fa0/0.10 = 192.168.1.1<br/>Fa0/0.20 = 192.168.2.2"] ---|"802.1Q trunk · Fa0/5"| S["Switch 2960 · SLab7"]
  S ---|"VLAN 10"| A["PC8 · 192.168.1.5"]
  S ---|"VLAN 10"| B["PC9 · 192.168.1.6"]
  S ---|"VLAN 20"| C["PC10 · 192.168.2.10"]
  S ---|"VLAN 20"| D["PC11 · 192.168.2.15"]
```

Full configurations: [router](configs/RLab7-router.txt) and [switch](configs/SLab7-switch.txt).

## DHCP server

One server hands out addresses to three PCs and three laptops through a switch. The server is 192.168.0.1 and the network is 192.168.0.0/24. All six clients have a lease in the saved file, 192.168.0.2 to 192.168.0.7.

## Switching and ARP

| Network | Devices | Addresses |
|---|---|---|
| Four PCs on a switch | 4 PCs | 172.16.0.1 to 172.16.0.4, mask 255.255.0.0 |
| Mixed devices on a switch | 2 PCs, 1 laptop, 1 server | 10.0.0.1 to 10.0.0.4, mask 255.0.0.0 |

## Al Noor Bank network

A three-building bank network with VLANs, OSPF, DHCP relay and a guest Wi-Fi that can't reach internal systems. Group project of five students. Open [`al-noor-bank.pkt`](bank-network/al-noor-bank.pkt) or read the [design, configurations and tests](bank-network/README.md).

## Notes from the first labs

The earlier labs covered cables, addressing, network commands, router setup and VLAN 99. I didn't keep those Packet Tracer files, so I wrote down what each one covered in [networking-notes.md](networking-notes.md). The notes mention a DHCP problem that was still open. The saved file has it working.
