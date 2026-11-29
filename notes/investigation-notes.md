# Lab 149 — Investigation Notes

## 1. Investigation Overview

The investigation examined Windows Measured Boot, TPM configuration, Secure Boot, boot-related Windows events, PCR configuration, and TPM attestation health checks.

The endpoint used for the investigation was:

`DESKTOP-9MMM37V`

The working directory was:

`C:\DFIR-Lab149`

The collected artifacts were separated into baseline, events, measurements, analysis, evidence, and logs directories.

## 2. Host Baseline

The collected host baseline reported:

| Attribute | Observed value |
|---|---|
| Computer name | DESKTOP-9MMM37V |
| Windows product name | Windows 10 Pro |
| Windows version | 2009 |
| OS build | 26200 |
| Architecture | 64-bit |
| Firmware type | UEFI |

The reported Windows product name should be verified against the endpoint's current system information before final publication because it differs from the Windows 11 Pro identification used elsewhere in the lab environment.

## 3. TPM Configuration

The collected `Get-Tpm` output reported:

| Attribute | Result |
|---|---|
| TPM present | True |
| TPM ready | True |
| TPM enabled | True |
| TPM activated | True |
| TPM owned | True |
| TPM restart pending | False |
| TPM locked out | False |
| Manufacturer | STM |
| Manufacturer version | 1.258.0.0 |

The CIM query for `Win32_Tpm` reported:

- TPM specification: 2.0
- Manufacturer ID text: STM
- Manufacturer version: 1.258.0.0

These findings establish that Windows reported an available and ready TPM during collection.

## 4. Secure Boot and Firmware

The collected output reported:

```text
Secure Boot: True
BiosFirmwareType: Uefi
```

This confirms that Secure Boot was enabled according to the collected Windows output.

It does not independently establish that every boot component or firmware measurement was trustworthy.

## 5. Event Provider Discovery

The investigation identified the following providers:

| Provider | Available log links |
|---|---|
| Microsoft-Windows-Kernel-Boot | System, Kernel-Boot Analytic, Kernel-Boot Operational |
| Microsoft-Windows-TPM-WMI | System |
| TPM | System |

The channel inventory also identified:

`Microsoft-Windows-Kernel-Boot/Operational`

The channel was enabled and reported 257 records at the time of collection.

The discovered provider and channel information was preserved in:

- `baseline\boot-event-providers.csv`
- `baseline\boot-event-channels.csv`

## 6. Windows Event Collection

The investigation collected two event exports:

- `events\boot-tpm-events.csv`
- `events\system-boot-tpm-events.csv`

The collected records included events from:

- Microsoft-Windows-Kernel-Boot
- Microsoft-Windows-TPM-WMI
- TPM

### Relevant Kernel-Boot events

Observed event IDs included:

- 82
- 292
- 85
- 80
- 51
- 45
- 30
- 27
- 25
- 238
- 20
- 32
- 18
- 153

Event ID 292 contained the message:

`Failed to update the SBAT value in FW.`

This is an observed firmware-related error message. Its cause and security significance were not established by the event text alone.

### Relevant TPM-WMI events

Observed TPM-WMI event IDs included:

- 1040
- 1041
- 1282
- 1025
- 1808

The records showed repeated TPM and attestation-related activity across multiple dates.

## 7. Attestation Health Findings

TPM-WMI Event ID 1040 reported:

`Pre-attestation health checks confirm a critical component has failed, and the device is not expected to pass attestation.`

The event referenced:

`C:\Windows\Logs\MeasuredBoot\0000000479-0000000000.json`

Event ID 1041 provided detailed health-check information.

The reported health status was:

`Cannot be attested`

### Required checks

| Health check | Observed value | Desired value |
|---|---|---|
| TpmPresent | True | True |
| TpmMeetsMinimumVersion | True | True |
| TpmIsResponsive | True | True |
| AttestationCertIsAvailable | False | True |
| TcgLogFound | True | True |

### Expected checks

| Health check | Observed value |
|---|---|
| PcrsMatchTcgLog | True |

### Informational checks

