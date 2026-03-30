# SOC Investigation Report: SSH Brute Force Attack

## 1. Alert Summary

- **Alert Name:** Multiple Failed Login Attempts Detected  
- **Date:** March 14, 2026  
- **Source IP:** 192.168.1.55  
- **Target System:** 192.168.1.20  
- **Target Service:** SSH  

---

## 2. Observed Activity

Authentication logs show repeated failed login attempts targeting the `admin` account from a single source IP address within a short time frame.

### Sample Log Entries:


* Mar 14 16:32:01 sshd[1241]: Failed password for admin from 192.168.1.55
* Mar 14 16:32:03 sshd[1243]: Failed password for admin from 192.168.1.55
* Mar 14 16:32:05 sshd[1245]: Failed password for admin from 192.168.1.55
* Mar 14 16:32:07 sshd[1248]: Failed password for admin from 192.168.1.55
* Mar 14 16:32:09 sshd[1251]: Failed password for admin from 192.168.1.55
* Mar 14 16:32:11 sshd[1253]: Failed password for admin from 192.168.1.55

---

## 3. Evidence

- **Source IP:** 192.168.1.55  
- **Target Account:** admin  
- **Failed Attempts:** 6  
- **Time Interval:** Attempts occurred within seconds  
- **Pattern:** Rapid, repeated authentication failures from a single source  

---

## 4. Analysis

The observed activity is indicative of a **brute-force attack** targeting the SSH service.

The high frequency of failed login attempts within a short time window suggests the use of automated tools attempting multiple password combinations. This behavior is commonly associated with brute-force frameworks such as **Hydra** or **Medusa**.

The attack pattern demonstrates a clear attempt to gain unauthorized access to the system by systematically guessing credentials.

---

## 5. MITRE ATT&CK Mapping

- **T1110 — Brute Force**

This technique involves repeated authentication attempts to compromise valid accounts.

---

## 6. Risk Assessment

If successful, this attack could lead to:

- Unauthorized system access  
- Compromise of privileged accounts  
- Privilege escalation  
- Installation of malware or persistence mechanisms  
- Data exfiltration  
- Lateral movement within the network  

---

## 7. Recommended Mitigations

- Block or blacklist the source IP address (`192.168.1.55`)  
- Implement account lockout policies after multiple failed attempts  
- Enforce strong password policies  
- Enable Multi-Factor Authentication (MFA) for SSH access  
- Restrict SSH access to trusted IP ranges  
- Deploy IDS/IPS solutions to detect abnormal authentication behavior  

---

## 8. Conclusion

The investigation confirms a **brute-force attack** against the SSH service originating from a single source IP. Immediate defensive actions are required to prevent unauthorized access and reduce the risk of system compromise.

---

## 9. Investigation Commands Used
* grep "Failed password" /var/log/auth.log
* grep "sshd" /var/log/auth.log
* cat /var/log/auth.log
