# Networking Troubleshooting Scenarios

Practise explaining the diagnostic sequence out loud. For each scenario, state the scope, your first checks, the evidence each check gives you, and when you would escalate.

## Scenario 1: One PC cannot reach anything
1. Confirm the user-facing symptom and whether nearby users are affected.
2. Check power, cable/link light and switch port state.
3. Check the PC's IP address, subnet mask, default gateway and DNS settings.
4. Confirm the switch port is assigned to the correct access VLAN.
5. Ping the configured gateway.
6. If the gateway fails, inspect the local VLAN, switch port, trunk path and router subinterface.
7. Document the result and avoid changing unrelated ports.

Useful commands: `ipconfig /all`, `ping`, `show interfaces status`, `show vlan brief`, `show ip interface brief`.

## Scenario 2: A PC has a 169.254.x.x address
A 169.254.x.x IPv4 address commonly indicates APIPA/link-local self-assignment after a DHCP lease could not be obtained.

Check:
- Is the physical or wireless link up?
- Is the client connected to the correct network/VLAN?
- Is the DHCP server or scope available and not exhausted?
- If the DHCP server is on another subnet, is DHCP relay configured correctly?
- Does renewing the lease produce a valid address?

Do not assign a random static IP as a quick fix without confirming the addressing plan and policy.

**Project status:** Current Packet Tracer endpoints use static addressing; this DHCP failure scenario has not yet been simulated.

## Scenario 3: PC can ping its gateway but not a host in another VLAN
1. Confirm the destination IP and whether the destination host is online.
2. Check source and destination IP configuration and default gateways.
3. Verify both VLANs exist and are active.
4. Check each relevant trunk's allowed VLAN list and forwarding state.
5. Check router subinterfaces, 802.1Q tags and interface state.
6. Check routing and any ACL/firewall policy.
7. Test in both directions where appropriate.

**Project connection:** The lab has five router subinterfaces and successful cross-VLAN ping evidence. ACL restrictions are not implemented in the current project.

## Scenario 4: A trunk is up but a VLAN cannot cross it
Use `show interfaces trunk` on both ends. Confirm:
- The interface is operationally trunking.
- The expected VLAN is in the allowed list.
- The VLAN exists and is active on the switches.
- The VLAN is in spanning-tree forwarding state and is not pruned.
- The connected ports and physical link match the topology.

A trunk being up does not automatically mean every VLAN is allowed or forwarding.

## Scenario 5: A switch port shows notconnect
- Confirm the endpoint is powered on.
- Check the cable and correct switch interface.
- Check the far-end interface and NIC state.
- Confirm the port is not administratively shut.
- Compare `show interfaces status` with the endpoint's link state.

Assigning a port to a VLAN does not make the physical link operational.

## Scenario 6: A router interface shows administratively down
This means the interface is shut down in the local configuration. Confirm the correct interface, enter interface configuration mode, use `no shutdown` if authorised, and verify with `show ip interface brief`.

## Scenario 7: A router interface shows down/down
The interface is not administratively shut, but the operational link is absent. Check cable, port selection, far-end interface state, device power and physical connectivity. Do not confuse this with administratively down/down.

## Scenario 8: Users can ping an IP address but cannot open a website by name
This points toward a possible DNS-resolution problem, although the application and destination should also be confirmed.
- Try resolving the hostname with `nslookup`.
- Check the configured DNS server address.
- Test reachability to the DNS server.
- Check DNS service availability and records.
- Compare with a known working client.

**Project status:** DNS service has not been configured in this Packet Tracer project.

## Scenario 9: A whole department loses connectivity
Treat this as a potentially wider-impact incident:
1. Confirm how many users and which VLAN/subnet are affected.
2. Check the switch and uplink status.
3. Verify VLAN existence and access-port membership.
4. Check trunk allowed VLANs and spanning-tree state.
5. Check the relevant router subinterface and gateway.
6. Check recent changes and preserve outputs before changing configuration.
7. Escalate promptly if multiple users are affected or a core device is involved.

## Scenario 10: A user asks for access to another department's server
Do not assume that successful routing means access should be allowed. Confirm the business requirement, data owner approval and access policy. Check whether access is meant to be restricted by ACLs, firewall rules or application permissions. Escalate approvals or security-sensitive changes through the proper process.

**Project security lesson:** VLANs create Layer 2 segmentation, but the current router allows inter-VLAN routing and no ACL policy has been implemented. Do not claim the departments are isolated from one another at Layer 3.

## Evidence and escalation notes
When escalating, include:
- User/device and location (according to organisational policy).
- Scope and business impact.
- Exact symptom and error message.
- IP configuration and relevant interface/VLAN details.
- Tests performed and their results.
- Recent changes or known related incidents.
- Actions already taken and whether service was restored.

Never include passwords, private keys or secret hashes in a ticket or public repository.
