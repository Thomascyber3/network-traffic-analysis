# Network Traffic Analysis & Threat Detection

**Author:** Thomas R. Taylor Jr.  
**Institution:** University of Maryland Global Campus (UMGC)  
**Courses:** CYOP 605 and CYOP 625  
**Completed:** September–November 2026  
**Environment:** Authorized academic cybersecurity laboratory

## Project Overview

This project demonstrates practical network security
investigation, packet analysis, threat identification,
and TCP/IP performance troubleshooting using Wireshark.

The investigations involved examining network capture
files for reconnaissance, potential command-and-control
communications, DNS-based data exfiltration, attempted
lateral movement, and TCP performance issues.

## Cybersecurity Skills Demonstrated

- Network security monitoring
- Network traffic and packet analysis
- TCP/IP protocol analysis
- Network reconnaissance detection
- Command-and-control (C2) traffic analysis
- DNS tunneling and exfiltration identification
- Lateral movement investigation
- TCP retransmission analysis
- TCP flow-control analysis
- Network performance troubleshooting
- Security event correlation
- False-positive reduction
- Technical reporting and evidence verification

## Tools and Technologies

| Tool or Technology | Application |
|---|---|
| Wireshark | Packet capture and network traffic analysis |
| Kali Linux | Cybersecurity laboratory environment |
| Windows Virtual Machine | Controlled network traffic generation |
| PCAP and PCAPNG | Network capture file formats |
| TCP/IP | Transport and network protocol analysis |
| DNS | Analysis of suspicious DNS queries |
| ICMP | Network connectivity and traffic analysis |
| SMB | Investigation of potential lateral movement |
| Wireshark Expert Information | TCP diagnostic analysis |
| TCP Stream Graphs | Network throughput evaluation |
| Snort 3 | Companion intrusion detection laboratory |

## Investigation 1: Network Reconnaissance

I examined a supplied reconnaissance packet capture
to identify suspicious TCP connection attempts across
multiple hosts and services.

### Identified Destination Ports

| Port | Service |
|---|---|
| 21 | FTP |
| 22 | SSH |
| 80 | HTTP |
| 139 | NetBIOS |
| 445 | SMB |
| 3389 | RDP |

### Findings

The captured SYN packets were distributed across
multiple destination hosts and ports.

The observed traffic was more consistent with network
reconnaissance and port scanning than an active
SYN flood denial-of-service attack.

## Investigation 2: Command-and-Control Analysis

I examined a supplied training capture for indicators
of potential command-and-control communication.

### Observed Indicators

- Repetitive outbound TCP communication
- Small, similarly sized packets
- Repeated communication over destination port 443
- Patterns consistent with potential automated beaconing

### Findings

The traffic exhibited characteristics associated with
potential C2 beaconing.

However, HTTPS communication and repetitive traffic
alone do not establish malicious activity.

Additional endpoint and network evidence would be
required to confirm a compromise.

## Investigation 3: DNS-Based Data Exfiltration

I examined suspicious DNS query patterns within
a supplied network traffic capture.

### Observed Indicators

- Repeated outbound DNS queries
- Changing encoded-looking alphanumeric subdomain labels
- Unusual external DNS destination
- Communication over UDP port 53

### Findings

The observed patterns were consistent with potential
DNS tunneling and data exfiltration.

The analysis demonstrated the importance of examining
query content, destination information, and network
behavior rather than classifying traffic solely by port.

## Investigation 4: Potential Lateral Movement

I investigated repeated connection attempts between
internal hosts over TCP port 445.

### Findings

The observed SMB-related traffic was consistent with
potential internal network probing or attempted
lateral movement.

The capture did not independently establish successful
authentication, unauthorized access, or compromise.

## Investigation 5: TCP Connection Verification

I used Wireshark to examine the TCP three-way
handshake and verify connection establishment.

| Packet | TCP Flag | Advertised Window |
|---|---|---:|
| 1 | SYN | 8,760 bytes |
| 2 | SYN-ACK | 5,840 bytes |
| 3 | ACK | 9,660 bytes |

The analysis confirmed successful TCP connection
establishment.

## Investigation 6: TCP Window Scaling

I examined the TCP options contained in the
initial SYN packet.

### Documented Findings

- Initial advertised window: 8,760 bytes
- Maximum Segment Size (MSS): 1,460 bytes
- Selective Acknowledgment (SACK): Permitted
- TCP Window Scale option: Not present

TCP window scaling was not negotiated during
the analyzed connection.

## Investigation 7: TCP Retransmission Analysis

I used Wireshark display filtering and Expert
Information to investigate retransmission behavior.

Display filter:

    tcp.analysis.retransmission

### Documented Results

