# SOC Investigation Report: SSH Account Compromise

## 1. Alert Summary

- **Alert Name:** Suspicious Authentication Activity  
- **Date:** March 14, 2026  
- **Source IP:** 192.168.1.88  
- **Target System:** 192.168.1.20  
- **Target Service:** SSH  
- **Compromised Account:** admin  

---

## 2. Observed Activity

Authentication logs indicate multiple failed login attempts targeting the `admin` account from a single source IP address, followed by a successful login within a short time frame.

### Sample Log Entries:


Authentication logs show multiple failed login attempts targeting the admin account from the same source IP address within a short time interval. Shortly after several failed attempts, a successful login occurred.

Example log entries:

Mar 14 17:02:11 sshd[2101]: Failed password for admin from 192.168.1.88
Mar 14 17:02:13 sshd[2104]: Failed password for admin from 192.168.1.88
Mar 14 17:02:15 sshd[2107]: Failed password for admin from 192.168.1.88
Mar 14 17:02:17 sshd[2110]: Failed password for admin from 192.168.1.88
Mar 14 17:02:20 sshd[2113]: Accepted password for admin from 192.168.1.88

The pattern indicates repeated password attempts followed by successful authentication.


---

## 3. Evidence

- **Source IP:** 192.168.1.88  
- **Target Account:** admin  
- **Failed Attempts:** Multiple attempts within seconds  
- **Successful Login:** Confirmed  
- **Pattern:** Repeated authentication failures followed by successful access  

---

## 4. Analysis

The observed behavior strongly indicates a **successful brute-force attack** against the SSH service.

The attacker conducted multiple rapid password attempts until valid credentials were discovered. The subsequent successful authentication confirms that the attacker gained unauthorized access to the system.

This represents a **confirmed account compromise**, significantly increasing the severity of the incident.

---

## 5. MITRE ATT&CK Mapping

- **T1110 — Brute Force**  
- **T1078 — Valid Accounts**

This attack involves both credential guessing and the use of valid credentials to gain unauthorized access.

---

## 6. Risk Assessment

The compromise of an administrative account introduces critical security risks, including:

- Full unauthorized access to system resources  
- Execution of malicious commands  
- Installation of persistence mechanisms or malware  
- Data exfiltration or manipulation  
- Lateral movement to other systems within the network  

---

## 7. Recommended Mitigations

Immediate actions should be taken:

- Disable or lock the compromised account (`admin`)  
- Terminate all active SSH sessions associated with the attacker  
- Block the attacking source IP address (`192.168.1.88`)  
- Reset compromised credentials and enforce strong password policies  
- Enable Multi-Factor Authentication (MFA) for privileged accounts  
- Conduct a full system audit to identify further malicious activity  
- Monitor logs for persistence or additional compromise attempts  

---

## 8. Conclusion

This investigation confirms a **successful SSH account compromise** following a brute-force attack. Immediate containment and remediation actions are required to secure the system and prevent further exploitation.

---

## 9. Investigation Commands Used

grep "Failed password" /var/log/auth.log
grep "Accepted password" /var/log/auth.log
cat /var/log/auth.log
