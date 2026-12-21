# Technical Interview Question Bank

This question bank supports entry-level IT support, help desk, desktop support and junior networking interviews. It is a study guide, not a prediction of any employer's exact interview script.

## How to use this bank

For each question:
1. Explain the concept in your own words.
2. Give a practical example.
3. Point to evidence only when you have actually completed and verified it.
4. State what you would check next if the problem continued.

Evidence labels:
- **Demonstrated:** completed and verified in the Packet Tracer project or another named lab.
- **Partial:** some related work or conceptual understanding exists, but the full skill has not been demonstrated.
- **Not yet demonstrated:** do not claim hands-on experience; explain the approach you would take.

## Networking fundamentals

### 1. What is an IP address?
**What is being tested:** Basic TCP/IP addressing knowledge.

**Answer framework:** An IP address is a logical address used to identify an interface on an IP network and allow traffic to be delivered between networks. In this project, I used private IPv4 addresses from five separate /24 networks, one for each VLAN.

**Project evidence:** Five subnets were planned and configured: 192.168.10.0/24 through 192.168.50.0/24. **Demonstrated.**

**Follow-ups:** IPv4 vs IPv6; private vs public addresses; static vs dynamic addressing.

### 2. What does a subnet mask do?
**Answer framework:** A subnet mask identifies which part of an IPv4 address represents the network and which part represents the host. A /24 mask is 255.255.255.0 and gives 254 usable host addresses in a conventional IPv4 subnet.

**Project evidence:** All five project networks use /24 masks. **Demonstrated.**

**Follow-ups:** What does /24 mean? How many usable hosts are available? What is a network address and broadcast address?

### 3. What is a default gateway?
**Answer framework:** A default gateway is the Layer 3 next hop a host uses when the destination is outside its local subnet. In this lab, each VLAN has a router subinterface address serving as its gateway.

**Project evidence:** R1 subinterfaces use 192.168.10.1, .20.1, .30.1, .40.1 and .50.1. **Demonstrated.**

### 4. What is the difference between TCP and UDP?
**Answer framework:** TCP is connection-oriented and provides ordered, reliable delivery using acknowledgements and retransmissions. UDP is connectionless and has lower protocol overhead but does not provide the same delivery guarantees. Examples include HTTPS commonly using TCP and DNS commonly using UDP, although DNS can also use TCP.

**Project evidence:** The Packet Tracer ping tests use ICMP, not TCP or UDP. This project does not by itself prove hands-on TCP/UDP troubleshooting. **Conceptual / partial.**

### 5. What is the difference between a router and a switch?
**Answer framework:** A Layer 2 switch forwards Ethernet frames within VLANs using MAC addresses. A router forwards IP packets between different networks using Layer 3 information. In this project, the switches provide VLAN segmentation and R1 routes between the VLAN subnets.

**Project evidence:** SW1/SW2 VLAN and trunk configuration plus R1 router-on-a-stick subinterfaces. **Demonstrated.**

## Switching and routing

### 6. What is a VLAN?
**Answer framework:** A VLAN is a logical Layer 2 broadcast domain. It allows devices to be grouped independently of their physical location. I used separate VLANs for IT, HR, Finance, Management and Servers.

**Project evidence:** VLANs 10, 20, 30, 40 and 50 were created on both switches and checked with `show vlan brief`. **Demonstrated.**

**Important distinction:** VLANs separate Layer 2 broadcast domains, but they do not automatically prevent communication between VLANs when routing is enabled. ACLs or other controls are needed to enforce traffic restrictions.

### 7. What is the difference between an access port and a trunk port?
**Answer framework:** An access port normally carries traffic for one assigned VLAN and connects to an endpoint. A trunk carries traffic for multiple VLANs between network devices, using VLAN tags such as IEEE 802.1Q.

**Project evidence:** PC/server ports were assigned as access ports; switch uplinks were configured as trunks. **Demonstrated.**

### 8. What is 802.1Q?
**Answer framework:** IEEE 802.1Q is the VLAN tagging standard used on Ethernet trunk links. The tag identifies the VLAN associated with a frame so multiple VLANs can share the same physical link.

**Project evidence:** Trunks were verified as 802.1Q and carried the intended VLANs. **Demonstrated.**

### 9. What is inter-VLAN routing?
**Answer framework:** Inter-VLAN routing allows devices in different VLAN IP networks to communicate through a Layer 3 device. In this project, R1 uses router subinterfaces, each configured with a VLAN tag and gateway IP address.

**Project evidence:** Five R1 subinterfaces were verified up/up, and cross-VLAN ping tests succeeded. **Demonstrated.**

### 10. How would you verify a switch trunk?
**Answer framework:** I would use `show interfaces trunk` and check that the expected interface is trunking, the encapsulation is 802.1Q, the allowed VLAN list is correct, and the VLANs are active and forwarding. I would also check the other end of the link.

