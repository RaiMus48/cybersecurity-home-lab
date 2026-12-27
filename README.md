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
- [ ] Essential cybersecurity tools
- [ ] SSH configuration
- [ ] Linux firewall configuration and broader isolation testing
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

## Tools and Technologies

- Oracle VirtualBox
- Ubuntu Desktop
- Windows PowerShell
- VBoxManage

## Documentation

- [Virtual environment setup](documentation/virtual-environment.md)
- [Ubuntu system verification](documentation/system-verification.md)
- [Network configuration and Windows Firewall](documentation/network-configuration.md)
- [Troubleshooting and lessons learned](documentation/troubleshooting.md)
- [Network architecture diagram](diagrams/network-topology.md)
- [Screenshot evidence](screenshots/README.md)

## Project Status

**In Progress** — Milestone 2 (virtual networking and Windows Firewall administration) completed; Linux service configuration, security analysis and baseline snapshot remain pending.
