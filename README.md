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
- [ ] Essential cybersecurity tools
- [ ] HTTP server configuration
- [ ] Network traffic analysis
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

## Tools and Technologies

- Oracle VirtualBox
- Ubuntu Desktop
- Windows PowerShell
- VBoxManage
- APT package manager
- systemd and ss
- OpenSSH Server and Windows OpenSSH client
- UFW

## Documentation

- [Virtual environment setup](documentation/virtual-environment.md)
- [Ubuntu system verification](documentation/system-verification.md)
- [Network configuration and Windows Firewall](documentation/network-configuration.md)
- [System patching, firewall hardening and SSH administration](documentation/system-hardening-and-ssh.md)
- [Troubleshooting and lessons learned](documentation/troubleshooting.md)
- [Network architecture diagram](diagrams/network-topology.md)
- [Screenshot evidence](screenshots/README.md)

## Project Status

**In Progress** — Milestone 3 (system patching, firewall hardening and SSH remote administration) completed for the documented scope. The next step is installing network investigation tools. Additional SSH security verification, isolation testing, traffic and log analysis, and the baseline snapshot remain pending.
