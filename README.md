# Cloud SOC Engineering Lab
### Microsoft Sentinel | Microsoft Entra ID | KQL | Detection Engineering

## Project Overview

This project documents the implementation of a cloud-based Security Operations Center (SOC) monitoring environment using Microsoft Azure, Microsoft Sentinel, and Microsoft Entra ID.

The objective was to build practical SOC capabilities by collecting cloud and identity-related security logs, developing detection rules using Kusto Query Language (KQL), simulating suspicious activities, and investigating the resulting security alerts and incidents.

The project focused on practical detection engineering and incident investigation rather than simply deploying security products.

## Objectives

- Deploy and configure Microsoft Sentinel.
- Centralize Azure Activity Logs and Microsoft Entra ID logs.
- Develop scheduled analytics rules using KQL.
- Detect suspicious authentication activities.
- Monitor privileged role assignments and account creation.
- Generate and investigate security incidents.
- Map detections to MITRE ATT&CK.
- Document detection logic, investigation findings, and lessons learned.

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure |
| Microsoft Sentinel | SIEM and security monitoring |
| Azure Log Analytics | Centralized log storage and querying |
| Microsoft Entra ID | Identity and access management |
| KQL | Threat hunting and detection engineering |
| MITRE ATT&CK | Adversary technique mapping |

## Architecture

The environment consisted of an Azure resource group, a Log Analytics workspace, Microsoft Sentinel, and Microsoft Entra ID diagnostic log integration.

**Main components:**

- Resource Group: `rg-cloud-soc-lab`
- Log Analytics Workspace: `law-cloud-soc-lab`
- Storage Account: `cloudsoctest001`
- Azure Region: France Central
- Log Sources: Azure Activity Logs, Entra ID Audit Logs, Entra ID Sign-in Logs
- SIEM: Microsoft Sentinel

## Log Collection

The following log sources were configured:

| Log Source | Data Collected | Destination |
|---|---|---|
| Azure Activity Logs | Azure resource and administrative operations | AzureActivity |
| Entra ID Audit Logs | Identity and directory changes | AuditLogs |
| Entra ID Sign-in Logs | Authentication activity | SigninLogs |

Diagnostic settings were configured to forward the relevant logs to the Log Analytics workspace.

## Detection Engineering

### Azure detections

| ID | Detection Name |
|---|---|
| CLOUD-001 | Azure Storage Account Modification |
| CLOUD-002 | Successful Azure Resource Deletion |
| CLOUD-003 | Azure RBAC Role Assignment Changes |
| CLOUD-004 | Azure Network Access Configuration Changes |

### Microsoft Entra ID detections

| ID | Detection Name | Data Source |
|---|---|---|
| ENTRA-001 | Multiple Failed Sign-in Attempts | SigninLogs |
| ENTRA-002 | Password Spraying Activity | SigninLogs |
| ENTRA-003 | Successful Sign-in After Multiple Failures | SigninLogs |
| ENTRA-004 | Privileged Role Assignment | AuditLogs |
| ENTRA-005 | User Account Creation | AuditLogs |

## Security Testing and Incident Investigation

Controlled authentication and identity-management activities were performed to generate security telemetry and validate detection logic.

Examples included:

- Multiple failed authentication attempts.
- Password spraying simulation against test accounts.
- Successful authentication following repeated failures.
- Privileged role assignment through Microsoft Entra Privileged Identity Management.
- Creation of a new Microsoft Entra ID user account.

The generated telemetry was queried in Log Analytics and used to validate the corresponding Sentinel analytics rules.

Security alerts and incidents were generated for several of the tested scenarios.

## Investigation and MITRE ATT&CK

Detection development included mapping relevant activities to MITRE ATT&CK techniques, particularly:

- T1110 – Brute Force
- T1110.003 – Password Spraying
- T1098 – Account Manipulation
- T1136 – Create Account

## Lessons Learned

The implementation provided practical experience with:

- Azure diagnostic settings and centralized log collection.
- Microsoft Entra ID identity monitoring.
- KQL query development and troubleshooting.
- Scheduled analytics rule configuration.
- Alert generation and incident investigation.
- Identity-related attack detection.
- MITRE ATT&CK mapping.
- Cloud security monitoring and detection engineering.

An important operational lesson was that Entra ID log ingestion can be delayed. Detection logic and scheduled query windows therefore need to account for ingestion latency.

## Project Scope and Limitations

The implemented scope focused on Azure Activity Logs, Microsoft Entra ID monitoring, and Microsoft Sentinel detection engineering.

The following capabilities were not implemented:

- Microsoft Defender XDR endpoint integration.
- Windows endpoint telemetry collection.
- Hybrid Active Directory monitoring.
- Endpoint Detection and Response (EDR) investigations.
- Full incident response automation.

The project was stopped after the cloud and identity monitoring stages. These limitations are documented to distinguish implemented functionality from proposed extensions.

## Project Status

**Completed implementation scope:** Azure and Microsoft Entra ID monitoring and detection engineering.

This repository preserves the architecture, detection logic, configuration evidence, testing activities, and investigation findings from the implemented stages.

---

*Educational cybersecurity project developed in a controlled environment. All attack simulations were authorized and performed against test resources.*