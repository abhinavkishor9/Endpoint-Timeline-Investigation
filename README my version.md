# Endpoint-Timeline-Investigation
## Overview
### 1. What Is Endpoint Timeline Investigation?

Endpoint timeline investigation is the process of reconstructing activities on a computer in chronological order using endpoint telemetry and security logs.

Instead of analysing events individually, an analyst combines different event types to understand what happened, when it happened, which processes were involved and whether separate activities are related.

For example:

| Time | Activity | Sysmon Event |
|---|---|---|
| 09:30:01 | PowerShell started | Event ID 1 |
| 09:30:05 | A file was created | Event ID 11 |
| 09:30:08 | DNS query performed | Event ID 22 |
| 09:30:10 | Network connection initiated | Event ID 3 |

Together, these events may help reconstruct an endpoint activity sequence. However, matching timestamps alone does not prove that they belong to the same activity.

### 2. Sysmon Events Used

| Event ID | Event | Investigation Purpose |
|---|---|---|
| 1 | Process Creation | Identify executable, command line and parent process |
| 3 | Network Connection | Identify network connections initiated by processes |
| 11 | File Create | Identify file creation activity |
| 22 | DNS Query | Identify DNS requests and originating processes |

The availability of these events depends on the active Sysmon configuration.

### 3. Important Event Fields

- `TimeCreated`: Timestamp of the event.
- `ProcessId`: Identifier of the process.
- `ProcessGuid`: Unique identifier assigned by Sysmon to a process instance.
- `Image`: Executable path.
- `ParentProcessId`: Parent process identifier.
- `ParentProcessGuid`: Parent process GUID.
- `ParentImage`: Parent executable path.
- `CommandLine`: Command used to launch a process.
- `TargetFilename`: File associated with a file creation event.
- `DestinationIp`: Remote IP address.
- `DestinationPort`: Remote port.
- `QueryName`: Requested DNS name.
- `QueryStatus`: DNS query status.

### 4. Why Process GUID Matters

Windows can reuse process IDs after a process terminates.

For example, one process may use PID 4500 and terminate. A later process may receive the same PID.

The PID alone is therefore not always sufficient to identify a specific process instance.

Sysmon assigns a Process GUID, which provides a stronger identifier for correlating process activity.

### 5. Event Correlation

Event correlation means connecting events using attributes such as:

- Process GUID.
- Process ID.
- Parent process information.
- Executable path.
- Timestamps.
- Destination IP and port.
- File path.

For example, if a PowerShell process creates a file and performs a DNS query, the process identifiers can help establish whether the activities belong to the same process.

Correlation should be supported by evidence, not assumptions.

### 6. DNS Activity Versus Network Activity

A DNS query records a request to resolve a domain name.

A network connection records an attempted connection between endpoints.

These are different activities.

A DNS query does not prove that a network connection followed. Likewise, a network connection does not necessarily require a new DNS query during the same collection window.

Process identity and destination information help establish whether the events are related.

### 7. Filesystem Evidence Versus Sysmon Evidence

A file may exist on disk even when the corresponding Sysmon Event ID 11 record is unavailable.

Possible reasons include:

- The event was outside the collection window.
- The active Sysmon configuration did not include the relevant activity.
- The event was filtered or excluded.
- The event log did not retain the required record.

Filesystem metadata and Sysmon telemetry should therefore be treated as separate evidence sources.

### 8. Building an Investigation Timeline

A basic timeline investigation involves:

1. Defining a collection window.
2. Generating or identifying endpoint activity.
3. Collecting relevant event types.
4. Extracting event fields.
5. Normalizing and sorting timestamps.
6. Correlating process and activity identifiers.
7. Recording confirmed observations and unresolved leads.

A consolidated timeline makes it easier to see the sequence of activity and identify areas requiring further investigation.

### 9. Evidence-Based Investigation

An analyst should distinguish between:

- **Confirmed:** Directly supported by collected evidence.
- **Investigation lead:** Requires additional examination.
- **Unknown:** Available evidence is insufficient.

Unusual process names, repeated execution or unfamiliar network destinations do not automatically indicate malicious activity.

### 10. Key Takeaway

Endpoint timeline investigation is about connecting evidence to reconstruct activity.

Sysmon provides useful process, file, network and DNS telemetry, while PowerShell helps collect, filter and organize that information.

The quality of an investigation depends not only on the events collected, but also on accurate timestamps, reliable correlation and disciplined interpretation.


This lab focuses on reconstructing Windows endpoint activity using Sysmon telemetry and PowerShell.

Instead of examining individual security events in isolation, the investigation combines process creation, file creation, network connection and DNS query events into a chronological timeline.

