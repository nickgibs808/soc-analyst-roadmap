# Incident Report: Brute Force Login Attempt

## Summary
Multiple failed authentication attempts were detected against a Windows endpoint, consistent with brute-force activity.

## Detection Method
- SIEM: Splunk
- Event ID: 4625
- Threshold: ≥5 failed login attempts

## Evidence
- Target Account: SubjectUserName
- Host: host
- Failed Attempts: 6

## MITRE ATT&CK
- T1110 – Brute Force

## Analyst Assessment
Repeated authentication failures may indicate password guessing or credential abuse. Further monitoring is required to detect successful compromise.

## Recommended Actions
- Monitor for successful login events (Event ID 4624)
- Enforce account lockout policies
- Investigate authentication sources
