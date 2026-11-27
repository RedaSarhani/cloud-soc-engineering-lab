# Investigation and Incident Response

## 1. Overview

This document describes the investigation workflow applied during the SOC Engineering Lab.

Microsoft Sentinel was used to generate and investigate security incidents based on Azure Activity Logs and Microsoft Entra ID audit and sign-in logs.

The objective was to simulate SOC Level 1 activities, including alert triage, event analysis, evidence collection, timeline reconstruction, incident classification, and investigation documentation.

The exercises focused on identifying suspicious activities, understanding the context of security events, and evaluating the effectiveness of the implemented detection rules.

## 2. Investigation Workflow

The following workflow was applied when investigating generated security alerts:

1. **Alert Review:** Identify the detection rule, severity, timestamp, and affected entities.
2. **Event Analysis:** Review the underlying logs and relevant event properties.
3. **Context Collection:** Examine source IP addresses, user accounts, target resources, operation names, and correlation IDs where available.
4. **Timeline Reconstruction:** Establish the sequence of activities using relevant event timestamps.
5. **Incident Classification:** Determine whether the activity represents a true positive, false positive, or benign positive.
6. **Documentation:** Record investigation findings, supporting evidence, and detection limitations.

## 3. Microsoft Entra ID Investigations

### 3.1 Multiple Failed Sign-in Attempts — ENTRA-001

**Objective:** Detect repeated failed authentication attempts against an individual Microsoft Entra ID account.

**Simulation:**
- Generated multiple failed sign-in attempts against a test account.
- Monitored authentication events in the `SigninLogs` table.
- Reviewed the results using KQL in Log Analytics.

**Observed results:**
- Failed authentication events were recorded in `SigninLogs`.
- Events were grouped by user principal name and source IP address.
- The detection threshold was configured to identify five or more failed attempts within a 10-minute window.
- The detection was validated after generating the required failed sign-in activity.

**Classification:** True Positive — authorized simulation.

**MITRE ATT&CK:** T1110 — Brute Force.

**Detection limitation:** The rule identifies repeated authentication failures but does not independently establish whether the activity is malicious. Additional investigation and contextual analysis are required.

### 3.2 Password Spraying — ENTRA-002

**Objective:** Detect repeated authentication failures targeting multiple user accounts from a common source IP address.

**Simulation:**
- Generated controlled password-spraying activity against five non-privileged test accounts.
- Monitored failed authentication events in the `SigninLogs` table.
- Used the source IP address and number of distinct targeted accounts to identify the activity.

**Observed results:**
- Five failed authentication events.
- Five distinct targeted accounts.
- Source IP: `196.117.5.242`.
- A high-severity Microsoft Sentinel incident was generated.
- The incident contained one alert representing the simulated activity.

**Classification:** True Positive — authorized simulation.

**MITRE ATT&CK:** T1110.003 — Password Spraying.

### 3.3 Successful Sign-in After Multiple Failures — ENTRA-003

**Objective:** Identify a successful authentication following multiple failed sign-in attempts.

**Simulation:**
- Generated multiple failed authentication attempts against a test account.
- Successfully authenticated using the same account afterward.
- Reviewed the corresponding authentication events in `SigninLogs`.

**Observed results:**
- Test account: `test.signin@redasarhanihotmail.onmicrosoft.com`.
- Recorded failed attempts followed by a successful sign-in.
- Source IP: `196.117.5.242`.
- Application: Azure Portal.
- The alert reported 11 failed attempts before the successful authentication.
- A Microsoft Sentinel alert and incident were generated.

**Classification:** True Positive — authorized simulation.

**MITRE ATT&CK:** T1110 — Brute Force.

**Detection limitation:** The query counted matching failed authentication events within its lookback window. It did not strictly establish that every counted failure immediately preceded the successful authentication.

### 3.4 Privileged Role Assignment — ENTRA-004

**Objective:** Detect successful additions of eligible or active members to Microsoft Entra ID roles.

