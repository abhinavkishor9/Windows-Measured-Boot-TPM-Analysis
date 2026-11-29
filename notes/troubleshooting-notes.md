# Lab 149 — Troubleshooting Notes

## 1. Measured Boot Utility Availability

### Observation

The investigation checked for:

- `TBSLogGenerator.exe`
- `PCPTool.exe`

Neither command was available through `Get-Command`.

The attempted Windows Kits path was:

`C:\Program Files (x86)\Windows Kits\10\Hardware Lab Kit\Tests\amd64\NTTEST\BASETEST\ngscb`

The path did not exist.

### Resolution

The investigation used the native Windows TPM diagnostic utility instead.

Running:

```powershell
tpmtool
```

displayed the available commands, including:

- GETDEVICEINFORMATION
- GATHERLOGS
- DRIVERTRACING
- COMPAREPCR
- PRINTPCR

The absence of the optional Windows Kits utilities did not prevent collection of the available Windows Measured Boot artifacts.

## 2. Measured Boot Directory

### Observation

The Measured Boot directory was available at:

`C:\Windows\Logs\MeasuredBoot`

The directory contained three JSON files and three LOG files.

### Resolution

The files were copied into:

`C:\DFIR-Lab149\measurements\original-logs`

The original files were retained separately from analysis outputs.

## 3. TPM and Firmware Information

### Observation

The investigation required separate collection of TPM status, TPM specification, Secure Boot status, and firmware type.

### Resolution

The following native Windows commands were used:

```powershell
Get-Tpm | Format-List *
```

```powershell
Get-CimInstance `
    -Namespace "root\CIMv2\Security\MicrosoftTpm" `
    -ClassName Win32_Tpm |
    Format-List *
```

```powershell
Confirm-SecureBootUEFI
```

```powershell
Get-ComputerInfo |
    Select-Object BiosFirmwareType
```

The collected outputs reported TPM 2.0, TPM ready, UEFI firmware, and Secure Boot enabled.

## 4. PowerShell Export Warning

### Observation

PowerShell displayed the warning:

`Parameter 'NoTypeInformation' is obsolete.`

This appeared when exporting CSV files using `Export-Csv -NoTypeInformation`.

### Explanation

In the PowerShell version used for this lab, the parameter is obsolete and has no effect.

### Resolution

The warning did not prevent CSV creation.

The files were checked after export to verify that the expected artifacts existed.

## 5. Timestamp Parsing

### Observation

The event CSV timestamps used this format:

`30-10-2026 12:17:03`

This represents:

`dd-MM-yyyy HH:mm:ss`

Scripts using automatic date parsing produced warnings during timeline generation.

### Resolution

The timestamp format was identified from the actual CSV output.

A manual component-based parser was used to extract the day, month, year, hour, minute, and second before constructing the DateTime object.

The resulting timeline was exported to:

`analysis\boot-event-timeline.csv`

The timeline should be validated against the original event CSVs before being treated as final evidence.

## 6. Event Provider and Channel Discovery

### Observation

The provider discovery and channel discovery commands returned different information.

The provider inventory identified:

- Microsoft-Windows-Kernel-Boot
- Microsoft-Windows-TPM-WMI
- TPM

The channel inventory identified:

`Microsoft-Windows-Kernel-Boot/Operational`

### Explanation

A provider and an event channel are different Windows logging concepts.

A provider can write events to one or more channels. The presence of a provider does not mean that every related channel is enabled or populated.

### Resolution

The investigation preserved both inventories separately:

- `baseline\boot-event-providers.csv`
- `baseline\boot-event-channels.csv`

## 7. TPM Attestation Failure

### Observation

TPM-WMI Event ID 1040 reported that the endpoint was not expected to pass attestation.

Event ID 1041 reported:

`HealthStatus: Cannot be attested`

The detailed health checks showed that:

- TPM was present.
- TPM met the minimum version.
- TPM was responsive.
- TCG log was found.
- PCRs matched the TCG log.
- Attestation certificate availability was false.

### Interpretation

The evidence points to an attestation health-check failure involving unavailable certificate material.

It does not establish that the TPM itself was absent or nonfunctional.

It also does not independently establish boot tampering.

## 8. Wazuh Query Field Mapping

### Observation

Earlier searches using:

`win.system.eventID`

did not return the expected Lab 149 results.

A Wazuh Discover document was inspected directly.

The actual field shown was:

`data.win.system.eventID`

The inspected document was a Sysmon Event ID 1 Process Create event.

### Resolution

Use the field path confirmed in Discover:

```text
data.win.system.eventID
```

A targeted Lab 149 search can use:

```text
agent.id:001 AND (data.win.system.eventID:82 OR data.win.system.eventID:292 OR data.win.system.eventID:85 OR data.win.system.eventID:80 OR data.win.system.eventID:51 OR data.win.system.eventID:45 OR data.win.system.eventID:30 OR data.win.system.eventID:27 OR data.win.system.eventID:25 OR data.win.system.eventID:238 OR data.win.system.eventID:20 OR data.win.system.eventID:32 OR data.win.system.eventID:18 OR data.win.system.eventID:153 OR data.win.system.eventID:1808 OR data.win.system.eventID:1025 OR data.win.system.eventID:1282 OR data.win.system.eventID:1040 OR data.win.system.eventID:1041)
```

### Important limitation

This query uses the observed event ID field mapping and the event IDs found in the local CSV exports.

It does not guarantee that those events exist in the Wazuh archive.

If no results appear, verify whether the relevant Windows events were collected and forwarded to Wazuh. Do not assume that a local CSV export automatically means that the same records were indexed.

## 9. OpenSearch Discover Internal Server Error

### Observation

Discover returned:

```text
null_pointer_exception

Cannot invoke "org.opensearch.search.aggregations.InternalAggregations.getSerializedSize()"
because "reducePhase.aggregations" is null
```

### Investigation

Discover was tested with an empty search query.

Events were displayed successfully when the query was cleared.

This indicates that basic document retrieval was working during the test.

The failure therefore appeared during a particular search or aggregation-related operation rather than preventing all access to the archive index.

### Handling

- Clear the search query to restore the working view.
- Avoid unnecessary visualizations and aggregations during initial event validation.
- Inspect individual documents before building a dashboard.
- Use the actual field mappings displayed in Discover.
- Avoid deleting indices or changing index mappings without evidence of a specific problem.

## 10. Operating System Baseline Discrepancy

### Observation

The collected host baseline reported:

`WindowsProductName: Windows 10 Pro`

The OS build was reported as:

`26200`

The lab environment has otherwise been identified as Windows 11 Pro.

### Handling

Preserve the original output.

Recheck the endpoint's current operating-system identification before publishing a definitive operating-system description.

Do not silently replace the value in the original evidence file.

## 11. Evidence Preservation

The following practices were maintained:

- Original Measured Boot files were copied into a separate evidence directory.
- CSV exports were kept separate from analysis outputs.
- SHA256 hashes were generated.
- Original evidence was not intentionally modified during analysis.
- Unresolved findings were documented separately from confirmed observations.

## 12. Troubleshooting Conclusion

The main difficulties encountered were optional utility availability, PowerShell timestamp parsing, differences between provider and channel discovery, Wazuh field mapping, and Discover aggregation errors.

The investigation was able to continue using native Windows tools and preserved artifacts.

The remaining Wazuh task is to establish whether the locally collected TPM and Kernel-Boot records are actually present in the indexed archive data.
