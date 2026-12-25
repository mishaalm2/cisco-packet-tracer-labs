# Bank network

Design for a bank with three buildings, built in Cisco Packet Tracer. This was a group project of five students. The Packet Tracer file isn't here, so this page describes the design.

```mermaid
graph TD
  RA["R-A · Main Branch"] ---|"172.16.12.0/30"| RB["R-B · Customer Service Center"]
  RA ---|"172.16.13.0/30"| RC["R-C · Administration and Data Center"]
  RB ---|"172.16.23.0/30"| RC
  RA --- SA["SW-A<br/>VLANs 10, 20, 60"]
  RB --- SB["SW-B<br/>VLANs 30, 40, 60"]
  RC --- SC["SW-C-Dept<br/>VLANs 10, 40, 50, 70"]
  SC --- SS["SW-C-Server<br/>DHCP, core banking, backup"]
```

## VLANs and addresses

| VLAN | Name | Building A | Building B | Building C |
|---|---|---|---|---|
| 10 | Admin | 10.1.10.0/24 | | 10.3.10.0/24 |
| 20 | Tellers | 10.1.20.0/24 | | |
| 30 | Customer Service | | 10.2.30.0/24 | |
| 40 | IT Support | | 10.2.40.0/24 | 10.3.40.0/24 |
| 50 | Staff Wi-Fi | | | 10.3.50.0/24 |
| 60 | Customer Wi-Fi | 10.1.60.0/24 | 10.2.60.0/24 | |
| 70 | Servers | | | 10.3.70.0/24 |

The gateway is the `.1` address in every network.

## How it works

- **Routing between VLANs:** each building's router has one subinterface per VLAN (router-on-a-stick).
- **Routing between buildings:** OSPF, process 1, area 0. R-A also has a static route to the server network as a backup path.
- **Addresses:** one DHCP server (10.3.70.10) serves all three buildings. The routers pass requests to it with `ip helper-address`.
- **Guest Wi-Fi:** the `CUST-WIFI` access list allows DHCP and blocks everything internal.

## Tests

| Test | Result |
|---|---|
| PC in Building A asks for an address | Received 10.1.20.11 from the server in Building C |
| Ping from Building A to the DHCP server | 0% loss |
| Ping from Building A to Building B | 0% loss |
| Ping between VLAN 20 and VLAN 10 | Works |
| Customer Wi-Fi to an internal server | Blocked, 100% loss |
