# Milestone 5: HTTP Services, Firewall Testing and Network Traffic Analysis

**Status:** Completed for the practical exercises documented below. The overall Cybersecurity Home Lab remains in progress.

## Objective and environment

Deploy a temporary HTTP service on the owned Ubuntu VM, exercise a restricted inbound firewall rule, analyze the resulting network traffic, and restore the prior service exposure. All traffic generation and inspection was confined to the Windows host and Ubuntu guest on the dedicated VirtualBox host-only network.

| Component | Configuration |
|---|---|
| Windows host | `192.168.56.1/24` (Ethernet 4) |
| Ubuntu VM | `192.168.56.101/24` |
| Guest host-only interface | `enp0s8` |
| Python | 3.14.4 |
| HTTP server | SimpleHTTP/0.6 (Python standard-library server) |
| Temporary HTTP port | TCP 8000 |
| Existing SSH port | TCP 22 |

See [network architecture](../diagrams/network-topology.md), [Milestone 2](network-configuration.md), [Milestone 3](system-hardening-and-ssh.md) and [Milestone 4](network-investigation.md) for previously documented connectivity, firewall policies and tool installation.

## 1. Temporary HTTP service

Created a simple HTML page and moved it into a dedicated directory. The Python server was launched without administrative elevation and bound specifically to the guest's host-only IPv4 address, rather than a wildcard address.

Commands used in Ubuntu:

```bash
python3 --version
echo '<h1>Cybersecurity Home Lab</h1><p>HTTP Traffic Analysis Exercise</p>' > index.html
cat index.html
mkdir -p ~/cyberlab/http-lab
mv ~/index.html ~/cyberlab/http-lab/
cd ~/cyberlab/http-lab
pwd
ls -l
python3 -m http.server 8000 --bind 192.168.56.101
```

In a separate SSH session, inspected listening TCP sockets and processes:

```bash
sudo ss -tlnp
sudo ufw status verbose
```

Observed `python3` listening on `192.168.56.101:8000`, with the existing SSH listeners still present. Binding the server to the lab interface and serving a dedicated directory limited its exposure; this demonstration server was not intended for production use.

**Evidence:** [Server setup](../screenshots/28-http-server-setup.PNG) · [TCP listener and firewall configuration](../screenshots/29-http-listener-and-firewall.PNG).

## 2. Default-deny firewall testing and least privilege

UFW was active with default-deny incoming and default-allow outgoing policies. The Windows test initially returned `TcpTestSucceeded: False` although the Python process was listening and the guest responded to ICMP. Added a temporary inbound allow rule scoped to the lab interface, Windows source IP, Ubuntu destination IP, protocol and port.

```bash
sudo ufw allow in on enp0s8 from 192.168.56.1 to 192.168.56.101 port 8000 proto tcp
sudo ufw status verbose
```

From Windows PowerShell, ran the same test before and after the rule:

```powershell
Test-NetConnection 192.168.56.101 -Port 8000
```

| Test | Observed TCP result |
|---|---|
| Server listening, before HTTP allow rule | False |
| Server listening, after restricted HTTP allow rule | True |

Opened `http://192.168.56.101:8000/` in a Windows browser and verified the lab page. The contrasting results demonstrate default-deny behavior on the tested host-only path and the effect of the scoped exception. No separate unauthorized-source rejection test was conducted.

**Evidence:** [Restricted rule](../screenshots/29-http-listener-and-firewall.PNG) · [Before/after TCP test](../screenshots/30-http-firewall-before-after.PNG) · [Browser access](../screenshots/31-http-browser-verification.PNG).

## 3. HTTP requests and responses

From Windows PowerShell:

```powershell
curl.exe -I http://192.168.56.101:8000/
curl.exe -v http://192.168.56.101:8000/
curl.exe http://192.168.56.101:8000/notfound.html
```

The HEAD request returned headers; the verbose GET displayed the request, response and HTML body. The intentionally nonexistent path returned a 404 error response, not a failed TCP connection.

| Observation | Result |
|---|---|
| Request protocol | HTTP/1.1 |
| Response protocol | HTTP/1.0 |
| Successful page | 200 OK, `Content-type: text/html`, `Content-Length: 69` |
| Missing file | 404 File not found |
| Server header | `SimpleHTTP/0.6 Python/3.14.4` |

The server header discloses the software and runtime versions. This is an information-disclosure observation, not evidence of an exploitable vulnerability. The 404 response is an intentional application-layer test. Browser requests outside the selected PCAP, such as a missing favicon, are not included in the capture's statistics.

