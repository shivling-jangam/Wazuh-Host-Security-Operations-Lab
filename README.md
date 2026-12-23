# Wazuh Host Security Operations & Endpoint Monitoring Lab

A SOC Analyst L1 portfolio project demonstrating Wazuh dashboard exploration, endpoint inventory review, manual file integrity verification, vulnerability research, and security reporting.

## Tools & Environment

- Wazuh Dashboard 4.14.3 (hosted TryHackMe lab)
- TryHackMe - Exploring Wazuh
- macOS on Apple Silicon
- Terminal, SHA-256, Git and GitHub

## Practical Work Completed

### 1. Endpoint Inventory

Inspected the hosted Wazuh dashboard and reviewed two registered endpoints.

Two agents were visible: Linux Ubuntu 24.04.1 and Windows Server 2019. Both were disconnected at the time of observation. This was an operational observation, not evidence of an attack.

### 2. Manual File Integrity Verification

Performed a controlled file modification exercise on macOS. Calculated the file's original and modified SHA-256 hashes and confirmed that the hash changed after modification.

Evidence: envidence/fim/fim-results.txt

Report: reports/fim-investigation-report.md

Note: This was manual SHA-256 verification, not a native Wazuh FIM alert.

### 3. Vulnerability Management

Performed manual software-version and official vendor advisory research, covering macOS, Chrome, Wireshark and Python.

Report: reports/vulnerability-management/assessment.md

Note: This was not an authenticated veulnerability scan or a Wazuh-generated vulnerability alert.

## Key Skills Demonstrated

- SIEM dashboard navigation
- Endpoint inventory review
- Agent connectivity analysis
- SHA-256 file integrity verification
- CVE and security advisory research
- Vulnerability prioritization
- Security documentation

## Limitations

- Wazuh was accessed through a hosted TryHackMe environment, not installed locally.
- FIM verification was performed manually on macOS.
- Vulnerability assessment was based on versions and public vendor advisories.
- No native Wazuh alerts, live endpoint monitoring, or authenticated scan are claimed.

## Lab Reference

TryHackMe Exploring Wazuh: https://tryhackme.com/room/exploringwazuh


## Author

**Shivling Jangam**  
B.Tech AI & ML Student | Aspiring SOC Analyst

- GitHub: [shivling-jangam](https://github.com/shivling-jangam)
- LinkedIn: [Shivling Jangam](https://www.linkedin.com/in/shivling-jangam-55a37a415/)