**Simulation:**
- Used Privileged Identity Management (PIM).
- Assigned the Reports Reader role as an eligible permanent assignment to a test account.
- Reviewed the resulting role-management audit events.

**Observed results:**
- Operation: Add eligible member to role.
- Target: `SOC Test User 003`.
- Role: Reports Reader.
- Assignment type: Eligible, permanent.
- The role-management operation completed successfully.
- A high-severity Microsoft Sentinel incident was generated.

**Classification:** True Positive — authorized simulation.

**MITRE ATT&CK:** T1098.003 — Additional Cloud Roles.

**Detection limitations:**
- Actor information was incomplete in some PIM-generated events.
- The query used `TargetResources[0]` to identify the target user. This assumes the first target is the user, which is not guaranteed across all PIM event types.
- The detection should be improved to handle different audit-event structures reliably.

### 3.5 User Account Creation — ENTRA-005

**Objective:** Detect successful creation of new Microsoft Entra ID user accounts.

**Simulation:**
- Created a non-privileged test account.
- Reviewed the corresponding `AuditLogs` event.
- Confirmed that the operation was recorded as `Add user`.

**Observed results:**
- Test account: `soc.testuser005@redasarhanihotmail.onmicrosoft.com`.
- Operation: Add user.
- Category: UserManagement.
- Result: Success.
- A medium-severity Microsoft Sentinel incident was generated.
- The incident was associated with the newly created account.

**Classification:** True Positive — authorized simulation.

**MITRE ATT&CK:** T1136.003 — Cloud Account.

**Detection limitation:** Actor attribution depends on the information available in the `InitiatedBy` field of the audit event.

## 4. Azure Security Investigations

### 4.1 Azure Storage Account Modification — CLOUD-001

**Objective:** Detect modifications to Azure Storage Account configurations within the SOC lab resource group.

**Simulation:**
- Modified the configuration of the `cloudsoctest001` storage account.
- Generated an Azure Activity Log event corresponding to the storage account write operation.
- Verified the event in the `AzureActivity` table.
- Confirmed that Microsoft Sentinel generated an alert and incident.

**Observed results:**
- Operation: `MICROSOFT.STORAGE/STORAGEACCOUNTS/WRITE`.
- Resource: `cloudsoctest001`.
- Resource group: `RG-CLOUD-SOC-LAB`.
- Activity status: Success.
- A medium-severity Sentinel incident was generated (Incident ID 1).

**Classification:** Informational, expected activity — security testing.

**Investigation notes:** The incident demonstrated that Azure Activity Logs were successfully collected and that Sentinel could detect storage account configuration changes.

### 4.2 Successful Azure Resource Deletion — CLOUD-002

**Objective:** Detect successful deletion operations affecting Azure resources within the SOC lab resource group.

**Simulation:**
- Intentionally deleted the test storage account `cloudsocdelete001`.
- Generated a successful Azure resource deletion event.
- Verified the event in Azure Activity Logs.
- Confirmed that Microsoft Sentinel generated an alert and incident.

**Observed results:**
- Operation: `MICROSOFT.STORAGE/STORAGEACCOUNTS/DELETE`.
- Resource group: `RG-CLOUD-SOC-LAB`.
- Activity status: Success.
- A high-severity Sentinel incident was generated (Incident ID 3).
- The source IP address was recorded in the event details.

**Classification:** Informational, expected activity — security testing.

**Investigation notes:** The exercise demonstrated the ability to detect successful resource deletion operations and identify the affected resource, initiating account, and source IP address.

### 4.3 Azure RBAC Role Assignment Changes — CLOUD-003

**Objective:** Detect Azure Role-Based Access Control (RBAC) role assignment creation, modification, and deletion activities.

**Simulation:**
- Performed a controlled Azure RBAC role assignment operation.
- Monitored the corresponding Azure Activity Log event.
- Investigated the resulting Sentinel incident.

