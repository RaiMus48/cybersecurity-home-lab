# Cybersecurity Home Lab

## Project Overview

This project focuses on building a controlled cybersecurity
home lab to develop practical skills in virtualization,
Linux administration, networking, system security,
and defensive cybersecurity.

## Host Environment

| Component | Specification |
|---|---|
| Operating System | Windows |
| Processor | AMD Ryzen 5 5600H |
| RAM | 32 GB |
| Hypervisor | Oracle VirtualBox |

## Virtual Machine Configuration

| Component | Specification |
|---|---|
| VM Name | CyberLab |
| Guest OS | Ubuntu 26.04.1 LTS |
| RAM | 8 GB |
| Virtual CPUs | 4 |
| Virtual Disk | 50 GB (Dynamically Allocated) |
| Graphics Controller | VMSVGA |

## Project Progress

- [x] Virtual environment setup
- [x] Ubuntu system verification
- [x] NAT and host-only network configuration
- [x] Bidirectional Windows–Ubuntu communication
- [x] Restricted Windows Firewall ICMPv4 rule
- [x] Ubuntu package updates and system upgrades
- [x] OpenSSH Server installation and password-based remote administration
- [x] Linux firewall hardening with UFW and restricted SSH access
- [ ] Post-upgrade restart requirement verification
- [ ] Independent SSH host fingerprint verification and key-based authentication
- [ ] Unauthorized connection rejection and broader network isolation testing
- [x] Install and verify essential cybersecurity tools
- [x] Local Nmap port scanning and service version detection
- [x] Listening socket investigation and Windows-to-Ubuntu TCP reachability comparison
- [x] Temporary HTTP service configuration and restricted UFW access testing
- [x] HTTP and TCP packet capture, Wireshark analysis and secure evidence transfer
- [x] Temporary HTTP exposure removed; SSH access retained
- [ ] Practical DNS and Netcat exercises
- [ ] Security log analysis
- [ ] Baseline VM snapshot

## Practical Achievements

- Verified hardware virtualization support.
- Installed and configured Oracle VirtualBox.
- Created and configured a Linux virtual machine.
- Resolved host storage limitations.
- Resized a virtual disk using VBoxManage and PowerShell.
- Troubleshot and corrected a virtual disk file path error.
- Observed and interpreted Linux startup logs.
- Successfully installed Ubuntu Desktop.

- Verified IPv4 addressing, routing, internet access and DNS resolution.
- Diagnosed asymmetric ICMP connectivity and restored bidirectional communication with a narrowly scoped Windows Firewall rule.
- Resolved a PowerShell permissions error through administrative elevation.
- Refreshed Ubuntu repositories and performed system upgrades; the subsequent SSH login reported zero immediately available updates.
- Configured a default-deny inbound UFW firewall and a source- and interface-restricted SSH exception.
- Verified TCP port 22 reachability from Windows, resolved an initial SSH authentication failure and successfully administered Ubuntu remotely.
- Installed and verified a network investigation toolkit, identified two open TCP ports in a local Nmap scan and detected their reported service versions.
- Inspected listening sockets and compared the local results with Windows TCP probes: SSH succeeded, while CUPS was not remotely reachable through the tested host-only path.
- Diagnosed a cross-platform command environment error and repeated the tests from the correct shell.
- Deployed a non-root HTTP service on the lab-only interface, demonstrated default-deny firewall behavior and restricted access to the Windows host.
- Captured 30 TCP packets (zero kernel drops), reconstructed three HTTP transactions (two 200 responses and one 404), and securely transferred the capture using SCP.
- Demonstrated readable plaintext HTTP payloads, inspected server information disclosure, and removed temporary HTTP access while retaining SSH connectivity.

## Skills Developed

- Virtualization
- Linux system installation
- Windows PowerShell
- Virtual disk management
- Technical troubleshooting
- System configuration
- Virtual networking, IPv4 subnetting and routing
- ICMP connectivity troubleshooting
- Windows Firewall administration and least privilege
- Ubuntu package management and system patching
- Linux service and socket inspection
- UFW firewall administration
- SSH remote administration and authentication troubleshooting
- Nmap port and service discovery
- Listening socket and network exposure analysis
- Cross-platform connectivity testing
- HTTP request/response and status-code analysis
- TCP packet capture, stream reconstruction and reassembly
- Wireshark filtering, protocol hierarchy, conversations and endpoints
- Secure evidence transfer and temporary service cleanup

## Tools and Technologies

- Oracle VirtualBox
- Ubuntu Desktop
- Windows PowerShell
- VBoxManage
- APT package manager
- systemd and ss
- OpenSSH Server and Windows OpenSSH client
- UFW
- Nmap, tcpdump, cURL, SCP, Python HTTP server, Wireshark and Npcap (practised/installed for lab work)
- OpenBSD Netcat and DNS utilities (installed and verified; practical exercises pending)

## Documentation

- [Virtual environment setup](documentation/virtual-environment.md)
- [Ubuntu system verification](documentation/system-verification.md)
- [Network configuration and Windows Firewall](documentation/network-configuration.md)
- [System patching, firewall hardening and SSH administration](documentation/system-hardening-and-ssh.md)
- [Network investigation and service discovery](documentation/network-investigation.md)
- [HTTP services, firewall testing and network traffic analysis](documentation/http-traffic-analysis.md)
- [Troubleshooting and lessons learned](documentation/troubleshooting.md)
- [Network architecture diagram](diagrams/network-topology.md)
- [Screenshot evidence](screenshots/README.md)

## Project Status

**In Progress** — Milestone 5 (HTTP services, firewall testing and network traffic analysis) completed for the documented scope. Temporary HTTP exposure has been removed and authorized SSH remains reachable. Security log analysis is the next practical milestone; DNS/Netcat exercises, additional SSH verification, post-upgrade restart verification, broader isolation testing and the baseline snapshot remain pending.
