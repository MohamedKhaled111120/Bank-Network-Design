[README.md](https://github.com/user-attachments/files/36292604/README.md)
# Bank Network Design & Implementation

A Cisco Packet Tracer project focused on designing and implementing a multi-department bank network.

## Project Overview

This repository contains the original Cisco Packet Tracer project, a topology screenshot, and the configuration workflow used during implementation.

## Network Technologies & Configuration

Based on the supplied configuration steps, the project covers:

- Basic device configuration
- SSH access on routers and Layer 3 switches
- VLAN creation and assignment
- Access and trunk port configuration
- Switch port security on Layer 2 switches
- IP addressing and subnetting
- OSPF routing on routers and Layer 3 switches
- Static IP addressing for Server Room devices
- DHCP server configuration
- Inter-VLAN routing on Layer 3 switches
- DHCP relay using `ip helper-address`
- Wireless network configuration

## Repository Structure

```text
Bank-Network-GitHub/
├── Packet-Tracer/
│   └── Bank_Project.pkt
├── Documentation/
│   └── Original-Configuration-Steps.txt
├── Screenshots/
│   └── Bank-Network-Topology.png
└── README.md
```

## Topology

The topology screenshot is available in `Screenshots/Bank-Network-Topology.png`.

## How to Open

1. Install Cisco Packet Tracer.
2. Download or clone this repository.
3. Open `Packet-Tracer/Bank_Project.pkt` in Cisco Packet Tracer.

## Configuration Workflow

The implementation sequence documented in the supplied notes is:

1. Basic settings on all devices and SSH on routers and Layer 3 switches.
2. VLAN assignment and access/trunk port configuration.
3. Switch port security on Layer 2 switches.
4. Subnetting and IP addressing.
5. OSPF configuration on routers and Layer 3 switches.
6. Static IP addressing for Server Room devices.
7. DHCP server configuration.
8. Inter-VLAN routing on Layer 3 switches and DHCP helper addresses.
9. Wireless network configuration.

## Verification

The repository includes the Packet Tracer project and the configuration steps provided. Detailed command outputs and screenshots proving individual tests (such as OSPF neighbor state, DHCP leases, SSH login, and end-to-end connectivity) have not been included yet.

## Author

Network Engineering Portfolio Project
