# Project-Based Interview Questions

Use the Enterprise Network Infrastructure Packet Tracer project as a concrete example. Keep answers conversational and adapt them to the exact question. Do not recite the full project description every time.

## Your 60–90 second project introduction

“I've been building an Enterprise Network Infrastructure project in Cisco Packet Tracer to practise designing and configuring a segmented enterprise LAN. The topology has a Cisco 1941 router, two Cisco 2960 switches, five VLANs for IT, HR, Finance, Management and Servers, eight PCs and two servers. I configured access-port membership, 802.1Q trunks and router subinterfaces for inter-VLAN routing. I assigned static IPv4 addresses and tested gateway and cross-VLAN reachability with ping. I've been documenting the topology, configurations, verification commands and test results in GitHub. It's a simulated lab rather than a production network, but it gives me practical evidence of the networking fundamentals I've been learning.”

Then offer: “Would it be useful if I walked you through the topology and one of the troubleshooting checks?”

## Question: Tell me about a project you are proud of.
**What they are testing:** Ownership, planning, technical execution and communication.

**Answer structure:**
- Explain the goal: build a small segmented enterprise LAN.
- Describe the design: five VLANs/subnets, two access switches and one router.
- Explain your contribution: VLANs, access ports, trunks, router subinterfaces and addressing.
- Give verification evidence: show commands and successful ping tests.
- Close with what remains: hardening, ACL policy and optional DHCP/DNS services.

## Question: Describe a technical challenge you encountered.
**Use the actual VLAN-tag/subinterface troubleshooting example.**

**Situation:** While implementing inter-VLAN routing, the router subinterface configuration did not initially match the intended VLAN mapping.

**Task:** Configure each router subinterface with the correct 802.1Q VLAN ID and gateway address.

**Action:** Reviewed the interface configuration and error output, corrected the VLAN encapsulation mapping, applied the corresponding gateway addresses and checked interface status with `show ip interface brief`.

**Result:** All five router subinterfaces were subsequently verified up/up, and later cross-VLAN connectivity tests succeeded.

**Accuracy:** Describe this as a configuration issue in a learning lab, not as a production outage or a major incident.

## Question: How do you approach troubleshooting?
Use a repeatable evidence-led process:
1. Clarify the symptom and impact. Determine whether one device, one VLAN or multiple users are affected.
2. Establish what changed and when.
3. Check the physical and interface state.
4. Validate IP address, subnet mask and default gateway.
5. Check VLAN membership and trunk forwarding.
6. Verify router interfaces and routes where relevant.
7. Test progressively with ping and appropriate show commands.
8. Record findings, changes and results.
9. Escalate when the issue is outside your permissions, expertise or risk boundary.

**Project evidence:** `show ip interface brief`, `show interfaces status`, `show vlan brief`, `show interfaces trunk` and ping tests.

## Question: Explain how you designed the network.
Explain the design in layers:
- Departmental segmentation: five VLANs.
- Addressing: one /24 IPv4 subnet and gateway per VLAN.
- Access layer: endpoint-facing access ports on SW1 and SW2.
- Uplinks: 802.1Q trunks carrying the required VLANs.
- Layer 3: R1 router subinterfaces provide the default gateways and inter-VLAN routing.
- Verification: confirm VLANs, trunk status, interface state and reachability.

The current topology uses two router uplinks by design: R1 Gi0/0 to SW1 for VLANs 10 and 20; R1 Gi0/1 to SW2 for VLANs 30, 40 and 50. The SW1–SW2 trunk carries all five VLANs.

## Question: What would you improve next?
A good answer is honest and prioritised:
1. Confirm and capture the final saved configurations on R1, SW1 and SW2.
2. Export sanitised configuration files and capture screenshots.
3. Review management-plane access and configure SSH securely.
4. Define an inter-VLAN access policy and implement ACLs only after requirements are clear.
5. Add DHCP and DNS services as optional extensions, then test lease assignment and name resolution.
6. Expand documentation with test cases, expected results and troubleshooting records.

Do not say these are already implemented unless new evidence has been added.

## Question: What did you learn from the project?
Focus on the relationship between configuration and verification:
- A VLAN must exist and be active on the relevant switches.
- Access ports must be assigned to the intended VLAN.
- Trunks must carry the VLANs required by the topology.
- Router subinterface tags and IP subnets must match the VLAN plan.
- A successful configuration command is not proof of operational connectivity; verify with show commands and tests.
- VLAN separation does not, by itself, block routed traffic between departments.

## How to walk an interviewer through GitHub

Keep the walkthrough short and controlled:
1. Open the README and explain the purpose and topology.
2. Show the topology screenshot and Packet Tracer file.
3. Show the VLAN/IP addressing table.
4. Open one switch configuration and explain access ports and trunking.
5. Show the router subinterface configuration.
6. Show verification outputs and representative ping results.
7. Finish with limitations and next steps.

Ask permission before sharing your screen or taking time to walk through the repository. If the interviewer prefers to continue with questions, return to the interview.

## Match the evidence to the question

| Interview topic | Best evidence |
| --- | --- |
| VLANs and switching | SW1/SW2 VLAN table and access-port configuration |
| Trunking and 802.1Q | `show interfaces trunk` and trunk configuration |
| IPv4/subnetting | IP addressing table and /24 subnet plan |
| Default gateways | R1 subinterfaces and endpoint gateway settings |
| Inter-VLAN routing | R1 subinterfaces and successful cross-VLAN ping tests |
| Troubleshooting | Actual router subinterface correction and interface checks |
| DHCP/DNS | Not evidenced in this project yet; use a future lab |
| Active Directory/Entra ID | Use separate Microsoft identity labs, not this Cisco project |

## Delivery reminders
- Lead with the direct answer to the question, then use the project as evidence.
- Explain what you personally configured and verified.
- Be ready to explain why each configuration was needed.
- State clearly that Packet Tracer is a simulation.
- Do not imply that ping proves application-layer or TCP service availability.
