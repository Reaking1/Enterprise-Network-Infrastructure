# Competency Answer Examples

These are answer frameworks, not scripts to memorise. Adapt each answer to the actual question and use genuine examples. Where an example is a lab exercise, say so.

## 1. Tell me about yourself
“I’m building my career in IT support and infrastructure. I've been developing practical skills through hands-on labs, including Windows Server and Active Directory practice, helpdesk ticket simulations and a Cisco Packet Tracer enterprise network project. I enjoy diagnosing issues systematically, verifying changes and documenting what I’ve done. I’m looking for an opportunity where I can contribute to user support while continuing to develop my networking and systems administration skills.”

Adjust the details to the job description and the experience you can substantiate.

## 2. Tell me about a difficult technical problem
Use the router subinterface VLAN-tag issue from the Packet Tracer project:
- **Situation:** During a lab build, inter-VLAN routing was not configured correctly because a subinterface's VLAN encapsulation did not match the intended VLAN.
- **Task:** Make the VLAN-to-gateway mapping consistent with the IP plan.
- **Action:** Reviewed the command errors and interface configuration, corrected the 802.1Q VLAN tags and IP assignments, then verified all five subinterfaces with `show ip interface brief`.
- **Result:** All five subinterfaces showed up/up, and subsequent cross-VLAN ping tests succeeded.

Be clear that this was a learning lab and do not exaggerate the impact.

## 3. How do you handle a problem you cannot solve?
“I first establish the scope and impact, then gather evidence rather than guessing. I check the relevant documentation and run the safe diagnostic steps within my access. If the issue requires higher privileges, specialist knowledge or a risky change, I escalate with the symptoms, affected users, error messages, tests already performed and the results. I also keep the user updated and record the outcome.”

## 4. How do you prioritise multiple support requests?
“I consider business impact, urgency, number of users affected, security implications and any SLA or priority rules. A widespread outage or suspected security incident takes precedence over a single-user inconvenience. I acknowledge requests, set expectations, work within the agreed process and escalate when required.”

Use examples from actual helpdesk practice when asked for a real incident. Do not invent workplace incidents.

## 5. Tell me about a mistake you made
“I initially had an incorrect VLAN tag on a router subinterface in my Packet Tracer lab. Rather than continuing to add configuration on top of it, I stopped and reviewed the interface configuration and the error messages. I corrected the VLAN mapping, checked the subinterfaces and then ran connectivity tests. It reinforced the importance of checking the relationship between the VLAN ID, subinterface encapsulation and gateway subnet.”

## 6. How do you learn an unfamiliar technology?
“I break it into the purpose, core concepts, a small practical exercise and verification. I keep notes on the commands or steps, explain what each one does, and deliberately test a failure case so I understand how to troubleshoot it. I then document the result so I can repeat the process.”

## 7. How do you communicate with a non-technical user?
“I avoid unnecessary jargon and first confirm what the user is trying to do and what is failing. I explain the next step in plain language, tell them if I need to investigate or escalate, and give realistic updates. Before closing the issue, I confirm the service works from the user's perspective and document the resolution.”

## 8. What are your strengths?
Choose strengths you can evidence:
- Structured troubleshooting: you use symptoms, scope, show commands and tests rather than random changes.
- Learning discipline: you build labs, record outcomes and revisit concepts.
- Documentation: you maintain project notes and publish configurations and test evidence after sanitising them.
- Escalation judgement: you recognise when a change is outside your authority or requires a specialist.

Avoid listing a strength without a concrete example.

## 9. What is an area you are developing?
“I’m continuing to build practical experience with enterprise network services and management controls. My current Packet Tracer project has static IPv4 addressing, VLANs, trunks, router subinterfaces and connectivity tests. DHCP, DNS, ACLs and SSH management are planned extensions, so I’m careful to distinguish what I have configured from what I’m still learning.”

## 10. Why should we hire you?
“I bring a practical learning approach, a genuine interest in IT support and evidence that I work through technical problems methodically. I’m comfortable documenting what I tested, explaining what I know and asking for help or escalating when appropriate. I’m looking for a role where I can provide reliable support and grow my technical capability.”

## Final delivery checklist
- Answer the question directly before introducing the project.
- Use one relevant example rather than describing every project.
- Distinguish lab practice from paid production experience.
- Explain your own contribution, not what a tool or assistant did for you.
- Include verification and outcome.
- Do not claim DHCP, DNS, ACLs, SSH or Entra ID hands-on work from this Cisco project until you have completed and documented those tasks.
