# Lab Screenshots

This directory contains visual evidence of the cybersecurity
home lab configuration, system verification, networking,
and security testing.

Sensitive information is redacted before publication.

## Existing evidence

| File | Description |
|---|---|
| [01-vm-configuration.PNG](01-vm-configuration.PNG) | Virtual machine configuration |
| [02-ubuntu-desktop.PNG](02-ubuntu-desktop.PNG) | Ubuntu desktop |
| [03-system-verification.PNG](03-system-verification.PNG) | System verification |
| [04-virtual-disk.PNG](04-virtual-disk.PNG) | Virtual disk allocation |
| [05-nat-configuration.PNG](05-nat-configuration.PNG) | NAT configuration |
| [06-network-interfaces.PNG](06-network-interfaces.PNG) | Network interfaces and routes |
| [07-connectivity-test.PNG](07-connectivity-test.PNG) | Internet and DNS tests |
| [08-host-only-configuration.PNG](08-host-only-configuration.PNG) | Host-only adapter configuration |

## Milestone 2: Networking and Windows Firewall evidence

| File | Description |
|---|---|
| [09-windows-network-verification.PNG](09-windows-network-verification.PNG) | Windows host-only IPv4 configuration and successful Windows-to-Ubuntu ping |
| [10-icmp-connectivity-failure.PNG](10-icmp-connectivity-failure.PNG) | Initial Ubuntu-to-Windows ping failure and command syntax errors |
| [11-powershell-permission-error.PNG](11-powershell-permission-error.PNG) | Access denied when attempting to create the firewall rule without elevation |
| [12-windows-firewall-rule.PNG](12-windows-firewall-rule.PNG) | Administrator PowerShell and successful restricted ICMPv4 rule creation |
| [13-bidirectional-connectivity.PNG](13-bidirectional-connectivity.PNG) | Before-and-after Ubuntu-to-Windows test, showing 100% and 0% packet loss respectively |

Personal identifiers and unrelated network configuration details were redacted where applicable. The screenshots document the original lab work; no test results have been fabricated.

The detailed configuration, measured results and troubleshooting are documented in [Network Configuration](../documentation/network-configuration.md) and [Troubleshooting](../documentation/troubleshooting.md).

## Milestone 3: Patching, UFW and SSH evidence

The following original captures have been identified and are awaiting redaction before publication. Filenames are reserved; no links are provided until the approved images are present in the repository.

| Planned file | Description | Publication status |
|---|---|---|
| `14-package-update.PNG` | Repository refresh reporting 138 available updates | Pending redaction |
| `15-system-upgrade.PNG` | Package upgrade output | Pending redaction |
| `16-ssh-socket-verification.PNG` | Active SSH socket, listeners and initial UFW policies | Pending redaction |
| `17-ufw-restricted-ssh-rule.PNG` | Source- and interface-specific UFW SSH rule | Pending redaction |
| `18-ufw-active-status.PNG` | UFW active status and restricted allow rule | Pending redaction |
| `19-ssh-port-connectivity.PNG` | Windows PowerShell TCP 22 reachability | Pending redaction |
| `20-ssh-authentication-and-login.PNG` | Initial password failure, subsequent successful SSH login and zero immediately available updates | Pending redaction |
| `21-ssh-remote-administration.PNG` | Remote Linux administration and environment verification | Pending redaction |

See [Milestone 3 documentation](../documentation/system-hardening-and-ssh.md) for the verified results. No evidence is claimed for unfinished security checks.