**Project evidence:** SW1 and SW2 Gi0/2 inter-switch trunks and router-facing trunks were checked. **Demonstrated.**

## Network services

### 11. What is DHCP?
**Answer framework:** DHCP automatically leases IP configuration to clients, including an IP address, subnet mask, default gateway and DNS server. The common DORA sequence is Discover, Offer, Request and Acknowledge.

**Project evidence:** Endpoints in the current project use static IP addressing. DHCP has not yet been configured. **Not yet demonstrated.**

### 12. What is DNS?
**Answer framework:** DNS resolves human-readable names, such as a website hostname, to IP addresses and can provide other record types. If DNS fails, a user may have IP connectivity but be unable to resolve names.

**Project evidence:** No DNS service has been configured in this Packet Tracer project. **Not yet demonstrated.**

### 13. What is an APIPA address?
**Answer framework:** An IPv4 address in 169.254.0.0/16 is a link-local address commonly self-assigned by a Windows host when it cannot obtain an address from DHCP. I would check the network link, VLAN, DHCP scope, relay configuration if applicable, and client lease state.

**Project evidence:** DHCP failure has not been simulated in this project. **Conceptual / not yet demonstrated.**

## Troubleshooting and support

### 14. A user cannot access the internet. What do you check?
**Answer framework:** I would establish the scope and symptoms first: one user or many, one application or all traffic, wired or wireless. Then check link status, IP address, subnet mask, default gateway and DNS configuration. I would test progressively: loopback/local TCP/IP stack where appropriate, own IP, gateway, a known remote IP, then hostname resolution. I would inspect switch port/VLAN and upstream status if evidence points to the network. I would document findings and escalate with test results if the issue is outside my access or scope.

**Project evidence:** Interface-state checks, VLAN/trunk verification and gateway/inter-VLAN ping testing provide relevant lab experience. **Demonstrated for lab connectivity; production internet troubleshooting not demonstrated.**

### 15. A PC can ping its gateway but not a server in another VLAN. What next?
**Answer framework:** I would verify the destination IP and server status, check the source and destination VLANs, confirm the relevant trunk allows both VLANs, inspect router subinterfaces and routing, then check ACLs/firewall policy. I would use ping and device show commands to isolate where communication stops.

**Project evidence:** Router-on-a-stick configuration, trunk checks and cross-VLAN ping tests. **Demonstrated.**

### 16. How do you troubleshoot a port that is down?
**Answer framework:** I distinguish administratively down from down/down and notconnect. I check the local interface configuration, cable, correct physical ports, far-end port state and device power. I then verify with interface status commands rather than assuming a configuration command fixed it.

**Project evidence:** Router and switch interface-state troubleshooting in Packet Tracer. **Demonstrated.**

### 17. What do you do when you cannot resolve a fault?
**Answer framework:** I avoid making risky or undocumented changes. I collect symptoms, scope, affected users, error messages, timestamps, tests already completed and any recent changes. I check the knowledge base and known issues, then escalate to the appropriate team with clear evidence and keep the user informed.

**Project evidence:** This is an interview approach; use real helpdesk simulator tickets or work examples separately where appropriate.

## Microsoft and enterprise identity

### 18. What is Active Directory?
**Answer framework:** Active Directory Domain Services is Microsoft's on-premises directory service for centrally managing domain identities, computers, groups and policies. Administrators can use groups and Group Policy to manage access and configuration.

**Project evidence:** This is not evidenced by the Cisco project. Use the separate Windows Server/Windows 11 domain lab for actual AD users, groups and domain-join practice. **Separate lab evidence.**

### 19. What is Microsoft Entra ID?
**Answer framework:** Microsoft Entra ID is Microsoft's cloud identity and access management service. It manages identities, authentication and access to cloud and connected applications. It is not simply another name for on-premises Active Directory.

**Project evidence:** The Cisco project does not demonstrate Entra ID administration. Azure Fundamentals completion is foundational knowledge; practical Entra administration needs separate lab evidence. **Partial / separate evidence required.**

### 20. What is the difference between on-premises AD DS and Entra ID?
**Answer framework:** AD DS is a domain directory service commonly used for on-premises domain environments, domain-joined devices, LDAP/Kerberos and Group Policy. Entra ID is a cloud identity provider focused on authentication and access to cloud applications and modern identity scenarios. Hybrid environments can integrate them.

**Project evidence:** Use the separate Windows Server lab for AD DS; do not use the Cisco VLAN project as proof of identity administration.

## Interview accuracy rule

Never turn a planned feature into a completed skill. The current network project supports strong examples for VLANs, access/trunk ports, 802.1Q, IPv4 subnetting, router-on-a-stick, interface troubleshooting and ICMP connectivity verification. DHCP, DNS, ACL policy, SSH management and Entra ID administration require separate practical evidence or future lab work.
