# Lab 149 — Windows Measured Boot and TPM Analysis
## Overview

This lab investigates Windows Measured Boot and Trusted Platform Module (TPM) activity through native Windows artifacts, event logs, firmware security information, PCR configuration, and TPM diagnostic records.

The investigation focuses on understanding how Windows records boot integrity measurements, how TPM-related components participate in the boot process, and how attestation health checks report the system's ability to establish a trusted boot state.

The lab also examines the relationship between Secure Boot, UEFI firmware, TPM 2.0, Trusted Computing Group (TCG) logs, and Windows Measured Boot artifacts.

## Investigation Environment

| Component | Details |
|---|---|
| Endpoint | DESKTOP-9MMM37V |
| Operating System | Windows edition reported as Windows 10 Pro in the collected baseline |
| OS Build | 26200 |
| Architecture | 64-bit |
| Firmware | UEFI |
| Secure Boot | Enabled |
| TPM Specification | 2.0 |
| TPM Manufacturer | STM |
| TPM Firmware | 1.258.0.0 |
| PowerShell | 7.7.0 |
| SIEM | Wazuh |
| Wazuh Agent ID | 001 |
| Wazuh Manager | 192.168.174.128 |
| Wazuh Version | 4.13.1 |

## Lab Objectives

- Examine TPM presence, readiness, ownership, and specification.
- Verify UEFI firmware and Secure Boot status.
- Identify Windows event providers and channels relevant to boot integrity.
- Collect Kernel-Boot, TPM-WMI, and TPM events.
- Examine Windows Measured Boot log files.
- Review PCR bank configuration.
- Analyze TPM pre-attestation health checks.
- Build an event timeline across multiple boot sessions.
- Generate SHA256 hashes for collected evidence.
- Examine whether the collected Windows events are available in Wazuh.

## Evidence Sources

### Windows baseline artifacts

- Host operating system information
- TPM status
- TPM specification
- Secure Boot status
- Firmware type
- Relevant event providers
- Relevant event channels

### Windows event artifacts

- Microsoft-Windows-Kernel-Boot
- Microsoft-Windows-TPM-WMI
- TPM

### Measured Boot artifacts

The investigation collected the following files from:

`C:\Windows\Logs\MeasuredBoot`

- `0000000477-0000000000.json`
- `0000000477-0000000000.log`
- `0000000478-0000000000.json`
- `0000000478-0000000000.log`
- `0000000479-0000000000.json`
- `0000000479-0000000000.log`

### Analysis artifacts

- Boot event summaries
- System boot event summaries
- PCR configuration
- Boot event timeline
- Artifact SHA256 inventory

## Key Findings

### 1. TPM status

The collected TPM status reported:

- TPM present: True
- TPM ready: True
- TPM enabled: True
- TPM activated: True
- TPM owned: True
- TPM manufacturer: STM
- TPM specification: 2.0

### 2. Secure Boot and firmware

The collected baseline reported:

- Secure Boot: True
- Firmware type: UEFI

These results establish that Secure Boot was enabled at the time of collection.

### 3. PCR configuration

The collected registry configuration reported:

- `TPMActivePCRBanks`: 2
- `TPMDigestAlgID`: 11

These values were preserved in the PCR configuration artifacts.

### 4. Kernel-Boot events

The collected event records included Kernel-Boot events such as:

- Event ID 82
- Event ID 292
- Event ID 85
- Event ID 80
- Event ID 51
- Event ID 45

Event ID 292 reported:

`Failed to update the SBAT value in FW.`

This message was preserved as an event-level finding and requires interpretation in the context of the firmware and boot environment.

### 5. TPM-WMI attestation findings

The investigation identified TPM-WMI events:

- Event ID 1040
- Event ID 1041
- Event ID 1282
- Event ID 1025
- Event ID 1808

Event ID 1040 reported that pre-attestation health checks identified a critical component failure and that the device was not expected to pass attestation.

Event ID 1041 contained detailed health-check information.

The reported health status was:

`Cannot be attested`

The health-check data indicated:

- TPM present: True
- TPM meets minimum version: True
- TPM responsive: True
- TCG log found: True
- PCRs match TCG log: True
- Attestation certificate available: False
- Secure Boot enabled: True
- Virtual Secure Memory: False
- Secure Core PC compliant: False

The unavailable attestation certificate and other missing certificate checks are important findings. They should not be interpreted as proof of boot tampering.

### 6. Measured Boot artifacts

Three JSON files and three corresponding log files were collected from the Windows Measured Boot directory.

The three JSON files had identical SHA256 hashes in the collected evidence inventory. The three log files had different SHA256 hashes.

The original files were retained separately from the analysis outputs.

### 7. Wazuh investigation

Wazuh Discover was used to inspect endpoint events.

The inspected sample document showed:

- Agent endpoint: DESKTOP-9MMM37V
- Event channel: Microsoft-Windows-Sysmon/Operational
- Event ID: 1
- Event type: Process Create

This document was not a Lab 149 TPM or Kernel-Boot event.

The indexed Windows event field observed in Discover was:

`data.win.system.eventID`

This field mapping is important when constructing the Lab 149 Wazuh search.

The presence of general Sysmon events does not establish that the collected TPM and Kernel-Boot events were forwarded to Wazuh.

## Evidence Handling

The investigation preserved original Measured Boot logs and generated SHA256 hashes for collected artifacts.

The evidence structure separates:

- Baseline information
- Original Windows event exports
- Original Measured Boot files
- Analysis outputs
- Evidence integrity records

Original artifacts should not be modified during analysis.

## Limitations

- The collected Windows CSV files establish that the relevant events were available locally.
- The inspected Wazuh screenshot shows a Sysmon event, not a TPM or Kernel-Boot event.
- Successful forwarding and indexing of the Lab 149 events has not yet been established.
- The absence of an event in the inspected Wazuh results does not establish that the event never occurred.
- The TPM attestation findings describe the reported health-check state and do not independently prove malicious activity.
- The collected baseline reports Windows 10 Pro alongside OS build 26200. This discrepancy should be verified before publishing a definitive operating-system identification.

## Conclusion

Lab 149 demonstrates a practical Windows DFIR workflow for examining Measured Boot, TPM configuration, Secure Boot, PCR information, boot-related events, and attestation health checks.

The investigation identified a device that reported TPM readiness and Secure Boot enabled, while TPM-WMI attestation health checks reported that the device could not be attested because required certificate checks were unavailable.

The collected evidence provides a basis for further examination of Windows boot integrity and TPM attestation behavior without treating individual event messages as proof of compromise.
