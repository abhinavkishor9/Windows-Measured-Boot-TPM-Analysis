# Lab 149 — Investigation Timeline

## 1. Historical Boot and TPM Activity

The following timeline is reconstructed from the collected Windows event exports.

It represents the timestamps recorded in the source event data, not the time at which the analyst later copied or processed the files.

| Date and time | Provider | Event ID | Observation |
|---|---|---:|---|
| 30-10-2026 12:17:03 | Microsoft-Windows-Kernel-Boot | 82 | TCG log trace point reported success |
| 30-10-2026 12:17:03 | Microsoft-Windows-Kernel-Boot | 292 | SBAT firmware value update failed |
| 30-10-2026 12:17:03 | Microsoft-Windows-Kernel-Boot | 85 | Master Key Array package status recorded |
| 30-10-2026 12:17:03 | Microsoft-Windows-Kernel-Boot | 80 | FASR platform verification information recorded |
| 30-10-2026 12:17:03 | Microsoft-Windows-Kernel-Boot | 51 | VSM master encryption key provisioning information recorded |
| 01-11-2026 11:34:57 | Microsoft-Windows-Kernel-Boot | 82, 85, 80, 51, 45 | Boot-related events recorded |
| 01-11-2026 11:35:20 | Microsoft-Windows-TPM-WMI | 1040, 1041 | Pre-attestation health-check failure and detailed results |
| 01-11-2026 11:35:35 | Microsoft-Windows-TPM-WMI | 1282 | TBS device identifier generated |
| 01-11-2026 11:35:45 | Microsoft-Windows-TPM-WMI | 1025 | TPM provisioning completed |
| 01-11-2026 11:40:17 | Microsoft-Windows-TPM-WMI | 1808 | Secure Boot CA/key update information recorded |
| 06-11-2026 07:07:05 | Microsoft-Windows-Kernel-Boot | 82, 85, 80, 51, 45 | Boot-related events recorded |
| 06-11-2026 07:07:27 | Microsoft-Windows-TPM-WMI | 1040, 1041 | Pre-attestation health-check events recorded |
| 06-11-2026 07:07:56 | Microsoft-Windows-TPM-WMI | 1282 | TBS device identifier generated |
| 06-11-2026 07:07:58 | Microsoft-Windows-TPM-WMI | 1025 | TPM provisioning event recorded |
| 06-11-2026 07:12:28 | Microsoft-Windows-TPM-WMI | 1808 | Secure Boot CA/key update information recorded |
| 12-11-2026 12:26:06 | Microsoft-Windows-Kernel-Boot | 82, 85, 80, 51, 45 | Boot-related events recorded |
| 12-11-2026 12:26:28 | Microsoft-Windows-TPM-WMI | 1040, 1041 | Pre-attestation health-check events recorded |
| 12-11-2026 15:36:34 | Microsoft-Windows-Kernel-Boot | 82, 85, 80, 51, 45 | Additional boot-related events recorded |
| 12-11-2026 15:39:05 | Microsoft-Windows-Kernel-Boot | 82, 292, 85, 80, 51 | SBAT firmware update error recorded again |
| 12-11-2026 15:40:08 | Microsoft-Windows-Kernel-Boot | 82, 292, 85, 80, 51 | SBAT firmware update error recorded again |
| 26-11-2026 15:24:38 | Microsoft-Windows-Kernel-Boot | 82, 51, 45, 80, 85 | Boot-related events recorded |
| 26-11-2026 15:25:04 | TPM | 18 | TPM event recorded |
| 26-11-2026 15:25:20 | Microsoft-Windows-TPM-WMI | 1040, 1041 | Pre-attestation health-check events recorded |
| 26-11-2026 15:25:24 | Microsoft-Windows-TPM-WMI | 1282 | TBS device identifier generated |
| 26-11-2026 15:25:26 | Microsoft-Windows-TPM-WMI | 1025 | TPM provisioning event recorded |
| 26-11-2026 15:29:58 | Microsoft-Windows-TPM-WMI | 1808 | Secure Boot CA/key update information recorded |
| 28-11-2026 11:43:18 | Microsoft-Windows-Kernel-Boot | 85, 82, 80, 51, 45 and others | Boot-related events recorded |
| 28-11-2026 11:43:42 | TPM | 18 | TPM event recorded |
| 28-11-2026 11:43:54 | Microsoft-Windows-TPM-WMI | 1040, 1041 | Attestation failure and detailed health checks |
| 28-11-2026 11:44:00 | Microsoft-Windows-TPM-WMI | 1282 | TBS device identifier generated |
| 28-11-2026 11:44:02 | Microsoft-Windows-TPM-WMI | 1025 | TPM provisioning event recorded |
| 28-11-2026 11:48:40 | Microsoft-Windows-TPM-WMI | 1808 | Secure Boot CA/key update information recorded |

## 2. Measured Boot Artifact Collection

The Windows Measured Boot directory contained three JSON and three LOG files.

| Artifact | Recorded last-write time |
|---|---|
| 0000000477-0000000000.json | 23-11-2026 17:42:38 |
| 0000000477-0000000000.log | 23-11-2026 17:42:16 |
| 0000000478-0000000000.json | 26-11-2026 15:25:20 |
| 0000000478-0000000000.log | 26-11-2026 15:24:41 |
| 0000000479-0000000000.json | 28-11-2026 11:43:54 |
| 0000000479-0000000000.log | 28-11-2026 11:43:20 |

The files were copied into the Lab 149 evidence workspace on 29 November 2026.

## 3. Analyst Activity — 29 November 2026

### Baseline collection

The investigation established the host baseline and collected:

- Operating-system information
- Firmware type
- Secure Boot status
- TPM status
- TPM specification
- PowerShell version
- Time zone

### Provider and channel discovery

The analyst identified relevant TPM and boot providers and examined the available event channels.

### Event collection

Boot and TPM events were exported into CSV files.

### Measured Boot collection

The original JSON and LOG files were copied from the Windows Measured Boot directory into the lab workspace.

### PCR configuration

The registry values `TPMActivePCRBanks` and `TPMDigestAlgID` were collected.

### Analysis

Event summaries and a chronological boot-event timeline were generated.

### Evidence integrity

SHA256 hashes were generated for the collected artifacts.

### Wazuh validation

The analyst examined the endpoint's events in Wazuh Discover.

The inspected event was a Sysmon Event ID 1 Process Create record, not a Lab 149 TPM or Kernel-Boot event.

The actual indexed event ID field was identified as:

`data.win.system.eventID`

The Wazuh search therefore required correction before Lab 149 event availability could be established.

## 4. Key Timeline Assessment

The collected evidence shows repeated boot-related and TPM-related event activity between 30 October and 28 November 2026.

The most significant observations include:

- Repeated Kernel-Boot event sequences.
- Repeated Kernel-Boot Event ID 292 messages reporting failure to update the SBAT value in firmware.
- Repeated TPM-WMI Event IDs 1040 and 1041.
- TPM provisioning and TBS device identifier events.
- A 28 November attestation health-check result reporting `Cannot be attested`.
- Measured Boot files associated with multiple recorded sessions.

The timeline establishes when these events were recorded. It does not independently establish the cause of the attestation failures or prove that the boot environment was maliciously modified.
