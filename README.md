# Week 8 — Network VAPT and Purple-Team Capstone

**DG Interns Hub — Cybersecurity Internship**
**Submitted by:** Shamal Dere | **Student ID:** DG/15/OCT/CYBER/032
**Date:** 13-12-2026


---

## Overview

This week combined offensive security (network penetration testing) with defensive
engineering (purple-team detection) against a Metasploitable2 target, using only
free and open-source tools.

- **Target:** Metasploitable2 (192.168.56.103)
- **Attacker platform:** Kali Linux (192.168.56.104)
- **Network:** Isolated VirtualBox Host-only adapter (192.168.56.0/24)

---

## What Was Done

### 1. Theory (9 questions)
PTES methodology, Nmap/NSE enumeration, Metasploit architecture, vulnerability
scanning vs exploitation, Linux privilege escalation concepts, password attack
defenses, purple teaming, two-audience reporting, and MITRE ATT&CK mapping.
→ See `Notes/` (Q1–Q9, separate PDF per question).

### 2. Network Enumeration (Task 1)
Full `nmap -sV -sC -p-` scan of the target, with a manual Port | Service | Version |
Suspected CVE | Metasploit Module table (22 services).
→ See `Findings/Task1_Nmap_Enumeration_Table.pdf`.

### 3. Vulnerability Scan (Task 2)
An OpenVAS/Greenbone scan was attempted but could not complete due to a server-side
feed-synchronization fault that persisted over 24+ hours (fully documented with
timestamps, logs and screenshots). As agreed with the instructor, manual
enumeration plus a confidence/false-positive analysis was submitted as the
alternative.
→ See `Errors/OpenVAS_Feed_Sync_Error_Documentation.pdf` and
`Findings/Task2_Manual_Enumeration_Alternative.pdf`.

### 4. Controlled Exploitation (Task 3)
Two critical, unauthenticated vulnerabilities were exploited with Metasploit,
each confirmed with root-level access (`id`, `hostname`), followed by VM snapshot
restoration:
- **vsftpd 2.3.4 backdoor** (CVE-2011-2523) — `exploit/unix/ftp/vsftpd_234_backdoor`
- **Samba usermap_script** (CVE-2007-2447) — `exploit/multi/samba/usermap_script`

### 5. Purple-Team Detection (Task 4)
Snort (network IDS) and auditd (host audit logging) deployed with custom rules.
All reconnaissance and connection-attempt traffic from Task 3 was successfully
detected and screenshotted.
→ See `Findings/Task4_Purple_Team_Detection_Report.pdf`.

### 6. Closing the Gaps (Task 5)
Two new detection rules written and validated after reviewing coverage against the
actual attacks performed:
- Snort rule for vsftpd/FTP exploitation attempts (port 21)
- auditd rule flagging any command executed as root (euid=0)
→ See `Detections/Task5_New_Detection_Rules_Validation.pdf`.

### 7. Detection Coverage Matrix (Task 6)
A 15-row matrix mapping every attack step to its MITRE ATT&CK technique, telemetry
source, detection status, and remaining gap.
→ See `Cheat Sheet/Task6_Detection_Coverage_Matrix.pdf`.

### 8. Capstone Report
A 15-page report combining Part A (attack findings with CVSS), Part B (detection
engineering), and Part C (lessons learned + 90-day roadmap).
→ See `Capstone/Week8_Capstone_Report.pdf`.

### 9. Presentation
A 12-slide deck summarizing the full engagement.
→ See `Capstone/` (exported as PDF/PPTX).

### 10. Demo Video
A screen-recorded walkthrough of the Nmap scan, both exploits, Snort/auditd
detection, and a closing summary.
→ Link: `[http://192.168.56.104:8000/demo_recording.mp4]`

---

## Folder Structure

```
Week 8/
├── Notes/            → Theory Q1–Q9 (PDFs)
├── Writeups/          → TryHackMe room writeups
├── Findings/           → Nmap table, Task 2 alternative, Task 4 report
├── Capstone/            → Full report + slides + demo link
├── Detections/           → Task 5 new rules
├── Cheat Sheet/           → Task 6 coverage matrix
├── Errors/                → OpenVAS technical issue documentation
└── README.md               → This file
```

---

## Tools Used (all free/open-source)

Nmap, Metasploit Framework, Snort 3, auditd, Greenbone/OpenVAS Community Edition,
Hydra, OBS Studio.

## Rules Followed

- Snapshot taken before/after every exploitation step
- No destructive actions; proof limited to `id`/`hostname`
- Vulnerable VMs kept on Host-only network, no internet exposure
- No passwords, keys or personal data committed to this repository
