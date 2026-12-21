# Enterprise Network Infrastructure

## Project Overview

A simulated enterprise network designed and implemented in Cisco Packet Tracer. The project demonstrates practical configuration of VLANs, 802.1Q trunking, router-on-a-stick inter-VLAN routing, IPv4 addressing, endpoint connectivity and network troubleshooting.

The implementation is being documented as a practical networking portfolio project. All results described here are from a Packet Tracer simulation, not a production network.

## Network Architecture

The topology uses one Cisco 1941 router (R1), two Cisco 2960 switches (SW1 and SW2), eight departmental PCs and two servers.

### VLAN and IP addressing plan

| VLAN | Department | Network | Default gateway |
|---:|---|---|---|
| 10 | IT | 192.168.10.0/24 | 192.168.10.1 |
| 20 | HR | 192.168.20.0/24 | 192.168.20.1 |
| 30 | Finance | 192.168.30.0/24 | 192.168.30.1 |
| 40 | Management | 192.168.40.0/24 | 192.168.40.1 |
| 50 | Servers | 192.168.50.0/24 | 192.168.50.1 |

### Physical topology and trunk design

The design uses two separate router uplinks, with VLANs divided between them to avoid duplicate Layer 3 gateway interfaces:

- R1 GigabitEthernet0/0 connects to SW1 GigabitEthernet0/1 and carries VLANs 10 and 20.
- R1 GigabitEthernet0/1 connects to SW2 GigabitEthernet0/1 and carries VLANs 30, 40 and 50.
- SW1 GigabitEthernet0/2 connects to SW2 GigabitEthernet0/2 and carries VLANs 10, 20, 30, 40 and 50.

All trunk links use IEEE 802.1Q encapsulation.

### Router subinterfaces

| Router interface | VLAN | Gateway address |
|---|---:|---|
| Gi0/0.10 | 10 | 192.168.10.1/24 |
| Gi0/0.20 | 20 | 192.168.20.1/24 |
| Gi0/1.30 | 30 | 192.168.30.1/24 |
| Gi0/1.40 | 40 | 192.168.40.1/24 |
| Gi0/1.50 | 50 | 192.168.50.1/24 |

Each subinterface is configured with the matching 802.1Q VLAN tag and serves as that VLAN's default gateway.

### Switch access-port assignments

**SW1**
- FastEthernet0/1–0/2: IT, VLAN 10
- FastEthernet0/3–0/4: HR, VLAN 20
- GigabitEthernet0/1: router-facing trunk for VLANs 10 and 20
- GigabitEthernet0/2: inter-switch trunk for VLANs 10, 20, 30, 40 and 50

**SW2**
- FastEthernet0/1–0/2: Finance, VLAN 30
- FastEthernet0/3–0/4: Management, VLAN 40
- FastEthernet0/5–0/6: Servers, VLAN 50
- GigabitEthernet0/1: router-facing trunk for VLANs 30, 40 and 50
- GigabitEthernet0/2: inter-switch trunk for VLANs 10, 20, 30, 40 and 50

## Endpoint Addressing

All listed endpoints use a /24 subnet mask and the default gateway for their assigned VLAN.

| Device | VLAN | IPv4 address | Default gateway |
|---|---:|---|---|
| IT-PC01 | 10 | 192.168.10.10 | 192.168.10.1 |
| IT-PC02 | 10 | 192.168.10.11 | 192.168.10.1 |
| HR-PC01 | 20 | 192.168.20.10 | 192.168.20.1 |
| HR-PC02 | 20 | 192.168.20.11 | 192.168.20.1 |
| FIN-PC01 | 30 | 192.168.30.10 | 192.168.30.1 |
| FIN-PC02 | 30 | 192.168.30.11 | 192.168.30.1 |
| MGMT-PC01 | 40 | 192.168.40.10 | 192.168.40.1 |
| MGMT-PC02 | 40 | 192.168.40.11 | 192.168.40.1 |
| SERVER01 | 50 | 192.168.50.10 | 192.168.50.1 |
| SERVER02 | 50 | 192.168.50.11 | 192.168.50.1 |

Endpoint addressing is statically configured. DNS services and DHCP have not yet been implemented.

## Implementation Completed

- Built and cabled the physical Packet Tracer topology.
- Created VLANs 10, 20, 30, 40 and 50 on both switches.
- Assigned departmental and server access ports to their respective VLANs.
- Configured and verified the router-facing and inter-switch 802.1Q trunks.
- Configured five router subinterfaces and their IPv4 gateway addresses.
- Assigned static IPv4 addresses and default gateways to the PCs and servers.
- Verified router interfaces and subinterfaces as operational.
- Tested same-VLAN and inter-VLAN connectivity using ICMP ping.

## Connectivity Testing

Recorded Packet Tracer tests include:

- SERVER01 to its default gateway (192.168.50.1).
- SERVER01 to SERVER02 (192.168.50.11).
- IT-PC01 to its default gateway (192.168.10.1).
- IT-PC01 to the VLAN 50 gateway and SERVER01.
- SERVER01 to IT-PC01.
- Tests involving IT, HR, Finance and Management gateway addresses and endpoint addresses.

The recorded successful tests returned four replies with 0% packet loss. These results demonstrate connectivity for the tested paths; they do not by themselves establish that every possible network path or service has been tested.

## Technologies and Skills Demonstrated

- Cisco Packet Tracer and Cisco IOS
- VLAN creation and segmentation
- Access-port configuration
- IEEE 802.1Q trunking and allowed VLAN lists
- Router-on-a-stick inter-VLAN routing
- IPv4 addressing and subnetting
- Default gateway configuration
- ICMP connectivity testing
- Interface and trunk verification
- Structured troubleshooting

## Remaining Work

The project is still in progress. Planned follow-up tasks include:

- Complete external TFTP backups for R1, SW1 and SW2. R1's backup to SERVER01 succeeded; SW1's backup is pending because its management SVI/default-gateway configuration has not yet been completed and verified.
- Configure and verify management SVIs and default gateways on SW1 and SW2 before attempting their remote TFTP backups.
- Capture screenshots of the topology, VLAN tables, trunk status, router interfaces and representative ping tests.
- Export reviewed and sanitised device configurations into the Configurations directory.
- Review management-plane security and remote administration configuration.
- Decide and implement appropriate ACLs if the design requires restrictions between departments.
- Consider DHCP and application/server services as future extensions.

**Security note:** VLAN separation creates distinct Layer 2 broadcast domains, but the router currently provides inter-VLAN routing. VLANs alone do not prevent communication between departments. ACL-based restrictions have not yet been implemented. SSH, DHCP and ACLs are future tasks, not completed features.

## Repository Structure

- `Packet-Tracer/` — Cisco Packet Tracer simulation file.
- `Documentation/` — Network design, implementation notes and test records.
- `Configurations/` — Device configuration exports (to be added after review).
- `Screenshots/` — Implementation and verification evidence (to be added).
- `Interview-Preparation/` — Technical question bank, project-based interview walkthrough, troubleshooting scenarios and competency answer frameworks.

## Project Status

**In progress** — core topology, VLANs, trunks, router subinterfaces, static endpoint addressing and the recorded connectivity tests have been completed. Documentation, configuration backups, evidence capture and security enhancements remain.