The objective is to understand how endpoint activities can be connected through timestamps, process IDs, Process GUIDs and executable paths.

## Lab Objectives

### Primary Objective

Develop practical skills in reconstructing Windows endpoint activity by collecting and correlating Sysmon telemetry into a chronological investigation timeline.

### Specific Objectives

#### 1. Endpoint Readiness

- Verify that Sysmon and the Wazuh agent are running.
- Confirm that the Sysmon Operational event channel is enabled.
- Review the active Sysmon configuration.

#### 2. Controlled Activity Generation

- Create a harmless test file.
- Execute Windows utilities.
- Perform a DNS lookup.
- Generate additional process activity.

#### 3. Event Collection

Collect the following Sysmon event types:

- Event ID 1 – Process Creation.
- Event ID 3 – Network Connection.
- Event ID 11 – File Create.
- Event ID 22 – DNS Query.

Preserve the original event records for further examination.

#### 4. Event Parsing and Timeline Construction

- Extract relevant fields from Sysmon event XML.
- Convert event records into readable CSV files.
- Combine individual event categories.
- Sort events chronologically.

#### 5. Process Investigation

- Identify process execution records.
- Examine parent-child relationships.
- Understand the difference between PID and Process GUID.
- Investigate repeated or unexpected process activity.

#### 6. File, DNS and Network Investigation

- Compare filesystem metadata with Sysmon file events.
- Identify DNS queries and their originating processes.
- Review network destinations and ports.
- Determine whether available evidence supports event correlation.

#### 7. Evidence Management

- Preserve XML event exports.
- Generate CSV timelines.
- Create an evidence inventory.
- Generate SHA256 hashes for collected files.

#### 8. Investigation Documentation

- Record the collection window.
- Summarize event counts.
- Document confirmed observations.
- Identify unresolved investigation leads.
- Explain collection limitations.

### Expected Learning Outcomes

After completing this lab, the learner should be able to:

- Collect relevant Sysmon telemetry using PowerShell.
- Extract useful information from event XML.
- Construct a chronological endpoint timeline.
- Identify process relationships using PIDs and Process GUIDs.
- Examine file, DNS and network activity.
- Recognize gaps between filesystem evidence and endpoint telemetry.
- Document findings without making unsupported assumptions.

### Success Criteria

The lab is considered complete when the original event exports, individual event timelines, consolidated timeline, event summary, evidence inventory and investigation notes have been generated and reviewed.

## Lab Scenario

### Scenario

You are working as a SOC analyst responsible for investigating endpoint activity on a Windows workstation.

A short investigation window has been selected to observe process execution, file activity, DNS requests and network connections.

Your task is to collect endpoint telemetry and reconstruct the sequence of activities using Sysmon and PowerShell.

### Investigation Context

The workstation is running Windows with Sysmon installed and its event collection channel enabled.

You have access to:

- Sysmon process creation events.
- File creation events.
- Network connection events.
- DNS query events.
- PowerShell for collecting and analysing event records.

The investigation does not require access to the Wazuh dashboard.

### Activities to Investigate

During the exercise, the analyst performs controlled actions:

- Creates a test file in the lab evidence directory.
- Executes `whoami.exe` and `hostname.exe`.
- Performs a DNS lookup for `example.com`.
- Reviews running processes.

The analyst then collects the corresponding Sysmon event types and builds a consolidated timeline.

### Investigation Challenges

The collected telemetry may contain background activity from normal applications and Windows processes.

The analyst must distinguish controlled test activity from unrelated endpoint events.

The investigation also includes two practical challenges:

1. The initial collection attempt has a missing start-time variable, requiring a new, correctly documented collection window.
2. The controlled test file exists on disk, but no matching Event ID 11 record is found in the collected file events.

These challenges require the analyst to validate timestamps, review Sysmon configuration and distinguish filesystem evidence from endpoint telemetry.

### Expected Analyst Approach

The analyst should:

1. Verify endpoint monitoring services.
2. Establish a valid collection window.
3. Generate controlled activity.
4. Collect the four Sysmon event types.
5. Parse and sort the event records.
6. Correlate events using process identifiers and timestamps.
7. Investigate unexpected or incomplete telemetry.
8. Document findings and limitations.

### Expected Outcome

The analyst should produce a chronological endpoint timeline supported by collected Sysmon evidence.

The final investigation should clearly distinguish confirmed activity, background application events, unresolved leads and telemetry gaps.

The objective is not to label every unusual event as malicious. It is to reconstruct what happened and explain what the available evidence can and cannot establish.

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

