# Troubleshooting Notes – Endpoint Timeline Investigation

## 1. Start-Time Variable Was Null

### Problem

The duration calculation failed:

```powershell
$EndTime - $StartTime
```

PowerShell returned:

`Cannot find an overload for "op_Subtraction" and the argument count: "2".`

Further inspection showed that `$StartTime` was null.

The expected file was also missing:

`analysis\start-time.txt`

### Cause

The original start-time initialization had not been executed successfully in the active PowerShell session.

### Resolution

A new collection window was initialized:

```powershell
$StartTime = Get-Date

$StartTime |
Out-File "$BasePath\analysis\start-time.txt"
```

After the controlled activities, the end time was recorded:

```powershell
$EndTime = Get-Date

$EndTime |
Out-File "$BasePath\analysis\end-time.txt"

$Duration = $EndTime - $StartTime

Write-Host "Investigation duration: $Duration"
```

The successful collection window was 08:50:17–08:51:53.

**Lesson:** Initialize and save the start time before generating controlled activity. Keep the same PowerShell session open until the collection window is complete.

## 2. Original Collection Window Could Not Be Recovered

### Problem

The original start-time file did not exist, and PowerShell history did not contain the original initialization command.

### Resolution

A new investigation window was started instead of guessing the original timestamp.

The first attempt's end time was retained as an incomplete attempt and was not used for the successful collection.

**Lesson:** Never substitute an arbitrary timestamp when reconstructing an investigation window.

## 3. Test File Was Not Found in Sysmon Event ID 11

### Problem

The test file existed, but the following query returned no matching event:

```powershell
$FileTimeline |
Where-Object {
    $_.TargetFilename -like "*timeline-test.txt*"
}
```

### Observed Evidence

- File existed on disk.
- File size was 49 bytes.
- Creation time was 08:45:50.
- Last modified time was 08:51:05.
- 18 Event ID 11 records were collected.
- No matching `timeline-test.txt` record was returned.

### Possible Explanation

Sysmon event collection depends on the active configuration.

The displayed Sysmon configuration showed separate rules for `FileCreateTime` and `FileCreate`. These event types are not interchangeable.

The active FileCreate rules did not establish that this specific test path would be included.

### Lesson

A file's existence does not prove that Sysmon recorded its creation.

Review the active FileCreate configuration and validate event capture before drawing conclusions.

## 4. Repeated PowerShell Process Events

### Observation

Multiple Windows PowerShell process events appeared at approximately five-second intervals.

The displayed events shared parent PID 9552.

### Investigation Approach

Identify the parent process:

```powershell
$ProcessTimeline |
Where-Object {
    $_.ProcessId -eq "9552"
} |
Format-List *
```

Note that this query searches for a process creation event with PID 9552. If the parent was created before the collection window, it may not appear.

You can also inspect the raw event XML for parent process details.

### Lesson

Repeated process execution should be investigated using parent-process identity, command lines and surrounding events. Frequency alone does not establish malicious behaviour.

## 5. DNS and Network Events Did Not Match

### Observation

The investigation recorded:

- Two `example.com` DNS queries from PowerShell.
- One OneDrive DNS query.
- One network connection from Zoho Mail.

### Explanation

The network connection was not attributed to the PowerShell process that generated the `example.com` DNS queries.

A DNS query and a network connection must not be treated as related simply because they occurred close together.

### Lesson

Use process identity, timestamps and destination information to establish a relationship.

## 6. PowerShell Export-Csv Warning

### Problem

PowerShell 7.7.1 displayed:

`Parameter 'NoTypeInformation' is obsolete.`

### Explanation

In current PowerShell, CSV export does not include type information by default. The parameter is obsolete and has no effect.

### Resolution

Use:

```powershell
$Data |
Export-Csv "output.csv"
```

The warning did not prevent the CSV files from being created.

## 7. Evidence Inventory and Hash Export

The inventory and hash files were created successfully.

The final directory listing showed non-zero file sizes for both:

- `analysis\evidence-inventory.csv`
- `analysis\evidence-hashes.csv`

The files should still be reviewed before using them as a formal evidence manifest.

## 8. General Investigation Lessons

- Save collection timestamps before generating activity.
- Use a short, controlled collection window.
- Preserve original event exports.
- Check the active Sysmon configuration.
- Distinguish filesystem evidence from Sysmon telemetry.
- Do not associate DNS and network events without supporting evidence.
- Identify parent processes before interpreting repeated child processes.
- Treat unusual activity as an investigation lead until validated.