| Measurement | Result |
|---|---|
| Unique suspected retransmitted packets | 1 |
| Packet number | 36 |
| TCP payload size | 1,430 bytes |
| Diagnostic classification | Suspected retransmission |
| Additional classification | Suspected spurious retransmission |

Both diagnostic classifications referred to the same
packet, rather than two separate retransmission events.

The packet belonged to a different TCP conversation
from the primary connection under investigation.

## Investigation 8: Network Throughput Analysis

I examined TCP stream graphs to evaluate network
performance and data transmission behavior.

### Results

- Throughput fluctuated during active transmission.
- Throughput declined to zero after approximately
  five to six seconds.
- The available capture did not conclusively establish
  congestion, packet loss, or window-size limitations
  as the cause of the observed behavior.
- Completion of the data transfer remained a
  possible explanation.

## Security Event Correlation

To improve detection accuracy, I proposed
sequence-based correlation of related security events.

Example:

1. Network reconnaissance activity
2. Subsequent authentication attempts
3. Suspicious internal SMB access
4. Potential outbound data exfiltration

Correlating multiple related events can improve
investigation confidence and reduce false positives.

This correlation strategy was proposed as part of the
laboratory analysis, not deployed in a production SOC.

## Professional Applications

This project demonstrates skills relevant to:

- Cybersecurity Analyst
- Security Operations Center (SOC) Analyst
- Network Security Analyst
- Threat Detection Analyst
- Incident Response Analyst
- Cyber Threat Intelligence Analyst
- Information Assurance Analyst
- Network Forensics Analyst

## Conclusion

These investigations demonstrated my ability to
analyze network traffic, identify suspicious patterns,
verify TCP communication, investigate potential
security threats, and communicate technical findings
with appropriate evidentiary limitations.

## References

- [Wireshark User's Guide](https://www.wireshark.org/docs/wsug_html_chunked/)
- [Wireshark TCP Display Filter Reference](https://www.wireshark.org/docs/dfref/t/tcp.html)
- [RFC 9293 - Transmission Control Protocol](https://www.rfc-editor.org/rfc/rfc9293.html)
- [RFC 7323 - TCP Extensions for High Performance](https://www.rfc-editor.org/rfc/rfc7323.html)

## Professional Portfolio

[View my cybersecurity portfolio website](https://thomascyber3.github.io)

---

All investigations were conducted within authorized
academic laboratory environments. Findings are based
on supplied training captures and controlled exercises.
Original packet capture files are not distributed
through this repository.


---

## Supporting Laboratory Evidence

The following screenshots document hands-on network
traffic investigations completed during my UMGC
graduate cybersecurity coursework.

### 1. Network Reconnaissance Detection

Examined TCP SYN packets and identified multiple
destination ports associated with reconnaissance
and port scanning activity.

![Network Reconnaissance](wireshark-reconnaissance.png)

### 2. Potential Command-and-Control Communication

Examined repetitive outbound TCP communication
and similarly sized packets consistent with
potential automated C2 communication.

![Command and Control Analysis](wireshark-c2-traffic.png)

### 3. Potential DNS-Based Data Exfiltration

Identified repeated DNS queries containing changing
encoded-looking alphanumeric subdomain labels,
consistent with potential DNS tunneling activity.

![DNS Exfiltration Analysis](wireshark-dns-exfiltration.png)

### 4. Potential Lateral Movement

Investigated repeated TCP connection attempts
over port 445 between internal laboratory hosts.

![Lateral Movement Analysis](wireshark-lateral-movement.png)

### 5. TCP Three-Way Handshake

Verified successful TCP connection establishment
through SYN, SYN-ACK, and ACK packets.

![TCP Three-Way Handshake](wireshark-tcp-handshake.png)

### 6. TCP Window Scaling Analysis

Examined the initial TCP SYN packet, advertised
receive window, MSS, and SACK capability.

The initial advertised receive window was
8,760 bytes, and window scaling was not negotiated.

![TCP Window Scaling](wireshark-window-scaling.png)

### 7. TCP Retransmission Investigation

Used Wireshark Expert Information to identify
two diagnostic classifications associated with
the same suspected retransmitted packet.

![TCP Retransmission Analysis](wireshark-retransmission.png)

### 8. Network Throughput Analysis

Evaluated TCP throughput fluctuations and the
decline in observed throughput to zero after
approximately five to six seconds.

![Network Throughput Analysis](wireshark-throughput.png)

---

These original screenshots demonstrate practical
packet inspection, threat investigation, protocol
verification, and network performance analysis.

All investigations were conducted in authorized
academic laboratory environments. Suspected threat
indicators do not independently establish successful
compromise or malicious ownership of an IP address.
