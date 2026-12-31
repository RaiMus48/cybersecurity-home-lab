# Milestone 4: Network Investigation and Service Discovery

**Status:** Completed for the documented scope. The overall cybersecurity home lab remains in progress.

## Objective and scope

Install and verify a foundational network investigation toolkit, inventory local listening services, identify reported service versions, and compare local TCP port states with reachability from the Windows host. All active probes in this milestone were restricted to the owned CyberLab virtual machine and its dedicated host-only network. The network configuration and existing access controls are documented in [Milestone 2](network-configuration.md) and [Milestone 3](system-hardening-and-ssh.md).

## 1. Network investigation toolkit

From the Ubuntu SSH session, refreshed the APT package indexes and requested installation of the investigation tools.

```bash
sudo apt update
sudo apt install nmap tcpdump netcat-openbsd dnsutils curl
```

APT selected `bind9-dnsutils` for the requested DNS utilities package. It reported that tcpdump, OpenBSD Netcat and the DNS utilities were already installed; Nmap and cURL were requested for installation along with their dependencies. One package was available for upgrade and was not upgraded during this operation. The installation-output capture ends while packages are being configured; subsequent command output confirms the tools were available.

| Tool | Verified version | Purpose |
|---|---|---|
| Nmap | 7.98 | Host and service discovery |
| tcpdump | 4.99.6 | Packet capture and inspection |
| OpenBSD Netcat | Debian patchlevel 1.234-1 | TCP/UDP connection testing |
| Dig (BIND DNS utilities) | 9.20.24-1ubuntu0.5-Ubuntu | DNS lookup and investigation |
| cURL | 8.18.0 | HTTP and other protocol requests |

Verification commands practised:

```bash
nmap --version
tcpdump --version
nc -h
dig -v
curl --version
```

Nmap's version is independently visible in the scan banner; the other tools' help or version output appears in the verification capture. Packet capture, DNS queries, Netcat connection testing and HTTP requests have not yet been performed in this milestone.

**Evidence:** [APT package refresh and installation output](../screenshots/22-network-tools-installation.PNG) · [Tool verification and initial scan](../screenshots/23-tool-verification-and-nmap-scan.PNG).

## 2. Local TCP port discovery

Executed a basic Nmap scan against the Ubuntu guest's loopback address:

```bash
nmap 127.0.0.1
```

| Observation | Result |
|---|---|
| Target | localhost (127.0.0.1) |
| Host state | Up |
| TCP ports scanned | 1,000 (default scan selection) |
| Open TCP ports | 2 |
| Closed TCP ports | 998 (connection refused) |
| Scan duration | 0.05 seconds |

| Port | Reported state | Service label |
|---|---|---|
| 22/tcp | Open | ssh |
| 631/tcp | Open | ipp |

This scan establishes local reachability of the two discovered services, not their reachability from a different machine. Nmap's default service labels are not independent proof of the running application, so a targeted version scan followed.

**Evidence:** [Initial Nmap scan](../screenshots/23-tool-verification-and-nmap-scan.PNG).

## 3. Service version detection

```bash
nmap -sV -p 22,631 127.0.0.1
```

The `-sV` option requests service/version detection and the `-p` option limits the test to the selected ports.

| Port | State | Service | Reported version |
|---|---|---|---|
| 22/tcp | Open | SSH | OpenSSH 10.2p1 Ubuntu 2ubuntu3.8 (protocol 2.0) |
| 631/tcp | Open | IPP | CUPS 2.4 |

The version-detection scan completed in 6.34 seconds. These are Nmap-reported identifications; no vulnerability assessment or exploitation was performed. An open port or version number alone is not proof of a vulnerability.

**Evidence:** [Targeted Nmap service/version scan](../screenshots/24-service-version-detection.PNG).

## 4. Listening socket and process investigation

```bash
sudo ss -tulpn
```

The flags display TCP and UDP listening/unconnected sockets, numerical addresses/ports and associated processes.

### TCP listeners observed

| Port | Local address or binding | Process | Interpretation |
|---|---|---|---|
| 22 | 0.0.0.0 and [::] | sshd, systemd | SSH listeners on IPv4 and IPv6 wildcard addresses |
| 53 | 127.0.0.53 and 127.0.0.54 | systemd-resolved | Local DNS resolver listeners |
| 631 | 127.0.0.1 and [::1] | cupsd | Printing service on loopback only |

