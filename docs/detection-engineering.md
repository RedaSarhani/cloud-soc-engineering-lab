# Detection Engineering

## 1. Overview

Detection engineering was a core component of the Cloud SOC Engineering Lab.

The objective was to develop KQL-based detections in Microsoft Sentinel to identify suspicious cloud operations and identity-related activities.

The detection rules were implemented as scheduled analytics rules. Their effectiveness was evaluated through query testing, controlled security simulations, alert generation, and incident investigation.

A total of nine detection rules were developed and successfully generated alerts during controlled testing.

## 2. Detection Architecture

The detection workflow followed these stages:

1. Collect security telemetry from Azure and Microsoft Entra ID.
2. Store events in the Log Analytics workspace.
3. Develop and test KQL queries against available telemetry.
4. Configure scheduled analytics rules in Microsoft Sentinel.
5. Generate alerts when detection conditions are met.
6. Investigate the resulting alerts and incidents.
7. Document findings and associate relevant detections with MITRE ATT&CK techniques.

## 3. Azure Activity Detections

Four Azure detections were developed using the `AzureActivity` table.

| Rule ID | Detection | Data Source | Severity |
|---|---|---|---|
| CLOUD-001 | Azure Storage Account Modification | AzureActivity | Medium |
| CLOUD-002 | Successful Azure Resource Deletion | AzureActivity | High |
| CLOUD-003 | Azure RBAC Role Assignment Changes | AzureActivity | Medium |
| CLOUD-004 | Azure Network Access Configuration Changes | AzureActivity | Medium |

These detections focused on Azure management-plane operations, including resource modifications, deletions, role assignments, and storage network access configuration changes.

## 4. Microsoft Entra ID Detections

Five identity-focused detections were developed using Microsoft Entra ID diagnostic logs.

| Rule ID | Detection | Data Source | Severity | MITRE ATT&CK |
|---|---|---|---|---|
| ENTRA-001 | Multiple Failed Sign-in Attempts | SigninLogs | Medium | T1110 |
| ENTRA-002 | Password Spraying Activity | SigninLogs | High | T1110.003 |
| ENTRA-003 | Successful Sign-in After Multiple Failures | SigninLogs | High | T1110 |
| ENTRA-004 | Privileged Role Assignment | AuditLogs | High | T1098.003 |
| ENTRA-005 | User Account Creation | AuditLogs | Medium | T1136.003 |

These detections focused on identifying suspicious authentication patterns, potential account compromise, privilege changes, and account creation activities.

## 5. Detection Validation

Detection logic was tested using available workspace telemetry and controlled security simulations.

The validation process included:

- Verifying that the relevant log source was available.
- Testing KQL queries against actual workspace records.
- Checking whether query conditions matched the expected events.
- Configuring and executing scheduled analytics rules.
- Confirming alert generation.
- Reviewing alert details and associated entities.
- Investigating the resulting incidents.

All nine detection rules successfully generated alerts during controlled testing.

This confirms that the rules were triggered by the tested scenarios. It does not establish production-level detection coverage or eliminate the possibility of false positives and false negatives.

## 6. Controlled Security Simulations

The following activities were used to validate the Microsoft Entra ID detections:

| Simulation | Detection |
|---|---|
| Repeated failed authentication attempts | ENTRA-001 |
| Failed authentication against multiple accounts | ENTRA-002 |
| Successful sign-in following repeated failures | ENTRA-003 |
| Eligible privileged role assignment through PIM | ENTRA-004 |
| Creation of a new Entra ID test account | ENTRA-005 |

Azure detections were also validated through controlled resource operations, including storage account modifications, resource deletion, RBAC role assignment, and network access configuration changes.

All simulations were performed using authorized test accounts and controlled lab resources.

## 7. MITRE ATT&CK Mapping

The detection rules were associated with relevant MITRE ATT&CK techniques to provide a consistent framework for describing potentially adversarial behavior.

| Technique ID | Technique | Associated Detections |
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

*Note: These mappings reflect the techniques selected during implementation. Some Azure mappings, particularly CLOUD-001 and CLOUD-004, require further validation against the precise behavior detected by their KQL queries.*

## 8. Detection Engineering Considerations

Several practical considerations emerged during implementation.

### Log ingestion latency

Microsoft Entra ID diagnostic logs sometimes arrived with significant delays. Query lookback periods and scheduled execution intervals therefore required consideration of ingestion latency.

### Query validation

KQL queries were tested against actual workspace records before being configured as scheduled analytics rules.

### Entity mapping

Entity identifiers must match the expected Microsoft Sentinel account or IP address identifier formats. Incorrect mappings can prevent analytics rule validation or reduce the usefulness of alert investigation.

### Alert quality

Detection rules must distinguish between suspicious activity and authorized administrative operations. An alert indicates that detection conditions were met; investigation is required before assigning a security conclusion.

### Detection limitations

The effectiveness of a rule depends on the available telemetry, query logic, execution frequency, thresholds, and event patterns. A successful controlled test does not guarantee detection of every variation of an attack.

## 9. Project Limitations

The rules documented in this repository represent the detection logic implemented and tested during the project.

The repository retains the KQL queries and supporting configuration and investigation evidence for the implemented detections.

The rules were validated in a controlled lab environment and should not be considered production-ready solely because they generated alerts during testing.

Further tuning, broader scenario testing, false-positive analysis, and validation against additional event patterns would be required before production deployment.