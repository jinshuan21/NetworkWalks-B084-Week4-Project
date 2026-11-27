# NetworkWalks-B084-Week4-Project

Network Walks Internship Week 4 Assignment: Black Box Web Application Penetration Testing

This repository is documentation of my attempt at the Week 4 laboratory work as presented by NetworkWalks for the batch B084 Cybersecurity internship. In this project, I performed a full black-box penetration test against a training target, medirozahospital.com, progressing from reconnaissance through to exploitation and impact analysis.

All steps described in the lab were carried out by me on Kali Linux, using tools including whois, WhatWeb, curl, wafw00f, dnsrecon, Zenmap/Nmap, Firefox DevTools, an online PDF hash extractor, NetworkWalks' Password Cracker, and hashcat.

For the reconnaissance and scanning phase, I used whois, WhatWeb, curl, wafw00f, and dnsrecon to fingerprint the target's hosting, web server, WAF, and DNS configuration, then ran an Nmap intense scan through Zenmap to enumerate open ports and services.

For the content discovery phase, I requested robots.txt and found three disallowed-but-unprotected directories. Browsing them directly exposed a legacy database backup file and the structure of the patient and staff portals.

For the exploitation phase, I reviewed the patient login form's source code, then tested it for SQL injection. A single-quote probe returned a raw SQL error, confirming the vulnerability, and the payload admin'-- bypassed authentication entirely, granting access to a patient account with no valid credentials.

I then downloaded three password-protected patient pathology report PDFs from the compromised account. I extracted each file's password hash using an online hash extractor, then recovered two of the three passwords with NetworkWalks' Password Cracker and the third with hashcat and the rockyou wordlist, successfully unlocking and reviewing all three reports.

The final phase is the reporting/documentation phase. The completed report is included within the repo

In all cases, the recovered access and passwords were used only to confirm the vulnerabilities, and the full chain was documented with risk ratings and remediation recommendations in the accompanying report.

All activities were carried out only on the target provided for this lab exercise and on systems I own, and everything here is for education and research purposes only.
