# Timeline – Endpoint Timeline Investigation

## Investigation Details

| Field | Value |
|---|---|
| Lab | Step 02 – Lab 04 |
| Date | 17 December 2026 |
| Host | DESKTOP-9MMM37V |
| Sysmon | 15.21 |
| PowerShell | 7.7.1 |
| Collection Start | 08:50:17 |
| Collection End | 08:51:53 |
| Duration | 1 minute 36 seconds |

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

## 5. Key Observations

### Process Activity

- Two `whoami.exe` executions were recorded.
- One `hostname.exe` execution was recorded.
- Repeated Windows PowerShell process events appeared approximately every five seconds.
- The repeated PowerShell records shared parent PID 9552.

### DNS Activity

- Two `example.com` queries were recorded from PowerShell.
- One OneDrive DNS query was also recorded.
- All three queries had status 0.

### Network Activity

- One connection from Zoho Mail - Desktop.exe was recorded.
- Destination: `103.103.197.132`
- Port: `443`

### File Activity

- 18 Event ID 11 events were collected.
- The controlled test file did not appear in the filtered Event ID 11 results.

## 6. Timeline Limitations

- The original collection attempt had no valid start time.
- The final collection window was restarted at 08:50:17.
- The test file's creation timestamp preceded the successful collection window.
- Its modification timestamp fell inside the collection window.
- The available events did not confirm the test file's creation.
- The network connection was not linked to the controlled DNS queries.

## 7. Conclusion

The consolidated timeline contained 43 Sysmon events across four event types.

The process and DNS events provided evidence of the controlled commands. Background activity from OneDrive and Zoho Mail was also captured.

The repeated PowerShell activity and missing test-file Event ID 11 record remain investigation leads. No malicious activity was confirmed.
