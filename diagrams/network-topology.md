# Home Lab Network Architecture

```mermaid
flowchart TD
    Internet((Internet))
    Windows["Windows host / Oracle VirtualBox"]
    WinNIC["Windows Ethernet 4<br/>192.168.56.1/24"]
    WinFW["Windows Firewall<br/>Restricted inbound ICMPv4 type 8"]
    HostNet["Host-only network<br/>192.168.56.0/24"]
    NATGW["VirtualBox NAT gateway<br/>10.0.2.2"]

    subgraph Lab["Ubuntu 26.04.1 LTS VM — CyberLab"]
        NATNIC["Adapter 1: NAT<br/>enp0s3<br/>10.0.2.15/24"]
        HostNIC["Adapter 2: Host-only<br/>enp0s8<br/>192.168.56.101/24"]
        UFW["UFW active<br/>Deny incoming / allow outgoing<br/>SSH exception: source 192.168.56.1 on enp0s8"]
        SSH["OpenSSH Server<br/>ssh.socket<br/>TCP 22"]
        Loopback["Loopback<br/>127.0.0.1 / ::1"]
        CUPS["CUPS / IPP<br/>TCP 631 — loopback only"]
        Loopback --> CUPS
        HostNIC -->|"Inbound SSH TCP 22"| UFW
        UFW -->|"Permitted SSH connections"| SSH
    end

    NATNIC --> NATGW
    NATGW --> Internet
    Windows --- WinNIC
    WinFW --- WinNIC
    WinNIC <-->|"ICMP tested; SSH client TCP 22"| HostNet
    HostNet <-->|"Dedicated lab communication"| HostNIC
```

## Design and verification

- NAT provides internet access through the VirtualBox NAT gateway.
- The default route uses the NAT interface (`enp0s3`).
- The dedicated host-only network supports communication between the Windows host (`192.168.56.1`) and the Ubuntu guest (`192.168.56.101`).
- The inbound Windows Firewall rule is scoped to ICMPv4 echo requests (type 8), the guest and host lab IPs, and interface Ethernet 4. The firewall remains enabled.
- Promiscuous mode is set to Deny on the host-only adapter.
- Milestone 2 verified bidirectional host-only ICMP connectivity with 0% packet loss in both directions. The Ubuntu-to-Windows retest averaged 0.326 ms after the Windows firewall rule was created. Continued internet connectivity was reported.
- Milestone 3 enabled UFW with default-deny incoming and default-allow outgoing policies. Incoming SSH is permitted through `enp0s8` only for source IPv4 address `192.168.56.1`. A Windows TCP port 22 test succeeded through Ethernet 4, followed by a successful password-authenticated SSH session.
- Milestone 4 identified CUPS TCP 631 on loopback only. From Windows, TCP 22 succeeded and TCP 631 failed while ICMP reachability remained successful. This observation does not independently establish which control caused the failure.
- The SSH listener is not interface-bound; the UFW rule implements the access restriction. The diagram shows logical network paths and configured policy, not proof of complete network isolation. Unauthorized-connection rejection and broader isolation testing remain pending.

See [Network Configuration](../documentation/network-configuration.md) and [System Patching, Firewall Hardening and SSH Remote Administration](../documentation/system-hardening-and-ssh.md) and [Network Investigation and Service Discovery](../documentation/network-investigation.md) for detailed settings and test results.
