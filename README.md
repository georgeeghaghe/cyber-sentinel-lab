# Cyber-Sentinel: Attack Simulation, Defense Engineering & SOC Automation

**Edoseghe George Eghaghe** | MSc Cybersecurity & Data Science | ESAIP School of Engineering, France

---

## Overview

End-to-end cybersecurity engineering project demonstrating how security teams can identify attack paths, validate defensive controls, monitor security events, and automate alert enrichment in an isolated lab environment.

The project follows a full offensive-to-defensive workflow: attack simulation, vulnerability discovery, system hardening, SOC monitoring, alert automation, and risk reassessment.

---

## Lab Architecture

![Architecture](assets/diagrams/architecture-overview.png)

**4 Virtual Machines — isolated VirtualBox network, no internet access:**
- Kali Linux — Attacker Machine
- Windows 10 — Victim Machine
- Metasploitable — Vulnerable Target
- Kali Defense VM — Security Monitoring

---

## Project Phases

| Phase | Name | Description |
|-------|------|-------------|
| 1 | Architecture | Lab design and VM setup |
| 2 | Offensive | 11 attack scenarios executed |
| 3 | Defensive | System hardening and layered controls |
| 4 | Risk Assessment | CVSS baseline and post-hardening mapping |
| 5 | SOC & Automation | IDS, SIEM, and AI-assisted alert triage |

---

## Attack Scenarios Executed

| # | Attack | Tool | CVE / CWE |
|---|--------|------|-----------|
| 1 | FTP Backdoor Exploit | Metasploit | CVE-2011-2523 |
| 2 | distcc Service Exploit | Metasploit | CVE-2004-2687 |
| 3 | Password Cracking | John the Ripper | Weak hashing |
| 4 | Reverse Shell / Maintain Access | Netcat | Insecure shell |
| 5 | SQL Injection | sqlmap | CWE-89 |
| 6 | XSS + Browser Hook | BeEF | CWE-79 |
| 7 | SSH Brute Force | Medusa | CWE-307 |
| 8 | Meterpreter Reverse Shell | Metasploit / msfvenom | Unpatched OS |
| 9 | SMB Brute Force | CrackMapExec | CWE-287 |
| 10 | Web Login Brute Force | Burp Suite Intruder | Weak auth |
| 11 | DoS Attack | hping3 | TCP SYN Flood |

---

## Defensive Controls Implemented

**Identity & Access Management**
- Strong password policy (12+ characters, complexity enforced)
- MFA / 2FA integration via Microsoft Authenticator
- IP-based Access Control Lists (ACLs)

**Endpoint Protection**
- Windows Defender real-time protection enabled
- Patch management and Windows security updates applied
- Service removal: FTP (vsftpd), Telnet, rlogin disabled

**Network Hardening**
- UFW firewall configured (deny all incoming, allow SSH from trusted IP only)
- RDP and SMB 1.0 disabled
- ICMP and DNS traffic filtered via iptables

---

## Risk Assessment Results

| Metric | Baseline | Post-Hardening |
|--------|----------|----------------|
| Highest CVSS Score | 10.0 (Critical) | 0.0 (None) |
| Critical findings | 2 | 0 |
| High findings | 6 | 0 |
| Medium findings | 3 | 0 |
| Verified by | — | Nessus re-scan |

![Nessus Re-scan](assets/diagrams/nessus-rescan-results.png)

---

## SOC Monitoring & Automation

- **Snort 3 IDS** — Custom detection rules for Nmap reconnaissance, SSH brute force, and SQL injection
- **ELK Stack** (Elasticsearch, Logstash, Kibana) — Real-time alert visualisation with 6,964 alerts captured
- **n8n + LLaMA AI** — Automated alert enrichment and incident response recommendations

![Kibana Dashboard](assets/screenshots/phase5-soc/04-kibana-elk-dashboard.png)

---

## Tools Used

| Category | Tools |
|----------|-------|
| Offensive | Metasploit, Nmap, Nikto, sqlmap, Medusa, CrackMapExec, Burp Suite, BeEF, hping3, John the Ripper |
| Defensive | Windows Defender, UFW, iptables, Nessus, Wireshark |
| SOC & SIEM | Snort 3, Elasticsearch, Logstash, Kibana, n8n, LLaMA / Ollama |
| Platform | Kali Linux, Windows 10, Metasploitable, DVWA, VirtualBox |

---

## Skills Demonstrated

- Penetration Testing & Offensive Security
- SOC Operations & Detection Engineering
- Incident Response & Threat Investigation
- Vulnerability Assessment (CVSS v3.1)
- System Hardening & Attack Surface Reduction
- SIEM Monitoring & IDS Rule Development
- Security Automation with AI

---

## Screenshots

All screenshots organised by phase in `assets/screenshots/`:

- `phase2-offensive/` — 41 screenshots covering all 11 attack scenarios
- `phase3-defensive/` — 19 screenshots covering all hardening steps
- `phase4-risk/` — Nessus and Nmap post-hardening verification
- `phase5-soc/` — Snort alerts and Kibana dashboard

---

*All activities were performed in an isolated lab environment with no connection to the internet or any production network.*
