# Timeline
## 1. Preparation and Initial Attempt

| Time | Activity | Observation |
|---|---|---|
| Before 08:48:43 | Initial controlled activities | Test file and commands executed |
| 08:48:43 | Initial end time recorded | Duration calculation failed |
| After 08:48:43 | Start-time recovery attempted | Start-time variable was null; file was missing |
| 08:50:17 | New collection window initialized | Valid DateTime start time saved |

The first attempt was not used for the final event collection.

## 2. Controlled Activities During the Successful Window

| Time | Activity | Evidence |
|---|---|---|
| 08:50:17 | Collection started | `start-time.txt` |
| 08:51:05 | Test file last modified | `timeline-test.txt` metadata |
| 08:51:11 | `whoami.exe` executed | Sysmon Event ID 1 |
| 08:51:16 | `whoami /all` executed | Sysmon Event ID 1 |
| 08:51:28 | DNS query for example.com | Sysmon Event ID 22 |
| 08:51:34 | DNS query for example.com | Sysmon Event ID 22 |
| 08:51:40 | `hostname.exe` executed | Sysmon Event ID 1 |
| 08:51:53 | Collection ended | `end-time.txt` |

Note: The test file's original creation time was 08:45:50, before the successful collection window. It was modified at 08:51:05 during the window.

## 3. Selected Sysmon Events

| Time | Event ID | Process | Activity |
|---|---:|---|---|
| 08:50:20 | 1 | Windows PowerShell | Process creation |
| 08:50:20 | 11 | Windows PowerShell | File creation event |
| 08:50:55 | 22 | OneDrive.exe | DNS query for my.microsoftpersonalcontent.com |
| 08:51:11 | 1 | whoami.exe | Process creation |
| 08:51:16 | 1 | whoami.exe | Process creation with `/all` |
| 08:51:22 | 3 | Zoho Mail - Desktop.exe | Connection to 103.103.197.132:443 |
| 08:51:28 | 22 | PowerShell 7.7.1 | Query for example.com |
| 08:51:34 | 22 | PowerShell 7.7.1 | Query for example.com |
| 08:51:40 | 1 | HOSTNAME.EXE | Process creation |

The Event ID 11 row at 08:50:20 is a recorded file event, but it was not identified as the controlled `timeline-test.txt` file.

## 4. Event Collection Summary

| Event ID | Description | Count |
|---|---|---:|
| 1 | Process Creation | 21 |
| 3 | Network Connection | 1 |
| 11 | File Create | 18 |
| 22 | DNS Query | 3 |
| | **Total** | **43** |

