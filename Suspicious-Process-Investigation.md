SOC Investigation Report: Suspicious Process Investigation

1. Alert Informations
	- Alert: High CPU Usage Detected
	- Date: March 14, 2026
	- Affected System: Linux Workstation
	- Suspicious Process: backup.sh
	- Process ID (PID): 7421

2. Observed Activity
	- System monitoring tools detected unusually high CPU utiliazation on the host machine.
	- Upon inspection of running processes, a script named backup.sh was found consuming a large percentage of system resouces.
	- USER   PID   %CPU   %MEM   COMMAND
	- kali   7421  88.7   35.2   ./backup.sh

3. Analysis
	- The process is consuming an unusually high percentage of CPU resources
	- The script is executed from the current directory (./backup.sh) rather than from trusted system directries such as /usr/bin or /usr/sbin
	- The system adminstrator reported that no backup tasks were scheduled or expected to be running on the sytem
	These indicators suggest that the process may be unauthorized or potentially malicious. 
	Attackers sometimes disguise malware using legitimate-looking filenames such as backup.sh, update.sh, or system-helper to avoid detection. 
	This tactic is commonly referred to as process masquerading

4. Potential Risk
	If the process is malicious, it could represent several security threats, includding:
	- Unauthorized scripts executing on the system
	- Cryptomining malware consuming system resources
	- Presistence mechanisms used by attackers
	- Potential data exfiltriation or further system compromise
	- High resource consumption may also impact system performance and availability

5. Recommended actions
	- Investigate the file location and origin of the backup.sh script.
	- Terminate the suspicious process to prevent further system impact.
	- Perform a full system scan to detect potential malware
	- Verify system logs for additional suspicious activity
	- Restrict execution of unauthorized scripts and enforce proper monitoring of system processes

6. Investigation COmmands Used
	 ps aux --sort=-%cpu
	ps aux | grep backup.sh
	pwdx 7421
	kill 7421