**Observed results:**
- Operation: `MICROSOFT.AUTHORIZATION/ROLEASSIGNMENTS/WRITE`.
- Activity status: Success.
- Activity substatus: Created.
- Resource group: `RG-CLOUD-SOC-LAB`.
- Source IP address: `196.117.5.242`.
- A medium-severity Sentinel incident was generated (Incident ID 6).

**Classification:** Not documented in the available evidence.

**Investigation notes:** The event confirmed successful detection of an Azure RBAC role assignment creation. The investigation provided visibility into the initiating account, source IP address, resource identifier, and operation details.

### 4.4 Azure Network Access Configuration Changes — CLOUD-004

**Objective:** Detect changes to Azure network access configurations that could affect resource exposure or connectivity.

**Simulation:**
- Modified the network access configuration of the `cloudsoctest001` storage account.
- Changed network-related settings and monitored the resulting Azure Activity Log events.
- Reviewed the generated Sentinel alert and incident.

**Observed results:**
- Resource: `cloudsoctest001`.
- Caller: `reda.sarhani@hotmail.com`.
- Source IP address: `196.117.5.242`.
- Default action: Deny.
- Previous default action: Deny.
- Network bypass: Changed from `None` to `AzureServices`.
- Public network access: Enabled.
- A medium-severity Sentinel incident was generated (Incident ID 8).

**Classification:** Informational, expected activity.

**Investigation notes:** The incident demonstrated detection of changes to storage account network access settings. The investigation exposed configuration differences between previous and current network access properties.

## 5. Incident Classification

The controlled simulations were authorized activities performed to validate the detection rules.

The following classifications were used as part of the investigation process:

| Classification | Description |
|---|---|
| True Positive | The detection correctly identified the behavior it was designed to detect. |
| False Positive | The alert was generated for activity that did not represent the behavior being detected. |
| Benign Positive | The detected behavior occurred, but the activity was legitimate and expected. |
| Informational, Expected Activity | The activity was recognized as legitimate security testing and did not represent a malicious event. |

A true positive does not automatically indicate malicious activity. The Entra ID authentication, role assignment, and account creation scenarios were authorized lab simulations. The Azure resource modifications, deletion, RBAC operation, and network configuration changes were also performed for detection testing.

## 6. Investigation Evidence

The investigation process relied on the following evidence sources:

- Microsoft Sentinel incidents and alerts.
- Microsoft Entra ID sign-in logs.
- Microsoft Entra ID audit logs.
- Azure Activity Logs.
- Source IP addresses.
- User and resource identifiers.
- Operation names and correlation IDs.
- KQL query results.
- Sentinel incident graphs and associated entities.
- Alert classification and investigation comments.

Supporting screenshots and evidence are organized in the repository's `screenshots/` directory.

## 7. Lessons Learned

The investigation exercises highlighted several practical SOC challenges:

- Security events may take time to appear in Log Analytics.
- A generated alert does not automatically establish malicious intent.
- Correlation between authentication events requires careful timeline analysis.
- PIM-generated audit events can contain incomplete actor information.
- Entity mapping and event structure influence the quality of incident investigation.
- Azure Activity Logs provide useful visibility into resource and configuration changes.
- Source IP addresses, operation names, and resource identifiers help establish investigation context.
- Detection rules require testing and tuning before production deployment.
- Incident classification requires understanding the context of the detected activity.
- Successful alert generation is an important validation step, but does not by itself prove that a detection is production-ready.

## 8. Project Scope and Limitations

This project was conducted in a controlled Azure and Microsoft Entra ID environment.

The documented investigations represent simulated security scenarios, not real-world attacks.

The project was stopped after completing the cloud and identity detection exercises. Additional planned infrastructure and endpoint-monitoring stages were not implemented.

Some detection queries have known limitations involving event correlation, actor attribution, and event structure. These limitations are documented rather than treated as resolved.

The documented detections should therefore be considered lab implementations rather than production-ready SOC controls.