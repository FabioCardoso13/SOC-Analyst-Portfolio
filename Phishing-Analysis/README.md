# SOC Simulation Report: Phishing \& Incident Response

Platform: TryHackMe | Scenario: Introduction to Phishing | Tool: Splunk SIEM

## 1\. Executive Summary

This report details the investigation and containment of multiple security alerts within a simulated corporate environment. Using Splunk with Splunk Query Language (SPL) for log analysis and correlation, I successfully identified active phishing campaigns targeting internal users. The operation resulted in the successful prevention of a security breach. While the primary threats were neutralized, post-incident metrics indicated a need to optimize the Mean Time to Resolution (MTTR) for future investigations.

## 2\. Incident Investigation Log

The simulation presented a series of alerts requiring triage, analysis, and remediation. Below is the breakdown of the analyzed events.

### Incident A: Successful Phishing \& Potential Compromise (Alert ID 8817)

**Severity:** High (True Positive)
**Time of Activity:** 12/8/25 2:20:25 AM
**Affected Entities:** Charlotte Allen (c.allen@thetrydaily.thm), Workstation win-3463 (IP: 10.20.2.25).

**Analysis:**

* **Initial Vector:** The user received an email from noreply@m1crosoftsupport.co. This sender address is a clear example of typosquatting (mimicking Microsoft).
* **Payload:** The email claimed an "unusual sign-in attempt" and urged the user to visit https://m1crosoftsupport.co/login (hosted at IP 45.148.10.131), which was flagged as malicious by threat intelligence.
* **Impact Assessment:** Log analysis confirmed that Charlotte Allen clicked the link. Crucially, firewall logs indicated that traffic was allowed to the malicious destination.
* **Conclusion:** This was a successful credential harvesting or malware delivery attempt.

**Remediation \& Response:**

* Escalated the alert immediately due to the confirmed firewall access.
* Recommended isolating machine win-3463 from the network to prevent lateral movement.
* Added the malicious domain/IP to the firewall blacklist and scheduled user phishing training.

### Incident B: Blocked Phishing Attempt (Alert ID 8815 \& 8816)

**Severity:** Medium (True Positive)
**Time of Activity:** 12/8/25 2:18:07 AM
**Affected Entities:** h.harris@thetrydaily.thm, IP 10.20.2.17.

**Analysis:**

* **Initial Vector:** The user received an email from urgents@amazon.biz (a fake Amazon domain) regarding a failed package delivery.
* **Payload:** The email contained a shortened link http://bit.ly/3sHkX3da12340 (resolving to 67.199.248.11), which was known to be malicious.
* **Impact Assessment:** The user clicked the link; however, cross-referencing with Alert 8816 confirmed that the firewall successfully blocked the connection because the URL was already blacklisted.
* **Conclusion:** Although the user fell for the lure, technical controls (Firewall) prevented the compromise. No escalation was required.

### Incident C: Legitimate Business Activity (False Positive)

**Time of Activity:** 12/8/25 2:16:58 AM

**Related Entities:** onboarding@hrconnex.thm, j.garcia@thetrydaily.thm

**Analysis:**

* The alert flagged an email regarding account setup from an external domain.
* **Contextual Verification:** A review of prior internal communications revealed that h.harris had explicitly informed the team at 2:16:27 AM that Julia Garcia would be receiving documents from hrconnex.thm.
* **Conclusion:** Verified as a False Positive; hrconnex.thm is a legitimate third-party HR partner.

## 3\. Performance Review \& Post-Mortem

**Outcome:** Security breach successfully prevented.

**Metrics Analysis:**

* **True Positive Rate:** 60%.
* **Mean Time to Detect (MTTD):** < 5 minutes (Simulation time).
* **Lesson Learned:** Incident A resulted in a firewall connection because the domain was not yet in the threat intelligence feeds. I recommend automating the ingest of fresher threat feeds to reduce the gap between "Active Phishing" and "Firewall Blocking."
