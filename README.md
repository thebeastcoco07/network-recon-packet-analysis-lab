# network-recon-packet-analysis-lab
This project demonstrates practical network reconnaissance, service enumeration, HTTP communication, and TCP packet analysis within my controlled cybersecurity lab.

LAB ENVIRONMENT
- Hypervisor: Oracle Virtual Box
- Client: Kali Linux - 10.0.2.6
- Server: Ubuntu - 10.0.2.4
- Web server port: TCP 8080

TOOLS USED
- Nmap
- tcpdump
- curl
- Python HTTP Server
- Linux networking utilities

METHODOLOGY
1. Discovered the target machine's IP Address.
2. Used TCP port scanning and service enumeration.
3.  Configured an HTTP server on Ubuntu.
4.  Generated HTTP requests from Kali Linux.
5.  Captured and analyzed network traffic using tcpdump.
6.  Identified TCP handshake flags, IP addresses, ports, sequence numbers, and acknowledgment numbers.

FINDINGS
- Successfully discovered an HTTP service on TCP port 8080
- Received an HTTP 200 OK
- Identified the client's ephemeral source port as 36490
- Distinguished the client and server based on packet direction.
- Identified the TCP three-way handshake.
- Examined TCP sequence numbers, acknowledgment numbers, and advertised window size.

SKILLS DEMONSTRATED
- Network reconnaissance
- Service enumeration
- Linux administration
- TCP/IP fundamentals
- Packet capture and analysis
- HTTP protocol analysis
- Technical troubleshooting

WHAT TO IMPROVE
- Compare HTTP and HTTPS traffic
- Analyze DNS traffic
- Implement firewall rules
- Investigate server logs
- Simulate and detect suspicious network activity.
