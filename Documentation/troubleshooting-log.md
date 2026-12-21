# Troubleshooting Log

## Case 01 — SW1 cannot reach the TFTP backup server

**Status:** Issue identified; corrective configuration and verification are pending.

### Context

During the configuration-backup phase, SERVER01 was configured with its TFTP service enabled. R1 successfully reached SERVER01 at `192.168.50.10` and transferred its saved startup configuration:

```text
[OK - 1149 bytes]
1149 bytes copied in 0 secs
```

When the same reachability test was performed from SW1, the ping failed:

```text
Sending 5, 100-byte ICMP Echos to 192.168.50.10, timeout is 2 seconds:
.....
Success rate is 0 percent (0/5)
```

### Evidence collected

Commands run on SW1:

- `show vlan brief`
- `show interfaces trunk`
- `show ip interface brief`

Findings:

1. VLANs 10, 20, 30, 40 and 50 existed and were active.
2. SW1 Gi0/2 was trunking and carried VLANs 10, 20, 30, 40 and 50. The output showed those VLANs active and in spanning-tree forwarding state.
3. SW1 Gi0/1 was trunking to R1 and allowed VLANs 10 and 20.
4. The `show ip interface brief` output showed VLAN1 as unassigned and administratively down. No management SVI for VLAN40 was configured.
5. The switch therefore had no management IP address configured for IP-based management traffic.

### Root cause identified

SW1 was operating as a Layer 2 switch and forwarding VLAN traffic, but it had no configured Switch Virtual Interface (SVI) with an IP address. A Layer 2 switch does not need a management IP to switch ordinary user frames, but it does need an SVI and a valid default-gateway setting to originate management traffic to devices on other IP networks.

### Planned corrective configuration — not yet verified

The selected management network is VLAN40:

- R1 VLAN40 gateway: `192.168.40.1/24`
- Planned SW1 management address: `192.168.40.2/24`

Proposed SW1 commands:

```cisco
enable
configure terminal
interface vlan 40
 ip address 192.168.40.2 255.255.255.0
 no shutdown
exit
ip default-gateway 192.168.40.1
end
```

### Verification still required

After applying the configuration:

1. Run `show ip interface brief` and confirm `Vlan40` is `192.168.40.2` and `up/up`.
2. Ping the management gateway `192.168.40.1`.
3. Ping SERVER01 at `192.168.50.10`.
4. Only after reachability is confirmed, retry the TFTP backup using `copy startup-config tftp:` and destination filename `SW1-backup.cfg`.
5. Save the corrected switch configuration with `copy running-config startup-config` after verifying it.

### Lesson learned

A switch can successfully forward Layer 2 traffic while having no management IP of its own. VLAN creation and trunking do not automatically create a management SVI. Management-plane connectivity must be configured and verified separately.

**Evidence boundary:** This case is recorded as an identified configuration gap and proposed fix. Do not describe it as resolved until the SVI is configured, its state is verified, and SW1 successfully reaches SERVER01.
