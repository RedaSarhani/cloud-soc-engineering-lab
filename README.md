# Cloud SOC Engineering Lab

### Microsoft Sentinel | Microsoft Entra ID | Microsoft Defender | Azure Monitor | KQL | Detection Engineering

## Project Overview

This project documents the implementation of a cloud-based Security Operations Center (SOC) monitoring environment using Microsoft Azure, Microsoft Sentinel, Microsoft Entra ID, and the Microsoft Defender portal.

The objective was to develop practical SOC capabilities by centralizing cloud and identity-related security logs, engineering detection rules using Kusto Query Language (KQL), simulating controlled security activities, and investigating the resulting alerts and incidents.

The project focused on practical detection engineering, cloud security monitoring, alert triage, and incident investigation rather than simply deploying security products.

## Objectives

- Deploy and configure Microsoft Sentinel.
- Centralize Azure Activity Logs and Microsoft Entra ID logs.
- Develop scheduled analytics rules using KQL.
- Detect suspicious authentication activities.
- Monitor privileged role assignments and account creation.
- Detect Azure resource and network configuration changes.
- Generate and investigate security alerts and incidents.
- Review cases and alert classifications through the Microsoft Defender portal.
- Map detection scenarios to MITRE ATT&CK.
- Document detection logic, investigation findings, and lessons learned.

## Technology Stack

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud infrastructure |
| Microsoft Sentinel | SIEM and security monitoring |
| Azure Log Analytics | Centralized log collection and querying |
| Microsoft Entra ID | Identity and access management |
| Microsoft Defender portal | Security alert and case investigation interface |
| Microsoft Defender XDR | Planned integration; endpoint telemetry was not onboarded |
| Kusto Query Language (KQL) | Threat hunting and detection engineering |
| MITRE ATT&CK | Adversary technique mapping |

## Architecture

The environment consisted of an Azure resource group, a Log Analytics workspace, Microsoft Sentinel, Azure Activity Log integration, and Microsoft Entra ID diagnostic log integration.

**Main components:**

| Component | Configuration |
|---|---|
| Resource Group | `rg-cloud-soc-lab` |
| Log Analytics Workspace | `law-cloud-soc-lab` |
| Storage Account | `cloudsoctest001` |
| Azure Region | France Central |
| SIEM | Microsoft Sentinel |
| Cloud Log Source | Azure Activity Logs |
| Identity Log Sources | Entra ID Audit Logs and Sign-in Logs |
| Investigation Interface | Microsoft Defender portal |

## Log Collection

Diagnostic settings were configured to forward the relevant platform and identity logs to the Log Analytics workspace.

| Log Source | Data Collected | Log Analytics Table |
|---|---|---|
| Azure Activity Logs | Azure resource and administrative operations | `AzureActivity` |
| Entra ID Audit Logs | Identity and directory changes | `AuditLogs` |
| Entra ID Sign-in Logs | Authentication activity | `SigninLogs` |

The collected telemetry was queried using KQL and used as the foundation for detection engineering.

## Detection Engineering

A total of nine analytics rules were developed across Azure infrastructure monitoring and Microsoft Entra ID monitoring.

### Azure detections

| ID | Detection Name | Data Source | Severity |
|---|---|---|---|
| CLOUD-001 | Azure Storage Account Modification | AzureActivity | Medium |
| CLOUD-002 | Successful Azure Resource Deletion | AzureActivity | High |
| CLOUD-003 | Azure RBAC Role Assignment Changes | AzureActivity | Medium |
| CLOUD-004 | Azure Network Access Configuration Changes | AzureActivity | Medium |

### Microsoft Entra ID detections

| ID | Detection Name | Data Source | Severity |
|---|---|---|---|
| ENTRA-001 | Multiple Failed Sign-in Attempts | SigninLogs | Medium |
| ENTRA-002 | Password Spraying Activity | SigninLogs | High |
| ENTRA-003 | Successful Sign-in After Multiple Failures | SigninLogs | High |
| ENTRA-004 | Privileged Role Assignment | AuditLogs | High |
| ENTRA-005 | User Account Creation | AuditLogs | Medium |

All nine rules generated alerts during controlled testing. Their KQL queries, detection descriptions, validation notes, and known limitations are available in the [`detections/`](detections/) directory.

## Security Testing and Incident Investigation

Controlled authentication, identity-management, and Azure resource activities were performed against test accounts and cloud resources to generate security telemetry and evaluate detection logic.

Examples included:

- Multiple failed authentication attempts.
- Password spraying simulation against five non-privileged test accounts.
- Successful authentication following repeated failures.
- Privileged role assignment through Microsoft Entra Privileged Identity Management.
- Creation of a new Microsoft Entra ID user account.
- Azure Storage Account configuration modifications.
- Successful Azure resource deletion.
- Azure RBAC role assignment changes.
- Azure Storage Account network access configuration changes.

Generated telemetry was queried in Log Analytics and used to validate the corresponding Microsoft Sentinel analytics rules.

