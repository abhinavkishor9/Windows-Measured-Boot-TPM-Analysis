# Windows-Measured-Boot-TPM-Analysis
## Overview
### 1. Introduction

Windows Measured Boot is a security mechanism that records measurements of components involved in the system startup process.

These measurements help establish information about the boot environment, including firmware, boot components, and other elements involved in establishing system trust.

Measured Boot works alongside the Trusted Platform Module (TPM), which provides protected storage and cryptographic capabilities for platform integrity measurements.

The resulting information can be used by Windows security and attestation mechanisms to evaluate whether the boot environment meets expected security requirements.

### 2. Trusted Platform Module (TPM)

The TPM is a hardware-based security component that provides cryptographic functionality and protected storage.

It can be used for:

- Secure key storage
- Platform integrity measurements
- Cryptographic operations
- Platform attestation
- Supporting BitLocker and other Windows security features

TPM 2.0 is commonly used by modern Windows systems.

During this investigation, TPM status and specification information were collected using Windows PowerShell and CIM.

### 3. Secure Boot

Secure Boot is a UEFI firmware security feature that verifies the digital signatures of boot components before allowing them to execute.

Its purpose is to prevent unauthorized or untrusted boot components from loading during startup.

Secure Boot and Measured Boot are related but perform different functions:

- Secure Boot validates boot components before execution.
- Measured Boot records measurements of boot components and related platform activity.

A system can report Secure Boot enabled while still producing TPM attestation health-check failures.

### 4. Platform Configuration Registers (PCRs)

PCRs are registers inside the TPM used to hold measurements of platform state.

Measurements are extended into PCRs through cryptographic operations.

PCR values can represent information about the firmware and boot environment.

The PCR configuration collected in this lab reported:

- TPMActivePCRBanks: 2
- TPMDigestAlgID: 11

These values were preserved for further examination.

PCR values should be interpreted alongside the associated TCG event log. A PCR value by itself does not explain which boot component contributed to the measurement.

### 5. TCG Event Logs

The Trusted Computing Group event log records measurements associated with platform initialization and boot activity.

The log provides context for understanding how measurements were extended into PCRs.

Windows Measured Boot artifacts were collected from:

`C:\Windows\Logs\MeasuredBoot`

The lab preserved both JSON and LOG files for multiple boot sessions.

These files were retained as original evidence and hashed separately.

### 6. TPM Attestation

Attestation is a process used to evaluate whether a device can provide trustworthy evidence about its platform state.

Windows performs health checks that consider TPM availability, responsiveness, certificates, TCG logs, PCR consistency, and other requirements.

A device may have a functioning TPM and enabled Secure Boot but still fail an attestation health check.

In this lab, TPM-WMI Event ID 1040 reported that the device was not expected to pass attestation.

Event ID 1041 provided the detailed health-check results, including unavailable attestation certificate checks.

### 7. Windows Event Sources

The investigation examined three relevant event providers:

| Provider | Investigation relevance |
|---|---|
| Microsoft-Windows-Kernel-Boot | Boot and platform initialization activity |
| Microsoft-Windows-TPM-WMI | TPM and attestation-related events |
| TPM | TPM-related system events |

The collected records were exported into CSV files for filtering, grouping, and timeline construction.

### 8. DFIR Relevance

Measured Boot and TPM analysis can help investigators understand:

- Whether TPM functionality is available
- Whether Secure Boot is enabled
- Which boot-related events were recorded
- Whether Measured Boot artifacts exist
- Whether PCR configuration information is available
- Whether TPM attestation health checks succeeded
- Whether additional investigation is required

An attestation failure is not automatically evidence of compromise.

Investigators must distinguish between a security configuration issue, missing certificate material, platform compatibility limitations, and evidence of actual tampering.

### 9. Investigation Approach

This lab follows a structured evidence-based workflow:

1. Establish the host baseline.
2. Examine TPM and Secure Boot configuration.
3. Identify relevant Windows event providers and channels.
4. Collect boot and TPM events.
5. Preserve Measured Boot log files.
6. Review PCR configuration.
7. Analyze attestation health-check events.
8. Construct an event timeline.
9. Generate SHA256 hashes.
10. Examine the availability of relevant events in Wazuh.

The objective is to understand the recorded platform state while preserving the distinction between observed evidence, interpretation, and unresolved questions.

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

### Primary Objective

Examine Windows Measured Boot and TPM-related security artifacts to understand how the operating system records boot integrity information and evaluates platform attestation health.

### Technical Objectives

#### 1. Host and Firmware Identification

- Identify the Windows endpoint and operating system build.
- Record system architecture and firmware type.
- Determine whether the endpoint uses UEFI.
- Verify Secure Boot status.

#### 2. TPM Assessment

- Examine TPM presence and readiness.
- Identify TPM manufacturer and specification.
- Review TPM activation, enablement, and ownership status.
- Record relevant TPM configuration information.

