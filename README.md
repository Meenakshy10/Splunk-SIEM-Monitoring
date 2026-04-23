# 🔍 Splunk SIEM — SOC Monitoring Lab

## Overview
Deployed and configured **Splunk Enterprise 10.2.2** as a SIEM solution in a personal cybersecurity home lab. Ingested real Windows Security Event Logs, built custom detection rules for brute force attacks, and created a real-time SOC monitoring dashboard — replicating the core workflow of a Level 1 SOC Analyst.

---

## 🎯 Project Objectives
- Install and configure Splunk Enterprise on a Windows 10 VM
- Ingest Windows Security, System, and Application Event Logs
- Detect brute force attack signatures from a prior simulated RDP attack
- Create a custom scheduled alert rule for automated brute force detection
- Build a multi-panel SOC monitoring dashboard for real-time visibility

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| **Splunk Enterprise 10.2.2** | SIEM platform for log ingestion and analysis |
| **Windows 10 VM** | Target machine — Splunk installed here |
| **Kali Linux VM** | Attacker machine (from Project 3) |
| **Windows Event Logs** | Security data source |
| **Oracle VirtualBox** | Virtualization platform |

---

## 🔬 Key Findings

| Event ID | Event Name | Count | Severity |
|---|---|---|---|
| 4625 | Failed Login Attempt | 93 events | 🔴 HIGH |
| 4624 | Successful Login | 507 events | 🟡 MEDIUM |
| 4740 | Account Lockout | 1 event | 🟢 LOW |

---

## 🚨 Custom Alert Created

```
Alert Name    : Brute Force Attack Detected
Search Query  : index=main EventCode=4625
Alert Type    : Scheduled — runs every hour
Trigger       : Number of results > 5
Action        : Add to Triggered Alerts
```

---

## 📊 SOC Monitoring Dashboard Panels

1. **Failed Login Attempts** — `index=main EventCode=4625 | timechart count`
2. **Account Lockouts** — `index=main EventCode=4740 | timechart count`
3. **Successful Logins** — `index=main EventCode=4624 | timechart count`

---

## 🗺️ MITRE ATT&CK Mapping

| Technique ID | Technique | Detection |
|---|---|---|
| T1110.001 | Password Guessing | EventCode 4625 — multiple failures |
| T1078 | Valid Accounts | EventCode 4624 — post-brute-force login |
| T1021.001 | Remote Desktop Protocol | RDP port 3389 monitoring |

---

## 📁 Repository Structure

```
splunk-siem-monitoring/
│
├── README.md
├── Splunk-SIEM-Investigation-Report.pdf
└── evidence/
    ├── 01-splunk-installation-success.png
    ├── 02-splunk-login-page.png
    ├── 03-splunk-home-dashboard.png
    ├── 04-splunk-add-data.png
    ├── 05-splunk-monitor-options.png
    ├── 06-search-eventcode-4625.png
    ├── 07-search-eventcode-4740.png
    ├── 08-search-eventcode-4624.png
    ├── 09-alert-creation.png
    └── 10-soc-monitoring-dashboard-1.png
    └── 11-soc-monitoring-dashboard-2.png

```

---

## 🔗 Related Projects

| # | Project | Link |
|---|---|---|
| 1 | Phishing Email Investigation | [View](https://github.com/Meenakshy10/phishing-email-investigation) |
| 2 | Mini Home Lab Setup | [View](https://github.com/Meenakshy10/mini-home-lab-setup) |
| 3 | Brute Force Attack Detection | [View](https://github.com/Meenakshy10/brute-force-attack-detection) |
| 4 | Network Traffic Analysis | [View](https://github.com/Meenakshy10/network-traffic-analysis) |
| 5 | Splunk SIEM Monitoring | ✅ This project |

---

## ⚠️ Disclaimer
This lab was built purely for educational purposes. All activities were conducted within an isolated virtual environment on machines owned and controlled by the analyst. No real systems were involved.

---

## 👩‍💻 Author
Meenakshy B R
Cybersecurity Enthusiast | Aspiring SOC Analyst