| Health check | Observed value |
|---|---|
| SecureBootEnabled | True |
| VirtualSecureMemory | False |
| SecureCorePCCompliant | False |
| MostRecentBootTcgLogFoundInFileSystem | True |
| CurrentTcgLogFoundInFileSystem | True |
| EkCertRsa2048IsAvailable | False |
| EkCertEccP256IsAvailable | False |
| EkCertEccP384IsAvailable | False |
| WindowsAikCertRsa2048IsAvailable | False |
| WindowsAikCertEccP256IsAvailable | False |
| WindowsAikCertEccP384IsAvailable | False |

### Interpretation

The collected results show that TPM presence, minimum version, responsiveness, TCG log availability, and PCR-to-TCG-log matching were reported as successful.

However, the required attestation certificate availability check failed.

Several additional certificate availability checks were also reported as false.

The endpoint therefore reported that it could not be attested. The available evidence does not establish malicious boot modification.

## 8. Measured Boot File Examination

The source directory was:

`C:\Windows\Logs\MeasuredBoot`

The investigation copied the available files into:

`C:\DFIR-Lab149\measurements\original-logs`

The collected files were:

| File | Size |
|---|---:|
| 0000000477-0000000000.json | 2,932 bytes |
| 0000000477-0000000000.log | 115,112 bytes |
| 0000000478-0000000000.json | 2,932 bytes |
| 0000000478-0000000000.log | 115,112 bytes |
| 0000000479-0000000000.json | 2,932 bytes |
| 0000000479-0000000000.log | 115,112 bytes |

The three JSON files had identical SHA256 values in the collected hash inventory.

The three LOG files had different SHA256 values.

This observation was retained without assuming that identical JSON hashes mean the corresponding boot sessions were identical in every respect.

## 9. PCR Configuration

The registry path examined was:

`HKLM:\SYSTEM\CurrentControlSet\Control\IntegrityServices`

The collected values were:

| Registry value | Result |
|---|---:|
| TPMActivePCRBanks | 2 |
| TPMDigestAlgID | 11 |

The results were preserved in:

- `measurements\pcr-bank-status.txt`
- `analysis\pcr-configuration.csv`

## 10. Timeline and Evidence Integrity

The investigation generated:

- `analysis\boot-event-summary.csv`
- `analysis\system-boot-event-summary.csv`
- `analysis\boot-event-timeline.csv`
- `evidence\artifact-hashes.csv`

The event timeline was constructed from the exported event timestamps, providers, IDs, record identifiers, and source files.

SHA256 hashes were generated for the collected artifacts to support integrity verification.

## 11. Wazuh Findings

Wazuh Discover was used to examine events from the endpoint.

The inspected document showed:

| Field | Value |
|---|---|
| Computer | DESKTOP-9MMM37V |
| Channel | Microsoft-Windows-Sysmon/Operational |
| Event ID | 1 |
| Event type | Process Create |
| Agent ID | 001 |

The document was a Sysmon event, not a Lab 149 TPM or Kernel-Boot event.

The actual indexed event ID field observed in Discover was:

`data.win.system.eventID`

This differs from the previously assumed field:

`win.system.eventID`

The corrected field mapping should be used for subsequent Lab 149 searches.

The presence of endpoint Sysmon events does not prove that the locally collected TPM and Kernel-Boot events were forwarded to Wazuh.

## 12. Assessment

### Confirmed observations

- Windows reported that TPM was present and ready.
- TPM specification was reported as 2.0.
- Secure Boot was enabled.
- Firmware type was UEFI.
- Measured Boot JSON and LOG files were present.
- Kernel-Boot and TPM-WMI events were collected.
- TPM-WMI Event ID 1040 reported an attestation failure.
- Event ID 1041 contained detailed health-check results.
- PCR-to-TCG-log matching was reported as successful.
- Attestation certificate availability was reported as false.

### Unresolved questions

- Why were the required attestation certificates unavailable?
- What caused the Kernel-Boot SBAT firmware update error?
- Are all collected TPM and Kernel-Boot events forwarded to Wazuh?
- Why do the collected baseline operating-system details require reconciliation?

### Final assessment

The endpoint showed evidence of an operational TPM and enabled Secure Boot, while Windows attestation health checks reported that the device could not be attested.

The evidence supports further investigation into attestation certificate availability and firmware-related event messages. It does not independently establish boot compromise or malicious tampering.
