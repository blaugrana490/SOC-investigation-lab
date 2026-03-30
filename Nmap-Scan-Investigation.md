Detecting Network Reconnaisance Using Wireshark

1. Objective
	- Analyze Network Reconaissance Using WireShark

2. Tools Used
	- Kali Linux
	- Nmap
	- WireShark

3. Attack simulation
	- A SYN scan was performed
	- nmap -sS scanme.nmap.org

4. Observed activity
	- Multiple TCP SYN packets detected
	- Traffic originating from local host (10.0.2.15)
	- Packets sent to multiple destination ports on the target
	- No full TCP handshake completed for most ports

5. Evidence
	Example Packet
	- Source IP: 10.0.2.15
	- Destination IP: 45.33.32.156
	- Protocol: TCP
	- Flags: SYN
	- Behavior: Repeated connection attempts across multiple ports

6. Analysis
	- The presence of numerous SYN packets targeting different ports in a short time frame indicates a port scanning attempt.
	- This behavior is consistent with Nmap SYN scan (-sS), where the attacker sends connection requests without completing the full TCP handshake.

7. MITRE ATT&CK Mapping
	- T1046 -- Network Service Discovery

8. Risk
	- Identification of open ports by attacker
	- Increased likelihood of targeted exploitation
	- Exposure of services running on the system

9. Recommended Actions
	- Monitor for repeated scanning behavior
	- Implement firewall rules to restrict suspicious traffic
	- Use IDS/IPS for detection
	- Log and alert on abnormal connection attempts
