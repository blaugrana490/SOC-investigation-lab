# SOC Investigation Report: Network Reconnaissance Detection

## 1. Alert Summary

- **Alert Name:** Possible Network Reconnaissance  
- **Date:** March 14, 2026  
- **Source IP:** 192.168.1.45  
- **Target System:** 192.168.1.20  

---

## 2. Observed Activity

Logs indicate multiple connection attempts from a single source IP address (`192.168.1.45`) targeting multiple ports on the destination system.

### Targeted Ports:

- **21 (FTP)**  
- **22 (SSH)**  
- **80 (HTTP)**  
- **443 (HTTPS)**  
- **445 (SMB)**  
- **3306 (MySQL)**  

This activity occurred within a short time frame, suggesting automated scanning behavior.

---

## 3. Evidence

- **Source IP:** 192.168.1.45  
- **Target IP:** 192.168.1.20  
- **Behavior:** Multiple connection attempts across various ports  
- **Pattern:** Sequential probing of commonly used service ports  

---

## 4. Analysis

The observed activity is consistent with **network reconnaissance**, specifically a **port scanning attempt**.

An attacker is likely attempting to identify open ports and services running on the target system. This behavior is commonly associated with tools such as **Nmap**, which are used to map network services prior to exploitation.

The rapid probing of multiple ports indicates automated scanning rather than legitimate user activity.

---

## 5. MITRE ATT&CK Mapping

- **T1046 — Network Service Discovery**

This technique involves scanning systems to identify open ports and available services.

---

## 6. Risk Assessment

If reconnaissance is successful, the attacker may:

- Identify vulnerable services  
- Target exposed applications for exploitation  
- Gain unauthorized access to systems  
- Use discovered services for lateral movement  

The targeted ports include critical services such as SSH, SMB, and MySQL, which increases the risk of compromise.

---

## 7. Recommended Mitigations

- Monitor the source IP (`192.168.1.45`) for continued suspicious activity  
- Implement firewall rules to restrict unnecessary port access  
- Enable IDS/IPS to detect and alert on scanning behavior  
- Ensure all services are properly patched and updated  
- Limit exposure of critical services to trusted networks only  

---

## 8. Conclusion

The investigation confirms **network reconnaissance activity** originating from a single source IP. This behavior is consistent with a port scanning attempt aimed at identifying accessible services on the target system. Preventive measures should be implemented to reduce the risk of further exploitation.

---

## 9. Investigation Tools / Commands Used

	- ip a
	- nmap 127.0.0.1
	- nmap -sV 10.0.2.0/24
	- ss -tuln
	- ps aux
	- grep "Failed" server.log
