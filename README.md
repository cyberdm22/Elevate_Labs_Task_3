# Elevate Labs - Task 3: Basic Vulnerability Scan

## Objective
The objective of this task is to use free tools to identify common vulnerabilities on a personal computer. This provides introductory vulnerability assessment experience and an understanding of common PC risks.

## Technical Environment
* **Operating System:** Kali Linux
* **Vulnerability Scanner Used:** OpenVAS (Greenbone Vulnerability Manager)
* **Target Scope:** Localhost (`127.0.0.1`)

## Execution Summary
1. Deployed and synchronized OpenVAS on the Kali Linux environment.
2. Configured a "Full and fast" local network scan targeting the loopback interface.
3. Executed the scan and monitored the automated probing of local services.
4. Analyzed the generated vulnerability report, which resulted in 22 total findings (21 Informational/Log level, 1 Medium severity).

## Vulnerability Findings & Remediation
* **Vulnerability Identified:** SSL/TLS: Report Weak Cipher Suites
* **Severity (CVSS):** 5.9 (Medium)
* **Affected Port/Service:** 5432/tcp (PostgreSQL Database)
* **Impact:** The service is configured to accept outdated cryptographic ciphers (e.g., TLS_RSA_WITH_SEED_CBC_SHA). This could allow remote attackers to obtain sensitive information by exploiting the weak encryption.
* **Remediation Strategy:** Reconfigure the service explicitly to reject weak ciphers. This involves editing the database's configuration file (e.g., `postgresql.conf`) to enforce strong encryption protocols like TLS 1.2 or TLS 1.3, and restarting the service.

## Conceptual Review

* **What is vulnerability scanning?**
An automated process that probes systems for known weaknesses and misconfigurations.
* **Difference between vulnerability scanning and penetration testing?**
Scanning is an automated discovery of potential flaws; penetration testing is the active, manual exploitation of those flaws.
* **What are some common vulnerabilities in personal computers?**
Unpatched software, outdated operating systems, disabled firewalls, and default credentials.
* **How do scanners detect vulnerabilities?**
By mapping active ports and services, then comparing version banners against a database of known CVEs (signatures).
* **What is CVSS?**
Common Vulnerability Scoring System, an open framework for communicating the severity and characteristics of vulnerabilities.
* **How often should vulnerability scans be performed?**
Continuously or on a regular schedule, and immediately after significant network changes.
* **What is a false positive in vulnerability scanning?**
When a scanner flags a vulnerability that does not actually exist or is already mitigated by a compensating control.
* **How do you prioritize vulnerabilities?**
By addressing the highest CVSS scores (Critical/High) first, while factoring in the asset's criticality to the business.

## Deliverables
* This README documentation.
* Screenshots of the OpenVAS scan dashboard, results list, and detailed vulnerability findings (Located in the `/screenshots` directory).