The resulting alerts and incidents were reviewed through the Microsoft Defender portal. Investigation activities included examining alert details, identifying affected accounts and resources, reviewing source IP addresses, and classifying the detected activities.

## Microsoft Defender Portal and XDR Scope

The Microsoft Defender portal was used to access and investigate security alerts and cases generated by the cloud monitoring environment.

The investigation workflow included:

- Reviewing alert details and associated entities.
- Examining detection and incident information.
- Reviewing alert classifications.
- Monitoring case status and closure.
- Documenting investigation evidence.

However, a full Microsoft Defender XDR integration was not implemented.

The following capabilities were outside the implemented scope:

- Microsoft Defender for Endpoint onboarding.
- Endpoint telemetry collection and monitoring.
- Defender XDR advanced hunting.
- Endpoint Detection and Response (EDR) investigations.
- Cross-domain correlation of endpoint, identity, email, and cloud security incidents.

## MITRE ATT&CK Mapping

Relevant detection scenarios were mapped to MITRE ATT&CK techniques.

| Technique | Name | Related Detection |
|---|---|---|
| T1110 | Brute Force | ENTRA-001, ENTRA-002, ENTRA-003 |
| T1110.001 | Password Guessing | ENTRA-003 |
| T1110.003 | Password Spraying | ENTRA-002 |
| T1098 | Account Manipulation | CLOUD-003, ENTRA-004 |
| T1098.003 | Additional Cloud Roles | CLOUD-003, ENTRA-004 |
| T1136 | Create Account | ENTRA-005 |
| T1136.003 | Cloud Account | ENTRA-005 |
| T1485 | Data Destruction | CLOUD-002 |
| T1562.007 | Disable or Modify Cloud Firewall | CLOUD-004 |
| T1578 | Modify Cloud Compute Infrastructure | CLOUD-001 |

These mappings describe the intended security relevance of the detection scenarios and should not be interpreted as proof that an adversary executed those techniques.

## Investigation and Documentation

The repository includes supporting documentation and evidence covering the implemented environment and detection engineering activities.

| Document | Description |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | Lab architecture and component relationships |
| [`docs/environment-setup.md`](docs/environment-setup.md) | Azure environment and configuration |
| [`docs/detection-engineering.md`](docs/detection-engineering.md) | Detection development and engineering notes |
| [`docs/investigation-and-response.md`](docs/investigation-and-response.md) | Investigation workflow and response methodology |
| [`docs/alert-investigations.md`](docs/alert-investigations.md) | Alert evidence, classifications, and investigation outcomes |
| [`docs/lessons-learned.md`](docs/lessons-learned.md) | Technical challenges and lessons learned |

### Detection and Investigation Evidence

Screenshots documenting the configuration, KQL queries, analytics rules, alerts, cases, and classifications are stored in:

- [`screenshots/`](screenshots/)
- [`screenshots/Scenarios/AZURE/`](screenshots/Scenarios/AZURE/)

Each documented detection scenario includes supporting evidence where available.

## Lessons Learned

The implementation provided practical experience with:

- Azure diagnostic settings and centralized log collection.
- Microsoft Entra ID identity monitoring.
- KQL query development and troubleshooting.
- Scheduled analytics rule configuration.
- Alert generation and incident investigation.
- Authentication and identity-related attack detection.
- Azure RBAC and cloud resource monitoring.
- Microsoft Defender portal alert and case investigation.
- MITRE ATT&CK mapping.
- Cloud security monitoring and detection engineering.

An important operational lesson was that Entra ID log ingestion can be delayed. Detection logic and scheduled query windows therefore need to account for ingestion latency.

The exercises also highlighted the importance of understanding event schemas, correlating security events, evaluating alert context, and documenting detection limitations.

## Project Scope and Limitations

The implemented scope focused on Azure Activity Logs, Microsoft Entra ID monitoring, Microsoft Sentinel detection engineering, and security alert investigation through the Microsoft Defender portal.

The following capabilities were not implemented:

- Full Microsoft Defender XDR integration.
- Microsoft Defender for Endpoint onboarding.
- Windows endpoint telemetry collection.
- Hybrid Active Directory monitoring.
- Endpoint Detection and Response (EDR) investigations.
- Full incident response automation.

The project was stopped after the cloud and identity monitoring stages. These limitations are documented to distinguish implemented functionality from proposed extensions.

Some detection rules also have known limitations involving query logic, event attribution, or validation coverage. Successful alert generation does not automatically establish production readiness.

## Project Status

**Status: Implementation completed within the documented scope; further development discontinued.**

The implemented project covers:

- Azure cloud activity monitoring.
- Microsoft Entra ID identity monitoring.
- Nine KQL-based detection rules.
- Controlled security testing.
- Microsoft Sentinel alert generation.
- Microsoft Defender portal case investigation.
- Security alert classification and documentation.

This repository preserves the architecture, detection logic, configuration evidence, testing activities, and investigation findings from the implemented stages.

---
