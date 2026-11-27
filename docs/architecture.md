<<<<<<< HEAD
# SOC Lab Architecture

## 1. Overview

The Cloud SOC Engineering Lab was designed to simulate a centralized Security Operations Center (SOC) monitoring environment using Microsoft Azure, Microsoft Sentinel, and Microsoft Entra ID.

The architecture focuses on collecting cloud infrastructure and identity-related security events, centralizing telemetry, and enabling security monitoring, detection engineering, and incident investigation.

## 2. Infrastructure Components

| Component | Configuration | Purpose |
|---|---|---|
| Azure Resource Group | `rg-cloud-soc-lab` | Resource organization |
| Log Analytics Workspace | `law-cloud-soc-lab` | Centralized log storage and querying |
| Microsoft Sentinel | Enabled | SIEM and security monitoring |
| Storage Account | `cloudsoctest001` | Azure storage resource used for monitoring exercises |
| Azure Region | France Central | Resource deployment region |

## 3. Data Sources

### Azure Activity Logs

Azure Activity Logs provide visibility into management-plane operations performed on Azure resources.

Destination table: `AzureActivity`

### Microsoft Entra ID Audit Logs

Audit Logs record directory changes, user management operations, and role-management activities.

Destination table: `AuditLogs`

### Microsoft Entra ID Sign-in Logs

Sign-in Logs provide authentication telemetry, including successful and failed sign-in attempts.

Destination table: `SigninLogs`

## 4. Log Collection Architecture

The architecture uses diagnostic settings to forward Azure and Entra ID logs to the Log Analytics workspace.

Microsoft Sentinel uses this centralized workspace to query telemetry, execute scheduled analytics rules, and generate security alerts and incidents.

## 5. Detection and Investigation Workflow

1. Generate or observe security-related activity.
2. Collect telemetry through diagnostic settings.
3. Store events in Log Analytics.
4. Query the relevant tables using KQL.
5. Execute scheduled Sentinel analytics rules.
6. Generate alerts when detection conditions are met.
7. Investigate alerts and incidents.
8. Document findings and map relevant activity to MITRE ATT&CK.

## 6. Architecture Scope and Limitations

The implemented architecture covered Azure management-plane monitoring and Microsoft Entra ID identity monitoring.

The following components were not implemented as part of this project stage:

- Microsoft Defender for Endpoint integration.
- Windows endpoint telemetry ingestion.
- Hybrid Active Directory log collection.
- Endpoint Detection and Response workflows.

These components were outside the final implemented scope.
=======
# SOC Lab Architecture

## 1. Overview

The Cloud SOC Engineering Lab was designed to simulate a centralized Security Operations Center (SOC) monitoring environment using Microsoft Azure, Microsoft Sentinel, and Microsoft Entra ID.

The architecture focuses on collecting cloud infrastructure and identity-related security events, centralizing telemetry, and enabling security monitoring, detection engineering, and incident investigation.

## 2. Infrastructure Components

| Component | Configuration | Purpose |
|---|---|---|
| Azure Resource Group | `rg-cloud-soc-lab` | Resource organization |
| Log Analytics Workspace | `law-cloud-soc-lab` | Centralized log storage and querying |
| Microsoft Sentinel | Enabled | SIEM and security monitoring |
| Storage Account | `cloudsoctest001` | Azure storage resource used for monitoring exercises |
| Azure Region | France Central | Resource deployment region |

## 3. Data Sources

### Azure Activity Logs

Azure Activity Logs provide visibility into management-plane operations performed on Azure resources.

Destination table: `AzureActivity`

### Microsoft Entra ID Audit Logs

Audit Logs record directory changes, user management operations, and role-management activities.

Destination table: `AuditLogs`

### Microsoft Entra ID Sign-in Logs

Sign-in Logs provide authentication telemetry, including successful and failed sign-in attempts.

Destination table: `SigninLogs`

## 4. Log Collection Architecture

The architecture uses diagnostic settings to forward Azure and Entra ID logs to the Log Analytics workspace.

Microsoft Sentinel uses this centralized workspace to query telemetry, execute scheduled analytics rules, and generate security alerts and incidents.

## 5. Detection and Investigation Workflow

1. Generate or observe security-related activity.
2. Collect telemetry through diagnostic settings.
3. Store events in Log Analytics.
4. Query the relevant tables using KQL.
5. Execute scheduled Sentinel analytics rules.
6. Generate alerts when detection conditions are met.
7. Investigate alerts and incidents.
8. Document findings and map relevant activity to MITRE ATT&CK.

## 6. Architecture Scope and Limitations

The implemented architecture covered Azure management-plane monitoring and Microsoft Entra ID identity monitoring.

The following components were not implemented as part of this project stage:

- Microsoft Defender for Endpoint integration.
- Windows endpoint telemetry ingestion.
- Hybrid Active Directory log collection.
- Endpoint Detection and Response workflows.

These components were outside the final implemented scope.
>>>>>>> 61ecb1dd770d4bb116381cc2eb3aa085b9cc6aec
