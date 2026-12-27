# Home Lab Network Architecture

```mermaid
flowchart TD
    Internet((Internet))
    Windows["Windows host / Oracle VirtualBox"]

    subgraph Lab["Ubuntu 26.04.1 LTS VM — CyberLab"]
        NATNIC["Adapter 1: NAT<br/>enp0s3<br/>10.0.2.15/24"]
        HostNIC["Adapter 2: Host-only<br/>enp0s8<br/>192.168.56.101/24"]
    end

    NATGW["VirtualBox NAT gateway<br/>10.0.2.2"]
    HostNet["Host-only network<br/>192.168.56.0/24"]
    WinNIC["Windows Ethernet 4<br/>192.168.56.1/24"]
    FW["Windows Firewall<br/>Restricted inbound ICMPv4 type 8"]

    NATNIC --> NATGW
    NATGW --> Internet
    HostNIC <-->|"Bidirectional ICMP tested"| HostNet
    HostNet <-->|"ICMP echo requests allowed from guest only"| WinNIC
    WinNIC --- FW
    FW --- Windows
```

## Design and verification

- NAT provides internet access through the VirtualBox NAT gateway.
- The default route uses the NAT interface (`enp0s3`).
- The dedicated host-only network supports communication between the Windows host (`192.168.56.1`) and the Ubuntu guest (`192.168.56.101`).
- The inbound Windows Firewall rule is scoped to ICMPv4 echo requests (type 8), the guest and host lab IPs, and interface Ethernet 4. The firewall remains enabled.
- Promiscuous mode is set to Deny on the host-only adapter.
- Bidirectional host-only connectivity was verified with 0% packet loss in both directions. The Ubuntu-to-Windows retest averaged 0.326 ms after the firewall rule was created. Continued internet connectivity was reported.
- The topology shows the intended virtual network paths, not proof of complete network isolation. Broader isolation testing, SSH and the Linux firewall remain pending.

See [Network Configuration](../documentation/network-configuration.md) for detailed settings and test results.
