# Wazuh–Suricata–SIEM Lab

**Focus:** Network & Host Intrusion Detection, SIEM Analysis, and Automated Response
**Tools Used:** Wazuh, Suricata, Docker, Ubuntu, Kali, VirusTotal, Hydra, Auditd

---

## Overview

This lab project demonstrates a full **Security Information and Event Management (SIEM)** environment using **Wazuh** and **Suricata**.
It showcases practical detection and response capabilities across multiple security layers — from network intrusion to malicious file detection and vulnerability assessment.

The setup mimics a **real-world SOC workflow**, integrating open-source tools for monitoring, alerting, and active response against simulated attacks.

---

## Objectives

1. **Deploy and integrate** Wazuh (SIEM) with Suricata (HIDS) and Ubuntu/Kali systems.
2. **Detect and analyze** various threat scenarios:

   * Network intrusions
   * System-level malicious commands
   * Vulnerabilities on endpoints
   * SSH brute-force attacks
   * Malicious files using VirusTotal API
3. **Automate alerting and responses** using Wazuh active-response mechanisms.

---

## Lab Environment

| Component                  | Role           | Description                                 |
| -------------------------- | -------------- | ------------------------------------------- |
| **Wazuh Manager (Docker)** | SIEM Core      | Handles logs, correlation rules, dashboards |
| **Ubuntu Victim Machine**  | Monitored Host | Runs Wazuh agent, Suricata IDS, and auditd  |
| **Kali Attacker Machine**  | Attack Source  | Generates test attacks (Nmap, Hydra, etc.)  |
| **VirusTotal Integration** | Threat Intel   | Validates suspicious files and hashes       |

---

## Structure

Each step of the lab is documented in detail:

1. **Detecting Network Intrusion using Suricata IDS**
2. **Detecting Vulnerabilities in Wazuh**
3. **Detecting Execution of Malicious Commands**
4. **Detecting and Blocking SSH Brute Force Attacks**
5. **Detecting Malicious Files using VirusTotal**

---

## Expected Outcome

After completing all steps, you will have a functional **end-to-end detection lab** where:

* Suricata detects network intrusions and forwards logs to Wazuh.
* Wazuh continuously scans agents for vulnerabilities.
* Auditd monitors command execution.
* Active response blocks brute-force attempts automatically.
* VirusTotal integration flags malicious files in real time.

---

## Notes

* All configurations are customizable for different environments.
* Each section includes screenshots, verification commands, and troubleshooting notes.
* Ideal for SOC training, cybersecurity research, or portfolio demonstration.
