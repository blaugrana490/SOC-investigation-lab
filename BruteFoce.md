SOC Investigation Report: SSH Brute Force Attack Detection

1. Alert Information

* Alert: Multiple Failed Login Attempts Detected
* Date: March 14, 2026
* Source IP: 192.168.1.55
* Target System: 192.168.1.20
* Target Service: SSH

2. Observed Activity

* Mar 14 16:32:01 sshd[1241]: Failed password for admin from 192.168.1.55
* Mar 14 16:32:03 sshd[1243]: Failed password for admin from 192.168.1.55
* Mar 14 16:32:05 sshd[1245]: Failed password for admin from 192.168.1.55
* Mar 14 16:32:07 sshd[1248]: Failed password for admin from 192.168.1.55
* Mar 14 16:32:09 sshd[1251]: Failed password for admin from 192.168.1.55
* Mar 14 16:32:11 sshd[1253]: Failed password for admin from 192.168.1.55

3. Evidence

* Source IP: 192.168.1.55
* Target Account: admin
* Number of Failed Attempts: 6
* Time Interval: Attempts occurred within seconds of each other
* Pattern: Rapid, repeated authentication failures from a single source

4. Analysis
   The observed activity indicates a brute-force authentication attack targeting the SSH service.
   The rapid sequence of failed login attempts from a single IP address suggests the use of automated tools attempting multiple password combinations in quick succession.

This behavior is consistent with brute-force attack tools such as Hydra or Medusa, which are commonly used by attackers to gain unauthorized access to systems.

5. MITRE ATT&CK Mapping

* T1110 — Brute Force
* This technique involves repeated attempts to guess passwords and gain unauthorized access to accounts.

6. Potential Risk

* Unauthorized access to the system
* Compromise of administrative accounts
* Privilege escalation
* Deployment of malware or backdoors
* Data exfiltration
* Lateral movement across the network

7. Recommended Actions

* Block or temporarily blacklist the source IP address (192.168.1.55)
* Implement account lockout policies after repeated failed login attempts
* Enforce strong password policies
* Enable Multi-Factor Authentication (MFA) for SSH access
* Deploy intrusion detection systems (IDS) to monitor authentication activity
* Restrict SSH access to trusted networks or specific IP ranges

8. Conclusion
   The repeated failed login attempts from a single source IP clearly indicate a brute-force attack against the SSH service. Immediate mitigation actions, including blocking the offending IP and strengthening authentication controls, are recommended to prevent potential system compromise.

9. Investigation Commands Used

* grep "Failed password" /var/log/auth.log
* grep "sshd" /var/log/auth.log
* cat /var/log/auth.log
