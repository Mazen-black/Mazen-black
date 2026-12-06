<h1 align="center">Hi, I'm Mazen Taha 👋</h1>

<p align="center">
  <b>🛡️ Cybersecurity Student &nbsp;|&nbsp; 🖥️ SOC &amp; Web Application Security &nbsp;|&nbsp; 🐍 Python</b>
</p>

<p align="center">
  <a href="https://tryhackme.com/p/mazen1taha2"><img src="https://img.shields.io/badge/TryHackMe-mazen1taha2-212C42?style=for-the-badge&logo=tryhackme&logoColor=white" alt="TryHackMe"></a>
  <a href="https://www.linkedin.com/in/mazen-taha-5a4608338/"><img src="https://img.shields.io/badge/LinkedIn-Mazen%20Taha-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <img src="https://img.shields.io/badge/Open%20to-SOC%20%26%20Pentest%20Internships-2E7D32?style=for-the-badge" alt="Open to SOC and penetration testing internships">
</p>

I'm a third-year Artificial Intelligence student at Kafr El-Sheikh University (BSc, graduating 2027), working toward SOC analyst and web application security roles. I learn through authorized labs on TryHackMe and Hack The Box, build small security tools in Python, and write up what I find: the evidence, the impact, and the fix. Everything here comes from environments I had permission to test.

## 🎯 Current Focus

- **SOC work:** alert triage, evidence collection and incident write-ups in simulated SOC labs
- **Web application security:** access control, injection, file handling and authentication flows
- **Reconnaissance and assessment:** service enumeration, CVE matching and triage of what actually matters
- **Python tooling:** turning repetitive security work into something scripted and repeatable
- **Reporting:** writing findings so another analyst can follow the evidence and act on it

## 🚀 Featured Projects

