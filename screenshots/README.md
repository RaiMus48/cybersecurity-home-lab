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

The following original lab captures have been published with opaque redactions and limited cropping. Personal account names, hostnames, paths, device-specific identifiers and unrelated desktop content are concealed; the lab IPv4 addresses, commands and observed results remain visible.

| File | Description |
|---|---|
| [14-package-update.PNG](14-package-update.PNG) | Repository refresh reporting 138 available updates |
| [15-system-upgrade.PNG](15-system-upgrade.PNG) | Package upgrade output |
| [16-ssh-socket-verification.PNG](16-ssh-socket-verification.PNG) | Active SSH socket, listeners and initial UFW policies |
| [17-ufw-restricted-ssh-rule.PNG](17-ufw-restricted-ssh-rule.PNG) | Source- and interface-specific UFW SSH rule |
| [18-ufw-active-status.PNG](18-ufw-active-status.PNG) | UFW active status and restricted allow rule |
| [19-ssh-port-connectivity.PNG](19-ssh-port-connectivity.PNG) | Windows PowerShell TCP 22 reachability |
| [20-ssh-authentication-and-login.PNG](20-ssh-authentication-and-login.PNG) | Initial password failure, subsequent successful SSH login and zero immediately available updates |
| [21-ssh-remote-administration.PNG](21-ssh-remote-administration.PNG) | Remote Linux administration and environment verification |

See [Milestone 3 documentation](../documentation/system-hardening-and-ssh.md) for the verified results. No evidence is claimed for unfinished security checks.

## Milestone 4: Network investigation and service discovery evidence

The six original captures below were cropped to the relevant terminal output and redacted using solid pixel masks. Lab IPv4 addresses, commands and observed service or connectivity results remain visible.

| File | Description |
|---|---|
| [22-network-tools-installation.PNG](22-network-tools-installation.PNG) | APT refresh and installation output; one package remains upgradable |
| [23-tool-verification-and-nmap-scan.PNG](23-tool-verification-and-nmap-scan.PNG) | Tool version/help outputs and default Nmap localhost scan |
| [24-service-version-detection.PNG](24-service-version-detection.PNG) | Targeted service version detection for SSH and CUPS |
| [25-listening-services.PNG](25-listening-services.PNG) | TCP/UDP sockets, address bindings and associated processes |
| [26-cross-platform-command-error.PNG](26-cross-platform-command-error.PNG) | Windows cmdlet not found in Ubuntu SSH shell |
| [27-remote-network-exposure.PNG](27-remote-network-exposure.PNG) | Correct Windows PowerShell tests: TCP 22 succeeds, TCP 631 fails with ICMP reachable |

See [Milestone 4 documentation](../documentation/network-investigation.md) for commands, verified results and limitations.

## Milestone 5: HTTP services, firewall testing and network traffic analysis

Selected original evidence below is cropped to the relevant output and redacted using opaque pixel masks. Usernames, hostnames, personal paths, unrelated browser bookmarks, MAC addresses and link-layer hex panes are concealed or excluded where applicable. Lab addresses and observed results are retained. The PCAP binary remains local and is not included in the public evidence.

| File | Description |
|---|---|
| [28-http-server-setup.PNG](28-http-server-setup.PNG) | Created dedicated lab directory, verified HTML and started the host-only Python HTTP server |
| [29-http-listener-and-firewall.PNG](29-http-listener-and-firewall.PNG) | Python listener on TCP 8000 and restricted UFW HTTP rule |
| [30-http-firewall-before-after.PNG](30-http-firewall-before-after.PNG) | Windows TCP 8000 failed before the exception and succeeded after |
| [31-http-browser-verification.PNG](31-http-browser-verification.PNG) | Browser access to the lab page; unrelated bookmarks concealed |
| [32-http-curl-headers.PNG](32-http-curl-headers.PNG) | cURL HEAD and GET responses, headers, body and disclosed server version |
| [33-tcpdump-http-plaintext.PNG](33-tcpdump-http-plaintext.PNG) | ASCII capture shows TCP flags, request, headers and cleartext HTML |
| [34-http-pcap-capture.PNG](34-http-pcap-capture.PNG) | Saved capture, 30 packets and zero kernel drops; read back and inspected TCP traffic |
| [35-http-pcap-scp-transfer.PNG](35-http-pcap-scp-transfer.PNG) | SCP transfer and Windows file listing confirm 3,597 bytes |
| [36-wireshark-http-transactions.PNG](36-wireshark-http-transactions.PNG) | HTTP filter shows all three requests and three responses |
| [37-wireshark-http-requests.PNG](37-wireshark-http-requests.PNG) | HTTP request filter: GET, HEAD and missing-file GET |
| [38-wireshark-http-responses.PNG](38-wireshark-http-responses.PNG) | HTTP response filter: two 200 responses and one 404 |
| [39-wireshark-http-200.PNG](39-wireshark-http-200.PNG) | Status-code filter isolates two successful responses |
| [40-wireshark-http-404.PNG](40-wireshark-http-404.PNG) | Status-code filter isolates the 404 response |
| [41-wireshark-tcp-reassembly.PNG](41-wireshark-tcp-reassembly.PNG) | Reassembly of two TCP segments; Ethernet identifiers and hex pane omitted |
| [42-wireshark-successful-stream.PNG](42-wireshark-successful-stream.PNG) | Follow TCP Stream 0, GET / and HTTP 200 response |
| [43-wireshark-failed-stream.PNG](43-wireshark-failed-stream.PNG) | Follow TCP Stream 2, GET /notfound.html and HTTP 404 response |
| [44-wireshark-protocol-hierarchy.PNG](44-wireshark-protocol-hierarchy.PNG) | HTTP-filtered protocol hierarchy |
| [45-wireshark-tcp-conversations.PNG](45-wireshark-tcp-conversations.PNG) | Three TCP conversations; ten total packets per stream, two matching HTTP filter each |
| [46-wireshark-ipv4-endpoints.PNG](46-wireshark-ipv4-endpoints.PNG) | Two IPv4 endpoints and 30 packets per endpoint; filter limit off |
| [47-http-server-stopped.PNG](47-http-server-stopped.PNG) | Server log and Keyboard interrupt received, exiting |
| [48-http-firewall-rule-removed.PNG](48-http-firewall-rule-removed.PNG) | Removed the temporary UFW HTTP exception |
| [49-ufw-final-status.PNG](49-ufw-final-status.PNG) | UFW remained active with restricted SSH rule and no HTTP exception |
| [50-final-listening-services.PNG](50-final-listening-services.PNG) | No TCP 8000 listener; SSH TCP 22 remains listening |
| [51-final-http-and-ssh-connectivity.PNG](51-final-http-and-ssh-connectivity.PNG) | TCP 8000 fails while TCP 22 remains reachable |

See [Milestone 5 documentation](../documentation/http-traffic-analysis.md) for commands, capture statistics, findings and cleanup verification.
