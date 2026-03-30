
---

## 3. Evidence

- **Process Name:** backup.sh  
- **PID:** 7421  
- **CPU Usage:** ~88.7%  
- **Execution Path:** Local directory (`./backup.sh`)  
- **Behavior:** High resource consumption  

---

## 4. Analysis

The identified process exhibits several suspicious characteristics:

- Excessive CPU utilization, which is abnormal for typical background tasks  
- Execution from a local directory (`./backup.sh`) rather than trusted system paths such as `/usr/bin` or `/usr/sbin`  
- No scheduled or authorized backup activity reported by the system administrator  

These indicators suggest that the process may be unauthorized or malicious.

Attackers commonly use deceptive filenames such as `backup.sh`, `update.sh`, or `system-helper` to disguise malicious scripts. This technique is known as **process masquerading**.

The behavior is also consistent with potential **cryptomining activity** or unauthorized script execution.

---

## 5. MITRE ATT&CK Mapping

- **T1036 — Masquerading**  
- **T1059 — Command and Scripting Interpreter**

---

## 6. Risk Assessment

If the process is malicious, it may lead to:

- Unauthorized execution of scripts  
- Resource exhaustion (e.g., cryptomining)  
- Persistence mechanisms on the system  
- Data exfiltration or system compromise  
- Degradation of system performance and availability  

---

## 7. Recommended Mitigations

- Investigate the origin and contents of the `backup.sh` script  
- Terminate the suspicious process (`kill 7421`)  
- Perform a full system malware scan  
- Review system logs for related suspicious activity  
- Restrict execution of unauthorized scripts  
- Implement process monitoring and alerting mechanisms  

---

## 8. Conclusion

The investigation identified a suspicious process (`backup.sh`) exhibiting abnormal behavior, including high CPU usage and execution from a non-standard directory. These indicators strongly suggest potential malicious activity. Immediate remediation actions are required to ensure system integrity and prevent further compromise.

---

## 9. Investigation Commands Used

	 ps aux --sort=-%cpu
	ps aux | grep backup.sh
	pwdx 7421
	kill 7421
