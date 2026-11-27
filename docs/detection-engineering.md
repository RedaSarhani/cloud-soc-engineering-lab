# Detection Engineering

## 1. Overview

Detection engineering was a core component of the Cloud SOC Engineering Lab.

The objective was to develop KQL-based detections in Microsoft Sentinel to identify suspicious cloud operations and identity-related activities.

The detection rules were implemented as scheduled analytics rules, with alert generation and incident investigation used to validate their effectiveness.

## 2. Detection Architecture

The detection workflow:

1. Collect security telemetry from Azure and Microsoft Entra ID.
2. Store events in the Log Analytics workspace.
3. Develop and test KQL queries.
4. Configure scheduled analytics rules in Microsoft Sentinel.
5. Generate alerts when detection conditions are met.
6. Investigate incidents and document findings.
7. Map relevant detections to MITRE ATT&CK.

## 3. Azure Activity Detections

Four Azure detections were developed.

| Rule ID | Detection | Data Source |
|---|---|---|
| CLOUD-001 | Azure Storage Account Modification | AzureActivity |
| CLOUD-002 | Successful Azure Resource Deletion | AzureActivity |
| CLOUD-003 | Azure RBAC Role Assignment Changes | AzureActivity |
| CLOUD-004 | Azure Network Access Configuration Changes | AzureActivity |

These detections focused on monitoring Azure management-plane operations and identifying potentially unauthorized infrastructure changes.

## 4. Microsoft Entra ID Detections

Five identity-focused detections were developed.

| Rule ID | Detection | Data Source | MITRE ATT&CK |
|---|---|---|---|
| ENTRA-001 | Multiple Failed Sign-in Attempts | SigninLogs | T1110 |
| ENTRA-002 | Password Spraying Activity | SigninLogs | T1110.003 |
| ENTRA-003 | Successful Sign-in After Multiple Failures | SigninLogs | T1110 |
| ENTRA-004 | Privileged Role Assignment | AuditLogs | T1098.003 |
| ENTRA-005 | User Account Creation | AuditLogs | T1136.003 |

## 5. Detection Validation

Detection logic was tested using historical telemetry and controlled security simulations.

The validation process included:

- Verifying that the relevant log source was available.
- Testing KQL queries against actual workspace data.
- Simulating controlled authentication and identity-management activities.
- Confirming that scheduled analytics rules generated alerts.
- Reviewing alert details and associated entities.
- Investigating the resulting incidents.

## 6. Controlled Security Simulations

The following activities were used to validate identity detections:

| Simulation | Detection |
|---|---|
| Repeated failed authentication attempts | ENTRA-001 |
| Failed authentication against multiple accounts | ENTRA-002 |
| Successful sign-in following repeated failures | ENTRA-003 |
| Eligible privileged role assignment through PIM | ENTRA-004 |
| Creation of a new Entra ID test account | ENTRA-005 |

All simulations were performed using authorized test accounts and controlled lab resources.

## 7. MITRE ATT&CK Mapping

The detection rules were associated with relevant MITRE ATT&CK techniques to provide a consistent framework for describing adversary behavior.

Relevant techniques included:

- T1110 — Brute Force
- T1110.003 — Password Spraying
- T1098.003 — Additional Cloud Roles
- T1136.003 — Cloud Account

## 8. Detection Engineering Considerations

Several practical considerations emerged during implementation:

### Log ingestion latency

Entra ID diagnostic logs sometimes arrived with significant delays. Query lookback periods and scheduled execution intervals therefore required consideration of ingestion latency.

### Query validation

KQL queries were tested against actual records before being configured as scheduled analytics rules.

### Entity mapping

Entity identifiers must match the expected Sentinel account or IP identifier formats. Invalid mappings can prevent analytics rule validation.

### Alert quality

Detection rules need to distinguish between suspicious activity and authorized administrative operations. Alerts must be investigated before assigning a security conclusion.

## 9. Project Limitations

The rules documented here represent the detection logic implemented during the project.

The repository should retain the actual final KQL queries and configuration evidence for each rule. Detection rules should not be considered production-ready solely because they generated an alert during a controlled simulation.