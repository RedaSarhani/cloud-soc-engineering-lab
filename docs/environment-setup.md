# Environment Setup and Configuration

## 1. Environment Overview

The SOC lab was deployed using Microsoft Azure and Microsoft Sentinel to establish a centralized cloud security monitoring environment.

The environment was configured to collect Azure infrastructure activity and Microsoft Entra ID identity events.

## 2. Azure Infrastructure

The following resources were configured:

| Resource | Name | Configuration |
|---|---|---|
| Resource Group | `rg-cloud-soc-lab` | France Central |
| Log Analytics Workspace | `law-cloud-soc-lab` | Centralized log collection |
| Storage Account | `cloudsoctest001` | Azure Storage |
| Microsoft Sentinel | Enabled | Connected to Log Analytics |

## 3. Log Analytics Workspace

A Log Analytics workspace was created to centralize security telemetry.

The workspace served as the primary destination for the diagnostic logs used by Microsoft Sentinel.

The following tables were validated:

- `AzureActivity`
- `AuditLogs`
- `SigninLogs`

## 4. Microsoft Sentinel Configuration

Microsoft Sentinel was enabled on the existing Log Analytics workspace.

The workspace was used to:

- Execute KQL queries.
- Create scheduled analytics rules.
- Generate security alerts.
- Create and investigate incidents.
- Monitor cloud and identity-related activities.

## 5. Azure Activity Log Collection

Azure Activity Logs were forwarded to Log Analytics using Azure Monitor diagnostic settings.

The `AzureActivity` table was used to monitor management-plane operations, including:

- Resource creation and modification.
- Resource deletion.
- Role assignment changes.
- Network configuration changes.

## 6. Microsoft Entra ID Log Collection

A diagnostic setting named `EntraID-to-LogAnalytics` was configured in Microsoft Entra ID.

The following categories were selected:

| Category | Destination |
|---|---|
| AuditLogs | `law-cloud-soc-lab` |
| SignInLogs | `law-cloud-soc-lab` |

The collected events enabled identity monitoring and detection engineering.

## 7. Data Validation

Log ingestion was validated by executing KQL queries against the corresponding tables.

Example Azure Activity Log query:

```kusto
AzureActivity
| where TimeGenerated > ago(7d)
| summarize EventCount = count() by OperationNameValue
| order by EventCount desc
```

Example Entra ID Audit Log query:

```kusto
AuditLogs
| where TimeGenerated > ago(7d)
| summarize EventCount = count() by OperationName
| order by EventCount desc
```

Example Entra ID Sign-in Log query:

```kusto
SigninLogs
| where TimeGenerated > ago(7d)
| summarize EventCount = count() by ResultType
| order by EventCount desc
```

## 8. Operational Considerations

During implementation, Entra ID diagnostic logs sometimes experienced ingestion delays.

This highlighted the importance of considering log latency when designing scheduled analytics rules and selecting query lookback periods.

## 9. Project Scope

The environment documented here represents the implemented Azure and Entra ID monitoring foundation.

Defender XDR endpoint integration and hybrid Windows endpoint monitoring were not completed.