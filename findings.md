# Security Findings and Network Analysis

## Lab Environment

COMPONENT - CONFIGURATION
hypervisor - Oracle VirtualBox
Client - Kali Linux
Client IP - 10.0.2.6
Server - Ubuntu
Server IP - 10.0.2.4
Service - HTTP
Destination Port - 8080

## Finding 01: Unintended Directory Exposure

Estimated severity: High if exposed to untrusted users

Status: Remediated and retested

 **Description**

The Python HTTP server was initially launched from the Ubuntu user's home directory. During HTTP testing, the server returned a directory listing containing potentially sensitive file and directory names.

 **Potential Impact**

An improperly configured web server could expose:

- SSH-related files
- Shell history
- User configuration files
- Personal documents

Actual disclosure of credentials or private file contents was not established during this lab.

**Remediation**

The original HTTP server was stopped. A dedicated directory containing only a harmless test webpage was created, and the HTTP server was restarted from that directory.

**Verification**

A subsequent HTTP request returned the intended test webpage rather than the user's home directory listing.

## Finding 02: Unencrypted HTTP Communication

**Status:** Observed

### Description

Network traffic captured using tcpdump contained readable HTTP requests and responses.

### Potential Impact

An attacker with access to network traffic could potentially inspect sensitive information transmitted over unencrypted HTTP connections.

### Recommended Remediation

Implement HTTPS using TLS encryption for services transmitting sensitive information.

## TCP Packet Analysis

The TCP three-way handshake was identified through captured network traffic.

Packet 1 from Kali to Ubuntu: SYN
Packet 2 from Ubuntu to Kali: SYN-ACK
Packet 3 from Kali to Ubuntu ACK

## Observed Connection Details

- Source IP: 10.0.2.6
- Destination IP: 10.0.2.4
- Client ephemeral port: 36490
- Server port: 8080
- HTTP request method: GET
- HTTP protocol version: HTTP/1.1
- HTTP response: 200 OK
- Content type: text/html

A subsequent packet capture recorded 12 packets with zero packets dropped by the kernel.

## Troubleshooting

During the investigation, the VirtualBox gateway was initially mistaken for the target machine. This was resolved by verifying Ubuntu's assigned IP address.

A port-binding conflict also occurred when attempting to start a second HTTP server on port 8080. Stopping the original server resolved the conflict.

## Conclusion

This lab demonstrated network reconnaissance, service enumeration, TCP packet analysis, HTTP communication, vulnerability identification, remediation, and technical troubleshooting.

All testing was conducted in an authorized, personally controlled virtual environment.
