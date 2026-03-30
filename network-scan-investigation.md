SOC Investigation Report: Network Reconaissance Detection

1. Alert Information
	Alert: Possible Network Reconnaissance
	Date: March 14, 2026
	Source IP: 192.168.1.45	Target IP: 192.168.1.20

2. Observed Activity 
	Logs show multiple connection attempts from
	192.168.1.45 to several ports on 192.168.1.20.

	Ports targeted:
	21 (FTP)
	22 (SSH)	
	80 (HTTP)
	443 (HTTPS)
	445 (SMB)
	3306 (MySQL)

3. Analysis
	This suspicious patterns suggests a network reconaissance activity.
	An adversary is trying to identify open services on a target machine.
	This behaviour is consistent with a port scan typically perofrmed with Nmap or other similar tools.

4. Potential Risk
	An adversary is actively monitoring several targeted ports that are commonly associated with sensitive services like:
	port 21, File Transfer Protocol
	port 22, Remote adminstration
	port 445, WIndows files sharing
	port 3306, MySQL which is used for databse access
	port 80, HTTP (Web access)
	port 443, HTTPS(Secure web server)

5. Recommended Actions
	- Monitor the source IP for additoinal suspicious activity
	- Implement fire wall rules and other preventive technical controls
	- Emplement IDS systems
	- Verify that services are patched and updated to the latest security modules and equipments.

6. Investigation Tools / Commands used
	- ip a
	- nmap 127.0.0.1
	- nmap -sV 10.0.2.0/24
	- ss -tuln
	- ps aux
	- grep "Failed" server.log
