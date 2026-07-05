# Campus Network Design — VLANs, EtherChannel & Port Security (Cisco Packet Tracer)

A departmental campus network topology built in Cisco Packet Tracer, segmenting multiple departments into VLANs with redundant switch links and port security.

## Network Overview

<p align="center"><img src="network%20topology.png" width="800"/></p>

## Design Highlights
- **Routed core** built on 3 Cisco 2901 routers
- **Departmental VLAN segmentation**: each department (IT, department heads, doctors, teachers, employees, registration, students) is isolated on its own VLAN and subnet (`192.168.1.0/24` through `192.168.7.0/24`)
- **Redundant distribution-to-access links** using EtherChannel groups (`G1`, `G2`, `G4`) with defined primary/secondary paths for high availability
- **Port security** enforced on access ports with a restrict-violation policy, protecting against unauthorized device access

## Files
- `network project.pkt` — the complete Packet Tracer topology, including full device configuration
- `network topology.png` — network diagram

## Tech Stack
- Cisco Packet Tracer
- Cisco IOS (VLANs, EtherChannel, Port Security)

## How to Open
1. Install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (free with a Cisco Networking Academy account)
2. Open `network project.pkt` to explore the full topology and device configurations
