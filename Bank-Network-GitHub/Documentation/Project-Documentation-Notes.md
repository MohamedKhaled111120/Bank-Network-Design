# Project Documentation Notes

## Included source files

- `Packet-Tracer/Bank_Project.pkt`: original Packet Tracer project supplied for this portfolio.
- `Documentation/Original-Configuration-Steps.txt`: original configuration workflow supplied with the project.
- `Screenshots/Bank-Network-Topology.png`: topology screenshot supplied with the project.

## Implemented areas listed in the supplied notes

- Basic device settings and SSH on routers and Layer 3 switches
- VLAN assignment, access ports, and trunk ports
- Switch port security on Layer 2 switches
- Subnetting and IP addressing
- OSPF on routers and Layer 3 switches
- Static addressing for Server Room devices
- DHCP server configuration
- Inter-VLAN routing and DHCP relay (`ip helper-address`)
- Wireless network configuration

## Evidence still recommended for a stronger portfolio

Add screenshots or command outputs from Packet Tracer to demonstrate:

- `show vlan brief`
- `show interfaces trunk`
- `show ip route`
- `show ip ospf neighbor`
- DHCP client address assignment
- Successful SSH login
- Successful ping between permitted VLANs
- Port-security status (`show port-security interface ...`)
- Successful access to HTTP and Email services, if configured

Do not mark a test as passed in the README until its result has been captured and checked.
