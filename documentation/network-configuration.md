# Network Configuration

## Objective

Configure separate virtual network adapters to provide internet
connectivity and enable controlled communication between the
Windows host and Ubuntu virtual machine.

## Network Adapter Configuration

| Component | Adapter 1 | Adapter 2 |
|---|---|---|
| Network Mode | NAT | Host-only |
| Linux Interface | enp0s3 | enp0s8 |
| IPv4 Address | 10.0.2.15/24 | 192.168.56.101/24 |
| Subnet | 10.0.2.0/24 | 192.168.56.0/24 |
| Subnet Mask | 255.255.255.0 | 255.255.255.0 |
| Default Gateway | 10.0.2.2 | None |
| Interface Status | Connected | Connected |

## NAT Networking

Network Address Translation (NAT) allows the virtual machine
to access external networks through the host computer.

The virtual machine received its NAT IPv4 address through DHCP.

### Configuration Evidence

![NAT Configuration](../screenshots/05-nat-configuration.PNG)

## Host-Only Networking

The host-only adapter provides a dedicated virtual network
for communication between the host and guest systems without
directly bridging the guest to the physical network.

| Setting | Configuration |
|---|---|
| Adapter Name | VirtualBox Host-Only Ethernet Adapter |
| Adapter Type | Intel PRO/1000 MT Desktop (82540EM) |
| Promiscuous Mode | Deny |
| Virtual Cable | Connected |
| Assigned IPv4 Address | 192.168.56.101/24 |

### Configuration Evidence

![Host-Only Adapter](../screenshots/08-host-only-configuration.PNG)

## Network Verification

The following Linux commands were used to inspect network
interfaces, routing information, and connection status.

| Command | Purpose |
|---|---|
| `ip -br a` | Display interfaces and IP addresses |
| `ip route` | Inspect the routing table |
| `nmcli device status` | Verify network interface status |
| `ping -c 4 1.1.1.1` | Test external IPv4 connectivity |
| `ping -c 4 example.com` | Test hostname resolution and connectivity |

Additional host-side and cross-platform verification commands:

| Command | Platform | Purpose |
|---|---|---|
| `ipconfig` | Windows | Verify the dedicated host-only interface |
| `ping 192.168.56.101` | Windows | Test connectivity to Ubuntu |
| `ping -c 4 192.168.56.1` | Ubuntu | Test connectivity to Windows |

### Interface and Routing Evidence

![Network Interfaces](../screenshots/06-network-interfaces.PNG)

## Connectivity Test Results

| Destination | Packets Sent | Packets Received | Packet Loss | Average RTT |
|---|---|---|---|---|
| 1.1.1.1 | 4 | 4 | 0% | 17.263 ms |
| example.com | 4 | 4 | 0% | 17.931 ms |

Both tests completed successfully, confirming external IPv4
connectivity and successful hostname resolution.

### Connectivity Evidence

![Connectivity Tests](../screenshots/07-connectivity-test.PNG)

## Milestone 2: Bidirectional Connectivity

The Windows host and Ubuntu guest share the dedicated host-only subnet.

| Device | Interface | IPv4 address |
|---|---|---|
| Windows host | Ethernet 4 | 192.168.56.1/24 |
| Ubuntu guest | enp0s8 | 192.168.56.101/24 |

| Test | Packets sent | Packets received | Packet loss | Average RTT | Result |
|---|---:|---:|---:|---:|---|
| Windows to Ubuntu | 4 | 4 | 0% | 0 ms (Windows display; individual replies <1 ms) | Successful |
| Ubuntu to Windows, before firewall rule | 4 | 0 | 100% | — | Failed |
| Ubuntu to Windows, after firewall rule | 4 | 4 | 0% | 0.326 ms | Successful |
| External internet connectivity after configuration | Not recorded | Not recorded | Not recorded | Not recorded | Continued operation (reported) |

The asymmetric ping results indicated that Windows Firewall was a likely cause. After adding the targeted rule below, the Ubuntu-to-Windows retest received all four replies, reducing packet loss from 100% to 0% (a 100 percentage-point reduction). Ubuntu measured a minimum RTT of 0.284 ms, an average of 0.326 ms, a maximum of 0.409 ms, and an mdev of 0.048 ms.

### Host-only connectivity evidence

- [Windows host-only IPv4 configuration and successful ping](../screenshots/09-windows-network-verification.PNG)
- [Initial Ubuntu-to-Windows ICMP failure](../screenshots/10-icmp-connectivity-failure.PNG)

![Ubuntu-to-Windows ping before and after the firewall rule](../screenshots/13-bidirectional-connectivity.PNG)

