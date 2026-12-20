Lab Commands and Explanations

1. Network Discovery

-ip -br addr
Displays network interfaces and their assigned IP addresses in a concise format.

-ip route
Displays the routing table and connected networks.

2. Port Scanning and Service Enumeration
-sudo nmap -sn -n -T4 10.0.2.0/24
Discovers active hosts on the local subnet without performing a port scan.

-sudo nmap -p 1-65535 -n -T4 10.0.2.4
Scans all 65,535 TCP ports on the Ubuntu target.

-sudo nmap -sV -p 8080 10.0.2.4
Identifies the service and software version running on port 8080.

3. Server Configuration

-sudo ss -tulnp
Displays listening TCP and UDP sockets and their associated processes.

-python3 -m http.server 8080
Starts a Python HTTP server on TCP port 8080.

4. HTTP Communication

-curl -v http://10.0.2.4:8080
Sends an HTTP request and displays detailed connection information, request headers, response headers, and response content.

5. Packet Analysis

-sudo tcpdump -i any -nn -A 'tcp port 8080'
Captures HTTP traffic and displays packet contents in ASCII.

-sudo tcpdump -i any -nn -w ~/lab-capture.pcap 'tcp port 8080'
Saves captured network traffic to a PCAP file.

-tcpdump -nn -A -r ~/lab-capture.pcap
Reads and inspects the saved packet capture.

6. Vulnerability Remediation

-mkdir -p ~/cyber-lab
Creates a dedicated web server directory.

-cd ~/cyber-lab
Changes the current working directory.

-echo "Cybersecurity Lab - Test Web Server" > index.html
Creates a harmless test webpage.

-python3 -m http.server 8080
Restarts the HTTP server from the dedicated directory, preventing unintended exposure of the home directory.

Authorization

All commands were used or explored within a personally controlled virtual cybersecurity lab.
