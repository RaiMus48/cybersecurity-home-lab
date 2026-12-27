# Troubleshooting and Lessons Learned

This record documents observed problems, actions, outcomes and lessons learned. Where an exact root cause was not established, it is explicitly noted.

## Virtual environment

| Issue | Action and outcome | Lesson |
|---|---|---|
| Insufficient primary drive storage | Placed the virtual machine on the secondary D: drive. Resolved. | Check available host storage before provisioning. |
| Initial virtual disk capacity of 25 GB | Resized to 50 GB with VBoxManage in PowerShell; confirmed capacity in VirtualBox and Ubuntu. Resolved. | Verify virtual disk and guest filesystem capacities separately. |
| Incorrect VDI file path | Located the correct VDI file and corrected the command. Resolved. | Verify file paths and quote paths containing spaces. |
| Black screen at startup | Examined Linux startup messages; Ubuntu subsequently started. Exact root cause not established. | Startup logs help investigate boot issues. |
| Linux command syntax errors | Corrected syntax and repeated the verification commands. Resolved. | Check command flags, arguments and spacing. |
| Incomplete domain name | Retested using the complete domain name; hostname resolution and connectivity succeeded. Resolved. | Distinguish DNS problems from general connectivity problems. |
| GNOME shutdown inhibitor | Investigated the shutdown message. Exact cause not confirmed. | Desktop applications and processes may temporarily delay shutdown. |

Supporting evidence: [virtual disk verification](../screenshots/04-virtual-disk.PNG), [system verification](../screenshots/03-system-verification.PNG) and [internet connectivity verification](../screenshots/07-connectivity-test.PNG).

## Milestone 2: Network and firewall troubleshooting

### Invalid Linux ping syntax

**Problem:** The `-c` flag was supplied without a packet count, producing an invalid argument error.

**Resolution:** Corrected the command to `ping -c 4 192.168.56.1`, allowing the test to run. The corrected initial ping revealed 100% packet loss. [See initial test evidence](../screenshots/10-icmp-connectivity-failure.PNG).

**Lesson:** Read error messages and validate option arguments before interpreting network results.

**Status:** Resolved.

### Asymmetric host-only connectivity

**Problem:** Windows-to-Ubuntu communication succeeded (0% loss), but the initial Ubuntu-to-Windows ping failed (100% loss).

**Investigation:** Verified interfaces, IPv4 addresses and routes. Windows Firewall was identified as the likely cause of the inbound ICMP failure.

**Resolution:** Created the restricted `CyberLab - Allow ICMPv4` rule and retested. Ubuntu-to-Windows connectivity was verified with four replies, 0% packet loss and an average RTT of 0.326 ms. The firewall remained enabled. [See before-and-after evidence](../screenshots/13-bidirectional-connectivity.PNG).

**Lesson:** Test connectivity in both directions, inspect inbound rules and permit only the required traffic.

**Status:** Resolved.

### Windows System Error 5: Access Denied

**Problem:** The initial PowerShell firewall command failed with a permission error. [See access-denied evidence](../screenshots/11-powershell-permission-error.PNG).

**Resolution:** Opened PowerShell as administrator, verified elevation and successfully created the rule. [See successful rule creation](../screenshots/12-windows-firewall-rule.PNG).

**Lesson:** Use elevated privileges only for operations that require them.

**Status:** Resolved.

For the complete firewall configuration, commands and test results, see [Network Configuration](network-configuration.md).
