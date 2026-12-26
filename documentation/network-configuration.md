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

## Security Considerations

- NAT avoids directly bridging the virtual machine to the physical network.
- Host-only networking provides a separate host-to-guest communication path.
- Promiscuous mode is disabled on the host-only adapter.
- Personal and device identifiers have been redacted from screenshots.
- Firewall configuration and network isolation testing remain pending.

## Skills Demonstrated

- Virtual network configuration
- NAT and host-only networking
- IPv4 addressing and subnet interpretation
- DHCP fundamentals
- Routing table interpretation
- DNS resolution testing
- ICMP connectivity testing
- Network troubleshooting

## Progress

- [x] Configure NAT adapter
- [x] Verify NAT IP assignment
- [x] Verify internet connectivity
- [x] Verify DNS resolution
- [x] Configure host-only adapter
- [x] Verify host-only IP assignment
- [ ] Test Windows-to-Ubuntu communication
- [ ] Verify network isolation
- [ ] Configure SSH
- [ ] Configure firewall rules
- [ ] Analyse network traffic

## Status

In Progress.
