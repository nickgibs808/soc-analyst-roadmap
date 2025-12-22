# Detection: Unauthorized User Account Creation

## Description
Detects the creation of new local user accounts, which may indicate unauthorized persistence or privilege abuse.

## Data Source
- Windows Security Event Logs
- Event ID: 4720 (User Account Created)

## Detection Logic (Splunk SPL)
```spl
index=main EventCode=4720
| stats count by SubjectUserName, Name, host