**Evidence:** [cURL headers and body](../screenshots/32-http-curl-headers.PNG) · [Successful HTTP stream](../screenshots/42-wireshark-successful-stream.PNG) · [Failed HTTP stream](../screenshots/43-wireshark-failed-stream.PNG).

## 4. TCP and cleartext packet analysis

Captured only the lab HTTP traffic on `enp0s8`; `-nn` avoids address and port name resolution, and `-A` prints packet contents in ASCII. Capture privileges were used for tcpdump, not for the HTTP server.

```bash
sudo tcpdump -i enp0s8 -nn tcp port 8000
sudo tcpdump -i enp0s8 -nn -A -s 0 tcp port 8000
```

Observed the TCP SYN, SYN-ACK and ACK connection establishment, data transfer and acknowledgments, followed by FIN/ACK termination. The ASCII capture exposed `GET / HTTP/1.1`, the Host and User-Agent headers, HTTP response status, server header, and the HTML response body in readable form. This demonstrates that plaintext HTTP does not provide confidentiality; production services should use appropriately configured HTTPS rather than this temporary test server.

**Evidence:** [ASCII packet capture](../screenshots/33-tcpdump-http-plaintext.PNG).

## 5. Capture creation and secure evidence transfer

```bash
mkdir -p ~/cyberlab/captures
sudo tcpdump -i enp0s8 -nn -s 0 -w ~/cyberlab/captures/http_traffic.pcap tcp port 8000
# Stop capture with Ctrl+C after generating the three HTTP requests.
ls -lh ~/cyberlab/captures/
sudo tcpdump -nn -r ~/cyberlab/captures/http_traffic.pcap
```

The recording reported 30 captured packets, 30 received by the filter, and zero dropped by the kernel. Reading the saved file verified it could be parsed by tcpdump.

Transferred the capture from Ubuntu to Windows over the existing SSH service using SCP. Personal account names in the following command are placeholders.

```powershell
New-Item -ItemType Directory -Force -Path "D:\CyberLab\Captures"
scp <lab-user>@192.168.56.101:/home/<lab-user>/cyberlab/captures/http_traffic.pcap "D:\CyberLab\Captures"
Get-ChildItem "D:\CyberLab\Captures"
```

SCP reported a completed transfer of 3,597 bytes; the Windows file listing confirmed that length. SCP protects the transfer using SSH encryption. No independent cryptographic checksum comparison was performed or claimed.

**Evidence:** [Capture creation and readback](../screenshots/34-http-pcap-capture.PNG) · [SCP and file size](../screenshots/35-http-pcap-scp-transfer.PNG).

## 6. Wireshark analysis

Installed Wireshark and Npcap on Windows and opened the transferred capture. Wireshark display filters isolated the relevant transactions without modifying the underlying recording.

| Display filter | Purpose / observed result |
|---|---|
| `http` | Six HTTP-decoded packets: three requests and three responses |
| `http.request` | Three requests |
| `http.response` | Three responses |
| `http.response.code == 200` | Two successful responses |
| `http.response.code == 404` | One missing-file response |
| `tcp.stream eq 0` | Follow the successful GET transaction |
| `tcp.stream eq 2` | Follow the failed GET transaction |

| Stream | Request | Response |
|---|---|---|
| 0 | GET / | HTTP 200 OK |
| 1 | HEAD / | HTTP 200 OK |
| 2 | GET /notfound.html | HTTP 404 File not found |

Used Follow TCP Stream to reconstruct the request/response content. Examined TCP reassembly; one example reconstructed 254 bytes from two segments (185 and 69 bytes). The protocol hierarchy for the HTTP-filtered view showed Ethernet, IPv4, TCP and HTTP; it describes the six displayed packets, not the entirety of the unfiltered capture. The TCP Conversations view displayed three streams, each with ten total packets and two packets matching the HTTP filter. The unfiltered IPv4 Endpoints view showed both lab addresses.

**Evidence:** [All HTTP transactions](../screenshots/36-wireshark-http-transactions.PNG) · [Requests](../screenshots/37-wireshark-http-requests.PNG) · [Responses](../screenshots/38-wireshark-http-responses.PNG) · [200](../screenshots/39-wireshark-http-200.PNG) · [404](../screenshots/40-wireshark-http-404.PNG) · [TCP reassembly](../screenshots/41-wireshark-tcp-reassembly.PNG) · [Successful stream](../screenshots/42-wireshark-successful-stream.PNG) · [Failed stream](../screenshots/43-wireshark-failed-stream.PNG) · [Protocol hierarchy](../screenshots/44-wireshark-protocol-hierarchy.PNG) · [TCP conversations](../screenshots/45-wireshark-tcp-conversations.PNG) · [IPv4 endpoints](../screenshots/46-wireshark-ipv4-endpoints.PNG).

