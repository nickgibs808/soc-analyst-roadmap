## Overview

This project simulates a Security Operations Center (SOC) analyst environment using a Windows virtual machine and Splunk SIEM. The lab focuses on ingesting Windows Security Event Logs, building detections, creating alerts, and documenting security incidents aligned with the MITRE ATT&CK framework.

The goal of this project is to gain hands-on experience with real-world SOC workflows, including detection engineering, alert triage, and incident analysis.

---

## Tools Used

- Windows 11 Virtual Machine (UTM on macOS)
- Splunk Enterprise SIEM
- Windows Security Event Logs
- MITRE ATT&CK Framework

---

## Project Objectives

- Detect common attack techniques using Windows Security event logs
- Build and tune SOC-style detections in Splunk
- Create alerts to simulate continuous security monitoring
- Investigate and document security incidents
- Practice real-world SOC workflows and analyst decision-making

---

## Detections Implemented

- **Brute Force Login Attempts**  
  - Windows Security Event ID: 4625

- **Unauthorized User Account Creation**  
  - Windows Security Event ID: 4720

Each detection is designed to simulate common SOC monitoring use cases in enterprise environments.

---

## Incident Response & Documentation

Each detection includes a documented incident report containing:

- Detection method
- Supporting evidence
- MITRE ATT&CK technique mapping
- Analyst assessment and recommendations

---

## MITRE ATT&CK Coverage

- **T1110** – Brute Force
- **T1136** – Create Account

