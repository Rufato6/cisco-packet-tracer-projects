# Cisco Packet Tracer Network Projects

This repository contains sample network design projects and configuration
instructions intended for use with Cisco Packet Tracer. Packet Tracer is a
network simulation tool that allows you to create, configure and troubleshoot
virtual networks using routers, switches, PCs and other devices.

## Contents

| File                    | Description                                                                      |
|------------------------|----------------------------------------------------------------------------------|
| `sample_topology.txt`  | Text description of a simple network topology and CLI configuration commands.     |
| `README.md`            | This file. Provides an overview of the repository contents.                       |

## Getting Started

1. Ensure you have Cisco Packet Tracer installed. You can download it from the
   Cisco Networking Academy website (registration required).
2. Launch Packet Tracer and recreate the network described in `sample_topology.txt`
   using the available devices (PCs, switches, routers).
3. Use the provided CLI configuration commands to configure the devices.
4. Test connectivity using `ping` and other troubleshooting tools within Packet Tracer.

## Sample Projects

### 1. Basic LAN with Router and Switch

* **Devices**: 2 PCs, 1 switch (2960), 1 router (2911).
* **Topology**: PCs connected to the switch; switch connected to the router.
* **Configuration**: The router provides DHCP services to the PCs; the switch uses default settings.

### 2. Small Office Network with VLANs

* **Devices**: 4 PCs, 1 Layer‑2 switch, 1 Layer‑3 switch.
* **Topology**: PCs connected to the L2 switch; L2 switch trunked to the L3 switch.
* **Configuration**: Create two VLANs (e.g., Sales and Engineering) and assign PCs accordingly. Configure inter‑VLAN routing on the L3 switch.

### 3. WAN with Two Branch Routers

* **Devices**: 2 routers connected via a serial link; each router connects to its own LAN.
* **Topology**: Router1 ↔ Router2 (serial interface) with LANs on each side.
* **Configuration**: Set up static routes or run a dynamic routing protocol (e.g., OSPF) between the routers.

These are suggestions—feel free to extend them or design your own scenarios.

## Notes

The file `sample_topology.txt` contains more detailed instructions and sample CLI
commands for configuring devices. Because Packet Tracer projects are typically
stored in `.pkt` files that are binary and not human‑readable, this repository
provides text‑based guidance rather than proprietary file formats. Use the
instructions to build your own `.pkt` files within Packet Tracer.
