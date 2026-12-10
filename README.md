# SilentBeacon — Wazuh Threat Hunting & Process-Tree Investigation

## Overview

SilentBeacon is a cybersecurity lab documenting the investigation of simulated suspicious multi-stage execution on a Windows workstation monitored by Wazuh and Sysmon.

The investigation focused on identifying the initial execution source, reconstructing the process tree, correlating telemetry, building a timeline, and determining whether the activity was malicious or benign.

## Lab Environment

- **SIEM:** Wazuh
- **Endpoint:** Windows workstation
- **Endpoint Telemetry:** Sysmon
- **Investigation Tools:** Wazuh Dashboard, Discover, Alerts and Archives
- **Analysis Focus:** Process execution, system discovery, network discovery, file activity, and timeline reconstruction

## Investigation Highlights

- Investigated staged execution involving CMD and PowerShell.
- Correlated Sysmon process events using `processGuid` and `parentProcessGuid`.
- Reconstructed the execution chain from a user-launched batch file.
- Identified system, account, service, scheduled-task, and network discovery activity.
- Pivoted from Alerts to Archives to recover events that did not trigger alerts.
- Built a process tree and chronological investigation timeline.
- Assessed the evidence and classified the activity as a benign training simulation.

## Skills Demonstrated

- Wazuh SIEM investigation
- Sysmon telemetry analysis
- Threat hunting and alert triage
- Process-tree reconstruction
- Windows process investigation
- Timeline analysis
- Living-off-the-land technique recognition
- Root-cause analysis
- Evidence-based incident classification
- Security investigation reporting

## Report

[View the SilentBeacon Lab Investigation Report (PDF)](./SilentBeacon%20Lab%20Wazuh%20Threat%20Hunting%20and%20Process-Tree%20Investigation.pdf)

## Disclaimer

This project documents a benign cybersecurity training exercise designed to simulate suspicious behavior for defensive investigation and detection practice.

All activities were performed in a controlled lab environment.

---

**Author:** Alan T Reji
