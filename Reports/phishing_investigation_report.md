\# Phishing Email Investigation Report



\*\*Case ID:\*\* PHISH-001

\*\*Investigation Date:\*\* 27 December 2026

\*\*Analyst:\*\* Rahil Parvez

\*\*Incident Type:\*\* Suspected Phishing

\*\*Severity:\*\* High (Preliminary Assessment)

\*\*Status:\*\* Investigation Completed – Simulated Case



\## 1. Executive Summary



A simulated phishing email impersonating Microsoft Security was investigated.



The email attempted to create urgency by threatening account suspension and encouraging the recipient to verify their identity through a suspicious URL.



Multiple phishing indicators were identified during content and header analysis.



\## 2. Email Details



\- Sender: \[security-alert@micr0soft-security.example](mailto\\:security-alert@micr0soft-security.example)

\- Recipient: \[employee@company.example](mailto\\:employee@company.example)

\- Subject: Urgent: Your Microsoft 365 Account Will Be Suspended

\- Suspicious URL: \[https://micr0soft-security.example/verify](https://micr0soft-security.example/verify)



\## 3. Investigation Findings



\### Email Content Analysis



\- Brand impersonation.

\- Urgent 24-hour deadline.

\- Threat of account suspension.

\- Generic greeting.

\- Suspicious verification request.



\### Email nextHeader Analysis



\- SPF: FAIL (simulated)

\- DKIM: NONE (simulated)

\- DMARC: FAIL (simulated)



\### URL Analysis



\- Character substitution in the domain.

\- Unofficial domain impersonating Microsoft.

\- Suspicious verification path.

\- No live malicious activity verified.



\### Threat Intelligence



VirusTotal returned an Item Not Found result for the fictional training domain. This is not evidence of a malicious detection.



\## 4. Indicators of Compromise



| Type   | Indicator                                                                                      |

| ------ | ---------------------------------------------------------------------------------------------- |

| Email  | \[security-alert@micr0soft-security.example](mailto\\:security-alert@micr0soft-security.example) |

| Domain | micr0soft-security.example                                                                     |

| URL    | \[https://micr0soft-security.example/verify](https://micr0soft-security.example/verify)         |

| IP     | 203.0.113.45 (documentation IP)                                                                |



All indicators are simulated and must not be treated as confirmed malicious infrastructure.



\## 5. MITRE ATT\&CK Mapping



\- T1566.002 – Spearphishing Link

\- T1036 – Masquerading



These techniques describe the simulated behavior, not a confirmed real-world attack.



\## 6. Recommended Mitigation



1\. Block confirmed malicious sender domains and URLs after validation.

2\. Enable SPF, DKIM and DMARC enforcement.

3\. Implement email security filtering.

4\. Conduct employee phishing awareness training.

5\. Monitor suspicious login attempts.

6\. Enable MFA for organizational accounts.



\## 7. Final Verdict



\*\*Classification:\*\* Likely Phishing (Simulated Scenario)



The email exhibits multiple phishing characteristics, including brand impersonation, urgency, suspicious domain naming and a credential verification request.



The exercise demonstrates email content analysis, simulated header analysis, URL investigation and IOC extraction.



\## 8. Investigation Limitations



This investigation uses a constructed email and simulated authentication headers.



No real malicious email, attacker infrastructure, credential harvesting page or malware was verified.



Further investigation using a genuine phishing sample would be required for a real incident determination.



\## 9. Tools Used



\- VirusTotal

\- CyberChef

\- MXToolbox

\- Google Admin Toolbox

\- Windows CMD