### Selected UDP sockets observed

| Port | Process | Interpretation |
|---|---|---|
| 53 | systemd-resolved | DNS resolver |
| 323 | chronyd | Time synchronization management |
| 5353 | avahi-daemon | Multicast DNS |
| 3702 and additional UDP sockets | python3 | Specific application purpose not investigated |

The local socket inventory corroborates the Nmap SSH and printing-service findings. Wildcard binding is distinct from network reachability: an inbound firewall policy can restrict access to a listening service. The Python process is not presumed malicious or identified beyond its observed process name.

**Evidence:** [Listening sockets and associated processes](../screenshots/25-listening-services.PNG).

## 5. Remote reachability from Windows

To compare local service discovery with remote access, exited the SSH shell and executed the following commands in Windows PowerShell:

```powershell
Test-NetConnection 192.168.56.101 -Port 22
Test-NetConnection 192.168.56.101 -Port 631
```

| Network parameter | Verified value |
|---|---|
| Source IPv4 | 192.168.56.1 |
| Source interface | Ethernet 4 |
| Destination IPv4 | 192.168.56.101 |
| Ubuntu interface | enp0s8 |

| Service | Port | Local Nmap state | Windows TCP test | ICMP reachability |
|---|---|---|---|---|
| SSH | 22 | Open | True | Not separately reported in this test |
| CUPS / IPP | 631 | Open | False (TCP connect failed) | True (RTT displayed as 0 ms) |

The approved Windows host could reach SSH through the host-only network. The CUPS TCP test failed while the guest responded to ICMP. This is consistent with the observed loopback-only CUPS socket bindings and existing UFW configuration, but the test does not independently isolate the reason for the failed TCP connection. It does not validate rejection of SSH from a different or unauthorized source, IPv6 access, or full network isolation.

**Evidence:** [Windows TCP reachability and unsuccessful CUPS test](../screenshots/27-remote-network-exposure.PNG).

## 6. Troubleshooting

Initially attempted the Windows-specific `Test-NetConnection` command inside the Ubuntu SSH shell, which returned `command not found`. Exited that shell using `exit`, confirmed the Windows PowerShell prompt, and repeated both tests successfully (with the intended contrasting TCP results). The Ubuntu VM remained running.

**Lesson:** Identify the current execution environment before interpreting command failure. A shell syntax or environment error is not evidence of network failure.

**Evidence:** [Incorrect command environment](../screenshots/26-cross-platform-command-error.PNG) · [Corrected Windows PowerShell tests](../screenshots/27-remote-network-exposure.PNG). See the [troubleshooting record](troubleshooting.md).

## 7. Skills demonstrated

- Linux package management and verification of installed tools.
- Nmap TCP port discovery and service version detection.
- Listening socket, protocol, process and address-binding interpretation.
- Comparing local service availability with authorized remote TCP reachability.
- Distinguishing network, service, firewall and command-environment observations.
- Documenting test scope, results, limitations and uncertainty.

## 8. Progress and evidence

- [x] Install and verify the investigation toolkit.
- [x] Perform a local Nmap scan.
- [x] Identify reported service versions.
- [x] Inspect listening sockets and associated processes.
- [x] Compare local port states with Windows TCP reachability.
- [x] Diagnose and correct the cross-platform command environment error.
- [x] Configure and test an HTTP server (completed in [Milestone 5](http-traffic-analysis.md)).
- [x] Perform practical packet capture and HTTP analysis (completed in [Milestone 5](http-traffic-analysis.md)).
- [ ] Perform practical DNS and Netcat exercises.
- [ ] Investigate security logs.
- [ ] Verify post-upgrade restart requirements.
- [ ] Independently verify SSH host fingerprint and configure key-based authentication.
- [ ] Test rejection of unauthorized SSH connections and broader isolation.
- [ ] Create a baseline VM snapshot.

Six original screenshots were published with opaque pixel redactions and limited cropping. Personal account names, hostnames, directory paths and device-specific IPv6 identifiers have been excluded or concealed; observed commands and results are preserved. See the [complete screenshot inventory](../screenshots/README.md).

**Subsequent milestone:** [HTTP services, firewall testing and network traffic analysis](http-traffic-analysis.md) is completed for its documented scope. Security log investigation remains pending.
