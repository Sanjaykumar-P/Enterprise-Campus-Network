# Enterprise Campus Network Project

## Overview

Designed and implemented an Enterprise Campus Network using EVE-NG, connecting a Head Office (HQ) with two branch offices through private point-to-point WAN leased-line links.

The project demonstrates enterprise network design, routing, switching, redundancy and centralized firewall security using FortiGate.

## Key Implementations

### 1. Network Design & Routing
- Designed the network topology based on enterprise requirements.
- Planned IP addressing and subnetting for HQ, branches and DMZ.
- Configured VLANs and Inter-VLAN Routing.
- Implemented OSPF for dynamic routing between HQ and both branches.
- Configured redundant WAN links and centralized Internet access.

### 2. Switching & Redundancy
- Implemented dual Layer 3 core switches at HQ.
- Configured primary and secondary gateway roles.
- Configured EtherChannel between core switches and branch switching infrastructure.
- Implemented STP and BPDU Guard at HQ.
- Configured Port Security across HQ and branch access switches.

### 3. FortiGate Firewall & Security
- Integrated FortiGate as the centralized perimeter firewall.
- Configured firewall security policies.
- Implemented NAT/PAT for Internet connectivity.
- Configured a separate DMZ network for the web server.
- Implemented VIP for external web server access.
- Configured WAN traffic shaping and firewall monitoring.
- Enabled Internet connectivity for both branches through HQ.

## Network Architecture

- **HQ:** Core switches, access switches, WAN router and FortiGate firewall.
- **Branch 1:** WAN router, access switching and Management, Staff and Guest VLANs.
- **Branch 2:** WAN router, access switching and Management, Staff and Guest VLANs.
- **DMZ:** Dedicated web server network.

## Technologies Used

EVE-NG, Cisco IOS, FortiGate, OSPF, VLANs, Inter-VLAN Routing, EtherChannel, STP, BPDU Guard, Port Security, NAT/PAT, VIP and DMZ.

## Project Screenshots

Add the following screenshots:
- Enterprise network topology.
- FortiGate firewall dashboard.
- OSPF and routing verification.
- EtherChannel and VLAN verification.
- Firewall policies and connectivity testing.

## Future Enhancements

- FortiGate Active-Passive High Availability.
- Dual ISP redundancy.
- Advanced firewall security profiles.
- Centralized logging and network monitoring.

**Project Type:** Enterprise Network Infrastructure & Network Security  
**Lab Platform:** EVE-NG