| Project | What you'll find |
|---|---|
| 🔍 [**ReconForge**](https://github.com/Mazen-black/my-scanner-ReconForge) | Python reconnaissance and vulnerability-assessment toolkit. Nmap service detection, NVD CVE matching with conservative CPE logic, optional Searchsploit references, an evidence-confidence model, and a technical review-priority score kept separate from CVSS. Ships versioned JSON reports and a standalone HTML dashboard, with 13 test modules running on a GitHub Actions matrix (Python 3.10 to 3.13). MIT licensed. |
| 🕸️ [**Guided Pentest Web**](https://github.com/Mazen-black/Guided-Pentest-Web-Writeup) | Full TryHackMe web assessment: IDOR, a password-reset weakness and an upload filter bypass chained to remote code execution, with remediation for each finding. |
| 📁 [**THM Recruit**](https://github.com/Mazen-black/THM-Recruit-Writeup) | Evidence-based lab report: reconnaissance, information disclosure, LFI, exposed credentials and authenticated SQL injection, with defensive recommendations. |
| 🏁 [**CTF Quick Wins**](https://github.com/Mazen-black/CTF-Quick-Wins) | Short-form write-ups and a CTF log: SQL injection, stacked queries, SSTI to RCE, path traversal, exposed admin tokens and Log4Shell. |

## 📄 Selected Write-ups

| Lab | What it demonstrates |
|---|---|
| [THM Recruit](https://github.com/Mazen-black/THM-Recruit-Writeup/blob/main/Recruit-Writeup.md) | Directory listing to exposed config, credentials, LFI and SQL injection through to admin access |
| [THM Guided Pentest Web](https://github.com/Mazen-black/Guided-Pentest-Web-Writeup/blob/main/Guided-Pentest-Web-Writeup.md) | IDOR, weak password reset, upload bypass, and a reverse shell as the final impact |
| [THM Injectics](https://github.com/Mazen-black/CTF-Quick-Wins/blob/main/writeups/tryhackme-injectics.md) | Authentication bypass by SQL injection, stacked queries, SSTI (Twig) to RCE |
| [THM ValenFind](https://github.com/Mazen-black/CTF-Quick-Wins/blob/main/writeups/tryhackme-valenfind.md) | Path traversal, arbitrary file read, source review, exposed admin token |
| [HTB Unified](https://github.com/Mazen-black/CTF-Quick-Wins/blob/main/writeups/htb-unified.md) | Log4Shell (CVE-2021-44228), JNDI callback validation, unauthenticated MongoDB, credential reuse |
| [THM Support](https://github.com/Mazen-black/CTF-Quick-Wins/blob/main/CTF-Log.md) | Six weak points chained from username guessing to command injection and RCE |

## 🔬 What My Write-ups Show

Every report comes from an authorized training lab and follows the same flow: recon, validated findings, impact, remediation.

**Vulnerability classes I have worked through**

- 🔑 **Access control and account recovery:** IDOR, password-reset token disclosure
- 💉 **Injection:** SQL injection (authentication bypass, UNION-based, stacked queries), server-side template injection (Twig)
- 📂 **File handling:** local file inclusion, path traversal and arbitrary file read, upload-extension filter bypass
- 🔓 **Exposure:** directory listing, readable config files with credentials, exposed admin tokens, credential reuse
- 🧨 **Known CVEs:** Log4Shell (CVE-2021-44228) in the Hack The Box Unified lab

**Methodology**

1. Reconnaissance with Nmap, Gobuster and curl: ports, services, directories, API endpoints, response headers
2. Validate each finding with evidence and screenshots before writing it down
3. Chain weaknesses to show real impact, for example information disclosure → LFI → credential exposure → SQL injection → admin access
4. Write remediation and defensive takeaways for every finding

**Remediation themes I document**

- Disable directory listing and keep logs, backups and config files out of public paths
- Never let user input choose filesystem paths; use server-side allowlists
- Keep secrets out of source files and rotate anything exposed
- Use parameterized queries and least-privilege database accounts
- Re-test the fix and confirm the full attack chain is closed

## 🧰 Skills & Tools

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Nmap](https://img.shields.io/badge/Nmap-Network%20Scanning-4682B4?style=flat-square)
![Gobuster](https://img.shields.io/badge/Gobuster-Directory%20Enumeration-2E8B57?style=flat-square)
![curl](https://img.shields.io/badge/curl-HTTP%20Testing-073551?style=flat-square&logo=curl&logoColor=white)
![Hydra](https://img.shields.io/badge/Hydra-Credential%20Testing-8E44AD?style=flat-square)
![Netcat](https://img.shields.io/badge/Netcat-Listeners-555555?style=flat-square)
![Searchsploit](https://img.shields.io/badge/Searchsploit-Exploit--DB-C0392B?style=flat-square)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

![Burp Suite](https://img.shields.io/badge/Burp%20Suite-Web%20Proxy-FF6633?style=flat-square&logo=burpsuite&logoColor=white)

**Workflow:** reconnaissance and enumeration · web vulnerability validation · evidence collection · remediation write-ups

## 🎓 Learning & Training

- **TryHackMe — Junior Penetration Tester path:** in progress
- **TryHackMe — SOC simulator labs:** alert triage, evidence handling and incident write-ups; earned the First Step into SOC, First Alert Closed and First Scenario Completed badges
- **TryHackMe — Pre Security Learning Path:** completed November 2026 ([certificate](https://tryhackme.com/certificate/THM-3IITNRGMYL))
- **Hack The Box — Starting Point:** beginner machines completed
- **Hack The Box — Unified (Log4Shell):** full write-up published
- **OpenAI Academy — AI Foundations:** learning path completed and assessment passed, badge issued December 2026 ([badge](https://oaiacademy.credential.net/cb11579e-e08c-4a89-876c-b2258bd7ae43))
- **Hunters404 — GRC Fundamentals (Governance, Risk, Compliance):** completed December 2026
- **PEN Diploma:** INSTANT Software Solutions, one-month program, completed November 2026

## 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mazen-taha-5a4608338/)
[![TryHackMe](https://img.shields.io/badge/TryHackMe-212C42?style=flat-square&logo=tryhackme&logoColor=white)](https://tryhackme.com/p/mazen1taha2)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/Mazen-black)

---

<p align="center"><i>Learning continuously. Building practical projects. Documenting the journey.</i></p>
