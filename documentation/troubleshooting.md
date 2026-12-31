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

## Milestone 3: Patching, firewall and SSH

### VirtualBox clipboard sharing

**Problem:** Bidirectional clipboard sharing was attempted but did not work.

**Action:** Deferred further clipboard troubleshooting and installed OpenSSH Server to enable remote administration through the dedicated host-only network.

**Lesson:** Select an appropriate alternative administration workflow rather than treating an unrelated desktop-integration issue as a blocker.

**Status:** Clipboard issue unresolved; alternative SSH workflow operational.

### SSH password authentication failure

**Problem:** The first SSH login attempt returned `Permission denied, please try again.` and the connection later closed.

**Investigation:** The Windows TCP port 22 test had already succeeded, demonstrating that the allowed host could reach the service. The error was an authentication failure, not a TCP connectivity failure.

**Resolution:** Retried the SSH connection and successfully logged into Ubuntu using password authentication. Verified the remote environment using Linux identity, directory, interface, uptime and virtualization commands. The exact reason for the initial failure was not determined.

**Lesson:** Diagnose reachability and authentication separately. A successful TCP test is not the same as a successful login.

**Evidence:** [Successful TCP reachability test](../screenshots/19-ssh-port-connectivity.PNG) and [Authentication failure followed by successful login](../screenshots/20-ssh-authentication-and-login.PNG).

**Status:** Remote login verified; initial failure resolved operationally. Independent host fingerprint verification and SSH key authentication remain pending.

See [Milestone 3](system-hardening-and-ssh.md) for the full commands, verification results and security limitations.

## Milestone 4: Cross-platform command execution

### Windows PowerShell command executed inside the Ubuntu SSH shell

**Problem:** Invoking `Test-NetConnection` inside the Ubuntu SSH session returned `command not found` for both TCP probes.

**Investigation:** Recognized that the prompt belonged to the Ubuntu guest. The command is a Windows PowerShell cmdlet; this error did not establish a network connectivity problem.

**Resolution:** Exited SSH with `exit`, confirmed the Windows PowerShell prompt, and ran both tests from the Windows host. TCP port 22 succeeded; port 631 failed while ICMP reachability succeeded.

**Lesson:** Verify the active shell and distinguish execution-environment errors from network or service failures. Compare local service binding with observed remote reachability before drawing conclusions about firewall behavior.

**Status:** Resolved. See [Original command error](../screenshots/26-cross-platform-command-error.PNG) and [Corrected test results](../screenshots/27-remote-network-exposure.PNG); full results and limitations are documented in [Milestone 4](network-investigation.md).

## Milestone 5: HTTP service and firewall testing

| Observation | Investigation and outcome | Lesson |
|---|---|---|
| TCP 8000 initially unreachable | Confirmed the Python listener with `ss` and active default-deny UFW. Added a source-, destination-, interface-, port- and protocol-specific rule; Windows TCP retest succeeded. | Distinguish a listening service from remotely permitted access; change only the required firewall policy. |
| HTTP 404 on deliberately nonexistent path | Captured and reconstructed the request and 404 response in Wireshark. | A valid HTTP error response indicates application-layer handling, not a failed TCP connection. |
| Temporary service exposure | Stopped the server, deleted the HTTP firewall rule and checked both listeners and Windows TCP connectivity. TCP 8000 was unavailable and TCP 22 still succeeded. | Remove temporary services and exceptions; verify intended access remains. |

Evidence: [Before/after HTTP connectivity](../screenshots/30-http-firewall-before-after.PNG), [404 stream](../screenshots/43-wireshark-failed-stream.PNG), [final firewall status](../screenshots/49-ufw-final-status.PNG), [final TCP tests](../screenshots/51-final-http-and-ssh-connectivity.PNG). See [Milestone 5](http-traffic-analysis.md) for packet analysis, security findings and test limitations.