### Capture statistics

| Metric | Verified/reported value |
|---|---:|
| Filename | `http_traffic.pcap` |
| File size | 3,597 bytes |
| Total packets | 30 |
| Kernel packet drops | 0 |
| TCP conversations | 3 |
| IPv4 endpoints | 2 |
| Capture duration | Approximately 18.27 seconds |
| HTTP requests | 3 |
| HTTP responses | 3 |
| HTTP 200 responses | 2 |
| HTTP 404 responses | 1 |

Statistics are based on the original lab screenshots and the learner's verified results. The binary PCAP is retained locally and was not provided for independent reanalysis or uploaded to the public repository. Packet counts refer to this specific recording, not all browser or command-line requests during the exercise.

## 7. Cleanup and final verification

Stopped the temporary Python server with Ctrl+C, then removed its temporary firewall exception.

```bash
sudo ufw delete allow in on enp0s8 from 192.168.56.1 to 192.168.56.101 port 8000 proto tcp
sudo ufw status verbose
sudo ss -tlnp
```

From the Windows host:

```powershell
Test-NetConnection 192.168.56.101 -Port 8000
Test-NetConnection 192.168.56.101 -Port 22
```

| Verification | Final result |
|---|---|
| Python HTTP server | Stopped; keyboard interrupt confirmed |
| Temporary HTTP UFW rule | Deleted |
| UFW status | Active, default-deny incoming; existing restricted SSH allow rule retained |
| TCP 8000 local listener | Absent |
| TCP 8000 from Windows | False |
| TCP 22 from Windows | True |

The final state restores the earlier lab configuration: the HTTP service is no longer listening, the firewall exception is gone, and authorized SSH connectivity remains available. Since both the listener and rule were removed, the final failed TCP probe alone does not distinguish which control caused the failure.

**Evidence:** [Server stopped](../screenshots/47-http-server-stopped.PNG) · [Rule removed](../screenshots/48-http-firewall-rule-removed.PNG) · [Final UFW status](../screenshots/49-ufw-final-status.PNG) · [Final listening sockets](../screenshots/50-final-listening-services.PNG) · [Final port tests](../screenshots/51-final-http-and-ssh-connectivity.PNG).

## 8. Security findings and skills demonstrated

| Finding | Security principle / outcome |
|---|---|
| Initial HTTP access blocked | Default-deny inbound policy on the tested path |
| Explicit lab-only HTTP exception | Least privilege: source, destination, interface, port and protocol scoped |
| Non-root server with host-only binding | Reduced service privilege and listening scope |
| HTTP headers and content visible | Unencrypted HTTP lacks transport confidentiality |
| Server and runtime versions disclosed | Minimize unnecessary software information disclosure |
| PCAP transferred using SCP | Encrypted evidence transport |
| Temporary service and exception removed | Minimize attack surface and restore the baseline access policy |

Practised HTTP service configuration, Linux socket inspection, UFW rules, Windows TCP testing, HTTP protocol interpretation, TCP flags and reassembly, tcpdump, PCAP handling, SCP, Wireshark display filters and statistics, and security-conscious cleanup.

## 9. Evidence and remaining work

Original screenshots were selected, cropped to relevant output and redacted with opaque pixel masks where needed. Personal account names, guest hostnames, user-specific paths, MAC addresses, raw link-layer hex panes and unrelated browser bookmarks were excluded or concealed. Lab IPs, relevant commands and measured results are preserved. See the [screenshot inventory](../screenshots/README.md).

- [x] Configure and verify the temporary HTTP service.
- [x] Test default-deny UFW behavior and restricted access from Windows.
- [x] Analyze HTTP transactions and capture TCP traffic.
- [x] Save, read, transfer and analyze a PCAP; inspect TCP streams and statistics.
- [x] Remove temporary service exposure and verify SSH still works.
- [ ] Investigate security logs.
- [ ] Create a baseline VM snapshot.

Additional outstanding checks remain tracked in the [project README](../README.md), including SSH key authentication, independent fingerprint verification, unauthorized-source and broader isolation testing, post-upgrade restart requirement verification, and practical DNS/Netcat exercises. No unperformed security checks are represented as completed.
