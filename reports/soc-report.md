SOC Investigation Report: Multi-Stage Attack Analysis

1. Alert Information

* Alert: Suspicious Multi-Stage Activity Detected
* Date: March 14, 2026
* Affected System: Linux Workstation

---

2. Observed Activity

* Multiple TCP SYN packets detected, indicating port scanning activity
* Repeated failed login attempts observed in system logs
* High CPU usage process identified running on the system

---

3. Evidence

Network Evidence:

* Multiple SYN packets sent to different ports
* Behavior consistent with an Nmap SYN scan

Log Evidence:

* Repeated failed login attempts from IP: 192.168.1.10
* Target accounts: admin, root, test
* Total failed attempts: 8

Process Evidence:

* Process: `yes`
* CPU Usage: ~95%
* Indicates abnormal resource consumption

---

4. Analysis

The system shows clear indicators of a multi-stage attack:

* Stage 1 (Reconnaissance):
  Port scanning activity suggests the attacker is identifying open services on the system.

* Stage 2 (Initial Access Attempt):
  Multiple failed login attempts from a single IP indicate a brute-force attack targeting authentication services (likely SSH).

* Stage 3 (Post-Access / Suspicious Activity):
  The high CPU usage process (`yes`) suggests potential unauthorized command execution or misuse of system resources.

This sequence aligns with common attacker behavior progressing from reconnaissance to attempted access and system impact.

---

5. MITRE ATT&CK Mapping

* T1046 — Network Service Discovery (Port Scanning)
* T1110 — Brute Force (Authentication Attempts)
* T1059 — Command and Scripting Interpreter (Command Execution)

---

6. Potential Risk

* Unauthorized access to system accounts
* System resource exhaustion and performance degradation
* Potential persistence mechanisms
* Risk of further exploitation or lateral movement

---

7. Recommended Actions

* Block or blacklist the attacking IP address (192.168.1.10)
* Terminate suspicious processes (`kill -9 <PID>`) after validation
* Implement account lockout policies
* Enforce strong password policies and enable MFA
* Monitor network traffic for continued scanning activity
* Deploy or tune IDS/IPS for improved detection and alerting

---

8. Conclusion

The investigation confirms a multi-stage attack involving reconnaissance, brute-force authentication attempts, and suspicious process activity. Immediate mitigation is required to secure the system and prevent further compromise.