#### 3. Event Provider Discovery

- Identify Windows event providers associated with TPM and boot activity.
- Examine the available event channels.
- Record channel enablement and event record counts.
- Identify the relevant Kernel-Boot, TPM-WMI, and TPM providers.

#### 4. Event Collection and Analysis

- Collect boot-related Windows events.
- Export the relevant event records into CSV files.
- Group events by provider and event ID.
- Identify significant error and informational events.
- Preserve the event messages for further examination.

#### 5. Measured Boot Artifact Examination

- Locate the Windows Measured Boot directory.
- Inventory available JSON and LOG files.
- Preserve original files in the investigation directory.
- Compare file sizes, timestamps, and hashes.
- Maintain a distinction between original artifacts and analysis outputs.

#### 6. PCR Configuration Review

- Examine the available TPM PCR bank configuration.
- Record the active PCR bank count and digest algorithm identifier.
- Preserve the configuration output for later correlation.

#### 7. Attestation Health Analysis

- Examine TPM-WMI Event ID 1040.
- Review detailed health-check information from Event ID 1041.
- Identify successful and unsuccessful health checks.
- Assess the significance of unavailable attestation certificates.
- Avoid treating an attestation failure as automatic evidence of compromise.

#### 8. Timeline Construction

- Correlate boot and TPM events by timestamp.
- Identify repeated event sequences across boot sessions.
- Preserve event IDs, providers, and record identifiers.
- Document important findings and unresolved questions.

#### 9. Evidence Integrity

- Generate SHA256 hashes for collected artifacts.
- Preserve original Measured Boot logs.
- Record evidence paths and hash values.
- Maintain reproducibility of the investigation.

#### 10. SIEM Validation

- Examine the endpoint's available events in Wazuh Discover.
- Identify the actual indexed Windows event field mappings.
- Determine whether the relevant TPM and Kernel-Boot events are available.
- Distinguish locally collected Windows events from events successfully forwarded to the SIEM.

### Expected Outcome

The lab should produce a structured evidence set describing the endpoint's TPM state, Secure Boot configuration, Measured Boot artifacts, PCR configuration, boot event history, and attestation health-check results.

The final analysis should clearly separate confirmed observations, reasonable interpretations, and unresolved issues.

## Investigation Scenario

### Scenario

A Windows endpoint is undergoing a security posture and boot-integrity review. The investigation team wants to understand whether the device's startup environment is producing the expected platform measurements and whether its TPM-related security components are reporting a healthy attestation state.

The endpoint has UEFI firmware, Secure Boot enabled, and a TPM 2.0 implementation. Although the TPM reports that it is present, ready, enabled, activated, and owned, Windows has generated TPM-WMI events indicating that the device is not expected to pass pre-attestation health checks.

The investigation also identifies several Windows Kernel-Boot and TPM-related event records, including a Kernel-Boot error reporting a failure to update the SBAT value in firmware.

The objective is not to assume that these messages indicate a compromised boot environment. Instead, the analyst must establish what the endpoint actually reported and determine which findings require further investigation.

### Investigation Tasks

The analyst is assigned to:

1. Establish the endpoint's operating system, firmware, Secure Boot, and TPM baseline.
2. Identify the Windows event providers and channels associated with boot integrity and TPM activity.
3. Collect Kernel-Boot, TPM-WMI, and TPM event records.
4. Preserve the Windows Measured Boot JSON and LOG files.
5. Review PCR bank configuration information.
6. Examine TPM-WMI pre-attestation health-check results.
7. Correlate boot and TPM events across multiple recorded sessions.
8. Generate hashes to preserve evidence integrity.
9. Examine whether the collected events are available in Wazuh.

### Investigation Questions

- Is the TPM present and operational according to the collected Windows status?
- Is Secure Boot enabled?
- Are Measured Boot artifacts available on the endpoint?
- Which Kernel-Boot and TPM-WMI events were recorded?
- Why did the pre-attestation health check report that the device could not be attested?
- Which required certificate checks were unsuccessful?
- Does the available evidence establish boot tampering, or does it identify a platform attestation issue requiring further analysis?
- Are the locally collected events also available in the Wazuh archive?

### Expected Deliverables

The analyst must produce:

- A host and TPM baseline
- Boot and TPM event exports
- Measured Boot artifact inventory
- PCR configuration records
- Event summaries
- A chronological event timeline
- SHA256 evidence hashes
- Investigation notes
- Troubleshooting notes
- A final evidence-based assessment

### Investigation Boundary

This is a defensive Windows DFIR investigation. The analysis is limited to the endpoint's collected system information, Windows event records, Measured Boot artifacts, TPM configuration, and available SIEM telemetry.

No conclusion of compromise should be made solely from an attestation failure or an individual firmware-related event message.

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
