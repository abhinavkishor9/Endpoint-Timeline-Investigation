# Investigation Notes – Endpoint Timeline Investigation

## 1. Investigation Details

| Field | Value |
|---|---|
| Lab | Step 02 – Lab 04 |
| Investigation | Endpoint Timeline Investigation |
| Date | 17 December 2026 |
| Hostname | DESKTOP-9MMM37V |
| PowerShell | 7.7.1 |
| Sysmon | 15.21 |
| Wazuh Agent | Running |
| Collection Method | PowerShell and Windows Event Logs |

## 2. Investigation Objective

Reconstruct endpoint activity by collecting and correlating Sysmon events.

The investigation focused on:

- Process execution and parent-child relationships.
- File creation activity.
- DNS queries.
- Network connections.
- Chronological event correlation.

## 3. Environment Verification

The following services were running:

| Service | Status |
|---|---|
| Sysmon64 | Running |
| WazuhSvc | Running |

The Sysmon Operational event channel was enabled.

The event channel contained 51,037 records when initially checked.

`Sysmon64.exe -c` confirmed that network connection and DNS lookup monitoring were enabled.

## 4. Collection Window

The first attempt failed because `$StartTime` was null and the expected start-time file did not exist.

A new collection window was initialized.

| Field | Timestamp |
|---|---|
| Start | 17-Dec-2026 08:50:17 |
| End | 17-Dec-2026 08:51:53 |
| Duration | 00:01:36 |

The first attempt's end time was 08:48:43. It was not used for the successful collection.

## 5. Controlled Activities

The following activities were performed:

### File Creation

Created:

`C:\EPP-EDR-Labs\Step02-Lab04\evidence\controlled-test\timeline-test.txt`

Observed metadata:

- Size: 49 bytes.
- Creation time: 17-Dec-2026 08:45:50.
- Last modified: 17-Dec-2026 08:51:05.

The file was verified using `Test-Path` and `Get-Item`.

### Process Execution

Executed:

- `whoami.exe`
- `whoami /all`
- `hostname.exe`

The reported account was:

`desktop-9mmm37v\dell`

The hostname returned:

`DESKTOP-9MMM37V`

### DNS Lookup

Executed:

`Resolve-DnsName example.com`

The query returned:

- `104.20.23.154`
- `172.66.147.243`
- IPv6 address information

### Additional Process Information

Executed:

`Get-Process | Select-Object -First 10 ProcessName, Id`

This displayed ten running processes, including Adobe, Windows and Broadcom-related processes.

## 6. Sysmon Collection Summary

| Event ID | Description | Count |
|---|---|---:|
| 1 | Process Creation | 21 |
| 3 | Network Connection | 1 |
| 11 | File Create | 18 |
| 22 | DNS Query | 3 |
| | **Total** | **43** |

These are collection-window totals, not counts of controlled activities alone.

## 7. Process Investigation

Two `whoami.exe` process creation events were found.

| Time | PID | Parent PID | Command |
|---|---:|---:|---|
| 08:51:11 | 22140 | 28456 | whoami.exe |
| 08:51:16 | 28084 | 28456 | whoami.exe /all |

Both executions had:

- Image: `C:\Windows\System32\whoami.exe`
- Parent image: PowerShell 7.7.1 (`pwsh.exe`)
- Parent PID: 28456

A `hostname.exe` execution was also recorded:

- Time: 08:51:40
- PID: 4752
- Parent PID: 28456
- Image: `C:\Windows\System32\HOSTNAME.EXE`

These records provide direct evidence of the controlled process executions.

### Repeated PowerShell Activity

Multiple Windows PowerShell process creation events appeared approximately every five seconds.

The displayed records shared parent PID 9552.

The parent process identity and purpose were not established in this investigation.

This activity is an investigation lead, not a confirmed malicious finding.

## 8. DNS Investigation

Three DNS events were collected.

| Time | Process | Query | Status |
|---|---|---|---|
| 08:50:55 | OneDrive.exe | my.microsoftpersonalcontent.com | 0 |
| 08:51:28 | PowerShell 7.7.1 | example.com | 0 |
| 08:51:34 | PowerShell 7.7.1 | example.com | 0 |

The two `example.com` events were associated with the same PowerShell process:

- PID: 28456
- Process GUID: `{6a3a75f0-533b-6b23-7612-000000003600}`

Both queries returned status `0`.

The OneDrive DNS query was background application activity and was not part of the controlled DNS test.

## 9. Network Investigation

One Sysmon Event ID 3 event was collected.

| Field | Value |
|---|---|
| Time | 08:51:22 |
| Process | Zoho Mail - Desktop.exe |
| PID | 12024 |
| Destination IP | 103.103.197.132 |
| Destination Port | 443 |

The event was associated with:

`C:\Users\Dell\AppData\Local\Programs\Zoho Mail - Desktop\Zoho Mail - Desktop.exe`

No evidence established that this connection was related to the `example.com` DNS queries.

## 10. File Investigation

The controlled file was verified on disk:

`timeline-test.txt`

However, this search returned no matching Sysmon Event ID 11 record:

```powershell
$FileTimeline |
Where-Object {
    $_.TargetFilename -like "*timeline-test.txt*"
} |
Format-List *
```

Although 18 Event ID 11 records were collected, none of the displayed results confirmed the controlled test file's creation.

The file's existence is confirmed by filesystem metadata. Its creation was not confirmed by the collected Sysmon telemetry.

## 11. Confirmed Observations

- Sysmon and Wazuh agent services were running.
- The Sysmon Operational channel was enabled.
- 21 process creation events were collected.
- Two `whoami.exe` executions were recorded.
- One `hostname.exe` execution was recorded.
- Two `example.com` DNS queries were recorded with status 0.
- One OneDrive DNS query was recorded.
- One network connection from Zoho Mail to `103.103.197.132:443` was recorded.
- The controlled test file existed on disk.
- The test file did not appear in the filtered Event ID 11 results.

## 12. Investigation Leads

- Repeated Windows PowerShell process creation events with parent PID 9552 require parent-process identification and command-line review.
- The Sysmon file-creation configuration should be reviewed to understand why the controlled file was not captured.
- Additional investigation would be needed to determine whether any DNS activity resulted in a corresponding network connection.

## 13. Limitations

- The first collection attempt had no valid start time.
- The final collection used a new window of approximately 96 seconds.
- The event collection included unrelated background activity.
- The controlled file creation was not confirmed by Sysmon Event ID 11.
- Only one network event was collected.
- The available output does not establish malicious activity.

## 14. Conclusion

The investigation successfully reconstructed a short sequence of endpoint activity using four Sysmon event types.

Process creation and DNS activity provided useful evidence of the controlled commands. The network event was attributed to Zoho Mail, while the file creation test exposed a telemetry gap.

The investigation did not establish malicious behaviour. The repeated PowerShell process activity and missing file-creation telemetry remain areas for further examination.
