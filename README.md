# Endpoint Timeline Investigation

## Overview

This lab focuses on reconstructing Windows endpoint activity using Sysmon telemetry and PowerShell.

Instead of examining individual security events in isolation, the investigation combines process creation, file creation, network connection and DNS query events into a chronological timeline.

The objective is to understand how endpoint activities can be connected through timestamps, process IDs, Process GUIDs and executable paths.

## Lab Environment

| Component | Details |
|---|---|
| Hostname | DESKTOP-9MMM37V |
| Operating System | Windows Pro (reported by Get-ComputerInfo) |
| OS Build | 26200 |
| PowerShell | 7.7.1 |
| Sysmon | 15.21 |
| Sysmon Service | Running |
| Wazuh Agent | Running |
| Event Channel | Microsoft-Windows-Sysmon/Operational |
| Investigation Date | 17 December 2026 |

## Investigation Scope

The investigation used four Sysmon event types:

| Event ID | Event | Purpose |
|---|---|---|
| 1 | Process Creation | Identify executed processes and parent-child relationships |
| 3 | Network Connection | Examine outbound network connections |
| 11 | File Create | Examine file creation activity |
| 22 | DNS Query | Identify DNS requests and originating processes |

## Controlled Activities

The following activities were performed:

- Created `timeline-test.txt` in the lab evidence directory.
- Executed `whoami.exe` and `whoami /all`.
- Queried `example.com` using `Resolve-DnsName`.
- Retrieved running process information using `Get-Process`.
- Executed `hostname.exe`.
- Collected Sysmon telemetry for the investigation window.

## Investigation Window

The successful collection window was:

- Start: 17 December 2026, 08:50:17
- End: 17 December 2026, 08:51:53
- Duration: Approximately 1 minute 36 seconds

The original attempt had a missing `$StartTime` variable. A new collection window was initialized before the final event collection.

## Event Collection Results

| Sysmon Event ID | Event Type | Events Collected |
|---|---|---:|
| 1 | Process Creation | 21 |
| 3 | Network Connection | 1 |
| 11 | File Create | 18 |
| 22 | DNS Query | 3 |
| | **Total** | **43** |

These counts represent all matching events in the collection window, including background system and application activity.

## Key Findings

### 1. Process Creation

- 21 process creation events were collected.
- Two `whoami.exe` executions were recorded.
- One `hostname.exe` execution was recorded.
- Multiple Windows PowerShell processes appeared at approximately five-second intervals.
- The repeated PowerShell process events shared parent PID 9552 in the displayed process review.

The parent process identity and purpose were not established from the available output. This remains an investigation lead.

### 2. DNS Activity

Three DNS events were recorded:

- `example.com` – two queries from PowerShell 7.7.1.
- `my.microsoftpersonalcontent.com` – one query from OneDrive.

The `example.com` queries returned status `0`, indicating successful DNS query processing.

### 3. Network Activity

One network connection event was collected:

- Process: Zoho Mail - Desktop.exe
- Destination IP: `103.103.197.132`
- Destination port: `443`

The available evidence does not establish a relationship between this connection and the controlled `example.com` DNS queries.

### 4. File Activity

- 18 Sysmon Event ID 11 events were collected.
- The controlled test file existed on disk.
- A search for `timeline-test.txt` in the collected file events returned no matching record.

The filesystem evidence confirms the file's existence, but Sysmon Event ID 11 did not confirm its creation during this collection.

## Evidence and Output Files

The lab generated:

- Original Sysmon event exports in XML.
- Individual process, network, file and DNS timelines in CSV.
- A consolidated endpoint timeline.
- An event summary.
- An evidence inventory.
- A SHA256 hash inventory.
- Investigation start and end timestamps.

## Important Limitations

- The initial collection attempt had a missing start-time variable.
- The successful collection used a new, explicitly recorded time window.
- The controlled test file's creation event was not found in Sysmon Event ID 11.
- The network connection belonged to Zoho Mail, not an established controlled test connection.
- The repeated PowerShell activity requires additional parent-process investigation.
- Event counts include background activity.
- The Sysmon configuration determines which events are captured.

## Conclusion

This lab demonstrated how Sysmon telemetry can be combined into a chronological endpoint timeline.

The investigation successfully collected 43 events across four Sysmon event types. It confirmed the two `whoami.exe` executions, the DNS queries for `example.com`, and a network connection initiated by Zoho Mail.

It also demonstrated an important investigation principle: filesystem activity, process activity, DNS queries and network connections must be independently verified before they are correlated.

No malicious activity was confirmed during this exercise.


## Disclaimer

This investigation was conducted in a controlled Windows environment using harmless commands and test files. No malware was deployed and no security protections were intentionally disabled.
