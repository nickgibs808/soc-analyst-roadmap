# Detection: Brute Force Login Attempts

## Description
Detects multiple failed authentication attempts against a Windows account, indicating potential brute-force activity.

## Data Source
- Windows Security Event Logs
- Event ID: 4625 (Failed Logon)

## Detection Logic (Splunk SPL)
```spl
index=main EventCode=4625
| stats count by SubjectUserName, host
| where count >= 5
