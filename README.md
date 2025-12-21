# SOC Home Lab – Windows Security Monitoring with Splunk

## Overview
This project simulates a Tier-1 SOC analyst environment using a Windows virtual machine and Splunk SIEM. The lab focuses on ingesting Windows Security Event Logs, building detections, creating alerts, and documenting security incidents aligned to the MITRE ATT&CK framework.

## Tools Used
- Windows 11 Virtual Machine (UTM on macOS)
- Splunk Enterprise
- Windows Security Event Logs
- MITRE ATT&CK Framework

## Project Objectives
- Detect common attack techniques using Windows Security logs
- Create SOC-style alerts in Splunk
- Investigate and document security incidents
- Practice real-world SOC workflows and analysis

## Detections Implemented
- Brute Force Login Attempts (Event ID 4625)
- Unauthorized User Account Creation (Event ID 4720)

## Incident Response
Each detection includes a documented incident report with:
- Detection method
- Evidence
- MITRE ATT&CK mapping
- Analyst recommendations

## MITRE ATT&CK Coverage
- T1110 – Brute Force
- T1136 – Create Account


