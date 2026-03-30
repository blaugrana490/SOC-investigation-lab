# SOC Investigation Report: Outbound Network Connection Analysis

## 1. Objective

Investigate outbound network connections to determine whether the observed activity is suspicious or indicative of malicious behavior.

---

## 2. Tools Used

- Kali Linux  
- `ss` (socket statistics)  
- `ps` (process monitoring)  

---

## 3. Observed Activity

System monitoring revealed multiple outbound TCP connections originating from the local host.

- **Source IP:** 10.0.2.15  
- **Destination IPs:** Multiple external addresses  
- **Protocols:** TCP  
- **Ports:** 80 (HTTP), 443 (HTTPS)  

---

## 4. Evidence

- **Process Name:** x-www-browser (Firefox)  
- **Process ID (PID):** 145727  
- **Destination IP Examples:**  
  - 151.101.x.x  
  - 104.18.x.x  
- **Connection Type:** Outbound web traffic  

---

## 5. Analysis

The observed outbound connections were initiated by a legitimate web browser process (Firefox).

The presence of multiple destination IP addresses is expected behavior in modern web browsing. Websites often load content from multiple servers, including content delivery networks (CDNs), APIs, and third-party services.

The use of standard web ports (80 and 443) and the association with a known trusted process indicate that the activity is benign.

No indicators of malicious behavior, such as connections to suspicious ports, unknown processes, or abnormal traffic patterns, were identified.

---

## 6. Risk Assessment

- No immediate security risk identified  
- Activity is consistent with normal user behavior  
- No evidence of unauthorized or suspicious connections  

---

## 7. Conclusion

The investigation confirms that the outbound network activity is **legitimate and expected**.

All connections are associated with a trusted browser process and standard web traffic patterns. No further action is required at this time.

---

## 8. Investigation Commands Used
   ss -tunp
   ps aux

