# Milestone 3: System Patching, Firewall Hardening and SSH Remote Administration

**Status:** Completed for the activities described below. The overall home lab remains in progress.

## Objective

Apply Ubuntu package updates, establish secure remote administration from Windows, and limit inbound SSH access to the dedicated host-only lab interface. This builds on the previously verified [network configuration](network-configuration.md) without changing the existing NAT and host-only design.

## 1. System patching

Refreshed the Ubuntu package repository indexes and reviewed the available upgrades.

```bash
sudo apt update
apt list --upgradable
```

The package manager reported **138 packages available for upgrade**. System upgrades were then performed. The later successful SSH login banner reported **0 updates that could be applied immediately**.

The package upgrade operation can be reproduced with `sudo apt upgrade`; the saved upgrade-output screenshot does not capture the exact invocation or any flags used. A post-upgrade reboot requirement was not verified. The login banner also noted that Expanded Security Maintenance for Applications was not enabled. Zero immediately available updates is a point-in-time observation, not proof that all possible security updates are installed or that the system is free of vulnerabilities.

**Security principle:** Regularly refreshing and applying package updates helps reduce exposure to known vulnerabilities. Reboot requirements and running versions should be checked separately.

**Evidence:** [Repository refresh (138 available updates)](../screenshots/14-package-update.PNG) · [System upgrade output](../screenshots/15-system-upgrade.PNG). The subsequent [SSH login banner](../screenshots/20-ssh-authentication-and-login.PNG) reports zero immediately available updates.

## 2. OpenSSH Server and socket verification

An attempt to enable bidirectional clipboard sharing in VirtualBox was unsuccessful. Rather than spending more time troubleshooting clipboard integration, SSH was selected as the remote administration method.

OpenSSH Server was installed and its systemd socket and listening TCP ports were checked.

```bash
sudo apt install openssh-server
systemctl status ssh.socket
ss -tln
```

| Verification | Observed result |
|---|---|
| OpenSSH Server installation | Package setup completed |
| `ssh.socket` | Loaded, enabled and active (listening) |
| Socket activation | Triggers `ssh.service` |
| IPv4 listener | `0.0.0.0:22` |
| IPv6 listener | `[::]:22` |

The listener is not bound exclusively to the host-only IP. Network access is restricted through the guest firewall rather than by changing the socket binding.

**Evidence:** [SSH socket and TCP listener verification](../screenshots/16-ssh-socket-verification.PNG).

## 3. Ubuntu firewall configuration

UFW initially reported an inactive firewall. Configured restrictive defaults and added a narrowly scoped SSH exception before enabling it.

```bash
sudo ufw status verbose
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow in on enp0s8 from 192.168.56.1 to any port 22 proto tcp
sudo ufw show added
sudo ufw enable
sudo ufw status verbose
```

| Setting | Observed configuration |
|---|---|
| Firewall status | Active; enabled on system startup |
| Default incoming policy | Deny |
| Default outgoing policy | Allow |
| Default routed policy | Disabled |
| Logging | On (Low) |
| Permitted incoming service | TCP port 22 |
| Permitted interface | `enp0s8` (host-only) |
| Permitted source IPv4 address | `192.168.56.1` (Windows host) |
| Rule displayed by UFW | `22/tcp on enp0s8 ALLOW IN 192.168.56.1` |

The exception permits the designated Windows lab host to initiate SSH connections over the host-only interface. It does not create a general allow rule for the entire subnet or a broad SSH exception on all interfaces.

**Security principles:** Default deny, least privilege, limited service exposure and layered network access controls. The configuration was inspected, but rejection of unauthorized source addresses or interfaces was not tested.

**Evidence:** [Restricted UFW SSH exception](../screenshots/17-ufw-restricted-ssh-rule.PNG) · [Active firewall configuration](../screenshots/18-ufw-active-status.PNG).

## 4. Windows-to-Ubuntu TCP connectivity

Used Windows PowerShell to verify that the SSH service was reachable through the intended virtual network.

```powershell
Test-NetConnection 192.168.56.101 -Port 22
```