## Windows Firewall Administration

An inbound rule was created in an administrator PowerShell session. Administrator privileges were verified before running the command.

| Setting | Configuration |
|---|---|
| Rule display name | CyberLab - Allow ICMPv4 |
| Direction | Inbound |
| Protocol | ICMPv4 |
| ICMP type | 8 (Echo Request) |
| Action | Allow |
| Enabled | True |
| Local address | 192.168.56.1 |
| Remote address | 192.168.56.101 |
| Interface alias | Ethernet 4 |
| Profile | Any |
| Policy store | PersistentStore |

```powershell
New-NetFirewallRule `
    -DisplayName "CyberLab - Allow ICMPv4" `
    -Direction Inbound `
    -Protocol ICMPv4 `
    -IcmpType 8 `
    -Action Allow `
    -LocalAddress 192.168.56.1 `
    -RemoteAddress 192.168.56.101 `
    -InterfaceAlias "Ethernet 4" `
    -Profile Any
```

The rule was created successfully and persisted. It allows only ICMPv4 echo requests from the guest's lab IP to the host's lab IP on the dedicated virtual interface, rather than opening all inbound traffic or disabling the firewall.

### Firewall rule evidence

![Successful restricted inbound ICMPv4 rule creation](../screenshots/12-windows-firewall-rule.PNG)

See the [network architecture diagram](../diagrams/network-topology.md) and [troubleshooting record](troubleshooting.md) for context. All published screenshots are listed in the [evidence inventory](../screenshots/README.md).

## Security Considerations

- NAT avoids directly bridging the virtual machine to the physical network.
- Host-only networking provides a separate host-to-guest communication path.
- Promiscuous mode is disabled on the host-only adapter.
- Personal and device identifiers have been redacted from screenshots.
- Windows Firewall remained enabled; the inbound echo-request rule is restricted to the host-only interface and guest IP.
- The Ubuntu guest now uses an active UFW firewall with default-deny incoming and default-allow outgoing policies. Its SSH exception is restricted to TCP port 22 from the Windows host (192.168.56.1) on enp0s8. The allowed connection was tested successfully; unauthorized rejection and broader isolation testing have not been performed.
- See [System Patching, Firewall Hardening and SSH Remote Administration](system-hardening-and-ssh.md) for the full Linux firewall configuration and TCP/SSH verification.
- Milestone 4 compared local TCP service discovery with Windows host-only TCP tests. SSH port 22 was reachable; CUPS port 631 was not, while ICMP reachability persisted. See [Network Investigation and Service Discovery](network-investigation.md) for observed socket bindings and limitations.

- Milestone 5 temporarily scoped HTTP TCP 8000 to the Windows host on enp0s8, then removed the exception and stopped the service. Final Windows tests verified TCP 8000 was unreachable and TCP 22 remained reachable. See [Milestone 5](http-traffic-analysis.md).

## Skills Demonstrated

- Virtual network configuration
- NAT and host-only networking
- IPv4 addressing and subnet interpretation
- DHCP fundamentals
- Routing table interpretation
- DNS resolution testing
- ICMP connectivity testing
- Network troubleshooting
- Windows Firewall administration
- PowerShell administration and privilege elevation
- Least privilege and cross-platform communication

## Progress

- [x] Configure NAT adapter
- [x] Verify NAT IP assignment
- [x] Verify internet connectivity
- [x] Verify DNS resolution
- [x] Configure host-only adapter
- [x] Verify host-only IP assignment
- [x] Test Windows-to-Ubuntu communication
- [x] Test Ubuntu-to-Windows communication
- [x] Create restricted Windows Firewall rule
- [x] Confirm continued internet connectivity
- [x] Configure SSH and verify password-authenticated remote access
- [x] Configure and verify Linux firewall rules
- [ ] Test unauthorized connection rejection and broader network isolation
- [ ] Independently verify SSH host fingerprint and configure key-based authentication
- [x] Compare local Nmap port states with authorized Windows TCP reachability
- [x] Test temporary HTTP firewall exception and analyze TCP/HTTP traffic (see [Milestone 5](http-traffic-analysis.md))

## Status

Milestone 2: Completed. The subsequent SSH and Linux firewall configuration is documented in [Milestone 3](system-hardening-and-ssh.md). Milestone 5 verified temporary HTTP firewall access, packet analysis and subsequent cleanup; see [HTTP Services, Firewall Testing and Network Traffic Analysis](http-traffic-analysis.md). Broader isolation testing and additional SSH security verification remain pending.