| Field | Result |
|---|---|
| Remote address | `192.168.56.101` |
| Remote port | `22` |
| Interface alias | Ethernet 4 |
| Source address | `192.168.56.1` |
| `TcpTestSucceeded` | `True` |

This verifies successful TCP connectivity from the allowed host; it does not verify authentication or the rejection of unauthorized connections.

**Evidence:** [Successful Windows TCP port 22 test](../screenshots/19-ssh-port-connectivity.PNG).

## 5. SSH authentication and remote administration

Connected to the Ubuntu guest using the Windows OpenSSH client. The username is replaced by a placeholder in this documentation.

```powershell
ssh <lab-user>@192.168.56.101
```

The first connection displayed a host authenticity prompt; the displayed host key was accepted and recorded in the client's known-hosts file. Independent verification of the fingerprint was not performed.

An initial password authentication attempt failed with `Permission denied, please try again.` The connection closed. A subsequent password-authenticated connection succeeded. The exact cause of the initial failure was not established.

The successful SSH session displayed the Ubuntu login banner, including zero updates that could be applied immediately. The following commands were then executed remotely:

```bash
whoami
hostname
pwd
ip -br a
uptime
systemd-detect-virt
```

| Command | Verification result |
|---|---|
| `whoami` | Confirmed the logged-in Linux user (redacted) |
| `hostname` | Confirmed the guest hostname (redacted) |
| `pwd` | Confirmed the user's home directory (personal path redacted) |
| `ip -br a` | Both `enp0s3` (10.0.2.15/24) and `enp0s8` (192.168.56.101/24) were up |
| `uptime` | Confirmed the running guest and displayed system uptime and load |
| `systemd-detect-virt` | Returned `oracle`, identifying Oracle VirtualBox |

These results demonstrate functional remote Linux administration through the Windows host-only network using password authentication. SSH key-based authentication has not been configured or verified.

**Evidence:** [Initial authentication failure and successful SSH login](../screenshots/20-ssh-authentication-and-login.PNG) · [Remote Linux administration verification](../screenshots/21-ssh-remote-administration.PNG).

## 6. Troubleshooting and skills demonstrated

- Package repository maintenance and system patching.
- Diagnosed an unsuccessful clipboard-sharing attempt and selected SSH as an alternative administration workflow.
- Installed a Linux network service and interpreted systemd socket and TCP listener status.
- Implemented a default-deny host firewall with an interface- and source-specific exception.
- Distinguished TCP reachability from SSH authentication.
- Recovered from an authentication failure and verified a remote session.
- Applied least privilege and reduced unnecessary inbound service exposure.

See [Troubleshooting and Lessons Learned](troubleshooting.md) for the consolidated issue record and [Network Architecture](../diagrams/network-topology.md) for the updated topology.

## 7. Evidence and remaining work

Eight original screenshots supporting package updates, upgrades, SSH socket verification, UFW configuration, TCP connectivity, authentication and remote administration are published in the [evidence inventory](../screenshots/README.md). The relevant account and device identifiers and unrelated desktop content were concealed using opaque pixel redaction and limited cropping. The commands and results remain unchanged. No missing screenshots or test results have been fabricated.

- [x] Refresh package repositories and perform system upgrades.
- [x] Install and verify OpenSSH Server.
- [x] Configure, enable and inspect UFW with a restricted SSH rule.
- [x] Verify authorized TCP 22 connectivity and successful password-authenticated remote administration.
- [ ] Verify post-upgrade restart requirement.
- [ ] Independently verify the SSH host fingerprint.
- [ ] Configure and verify SSH key-based authentication.
- [ ] Test rejection of unauthorized connections and broader network isolation.
- [x] Install network investigation tools (completed in [Milestone 4](network-investigation.md)).

The larger project remains in progress. HTTP configuration, firewall testing and network traffic analysis were completed in [Milestone 5](http-traffic-analysis.md), including removal of the temporary HTTP exception and confirmation that authorized SSH remained reachable. Security log analysis and a baseline VM snapshot remain pending.
