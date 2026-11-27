# Investigation and Incident Response

## 1. Overview

This document describes the alert investigation and incident response workflow applied during the Cloud SOC Engineering Lab.

Microsoft Sentinel was used to generate and investigate security incidents based on Azure Activity Logs and Microsoft Entra ID audit and sign-in logs.

The objective was to simulate SOC Level 1 activities, including alert triage, event analysis, evidence collection, timeline reconstruction, incident classification, and investigation documentation.

The exercises focused on identifying security-related activities, understanding their context, and evaluating the effectiveness of the implemented detection rules.

## 2. Investigation Workflow

The following workflow was applied when investigating generated security alerts:

1. **Alert Review:** Identify the detection rule, severity, timestamp, and affected entities.
2. **Event Analysis:** Review the underlying logs and relevant event properties.
3. **Context Collection:** Examine source IP addresses, user accounts, target resources, operation names, and correlation IDs where available.
4. **Timeline Reconstruction:** Establish the sequence of activities using relevant event timestamps.
5. **Incident Classification:** Determine whether the detection correctly identified the activity and whether that activity was legitimate or suspicious.
6. **Documentation:** Record investigation findings, supporting evidence, and detection limitations.

## 3. Microsoft Entra ID Investigations

### 3.1 ENTRA-001 — Multiple Failed Sign-in Attempts

**Objective:** Detect repeated failed authentication attempts against an individual Microsoft Entra ID account.

**Simulation:**
- Generated multiple failed sign-in attempts against a test account.
- Monitored authentication events in the `SigninLogs` table.
- Reviewed the results using KQL in Log Analytics.

**Observed Results:**
- Failed authentication events were recorded in `SigninLogs`.
- Events were grouped by user principal name and source IP address.
- The detection threshold was configured to identify five or more failed attempts within a 10-minute window.
- The detection was validated after generating the required failed sign-in activity.

**Classification:** True Positive — authorized simulation.

**MITRE ATT&CK:** T1110 — Brute Force.

**Investigation Notes:** The rule correctly identified repeated authentication failures. However, additional context is required to determine whether similar activity represents malicious behavior.

### 3.2 ENTRA-002 — Password Spraying Activity

**Objective:** Detect repeated authentication failures targeting multiple user accounts from a common source IP address.

**Simulation:**
- Generated controlled password-spraying activity against five non-privileged test accounts.
- Monitored failed authentication events in the `SigninLogs` table.
- Used the source IP address and number of distinct targeted accounts to identify the activity.

**Observed Results:**
- Failed authentication events: 5.
- Distinct targeted accounts: 5.
- Source IP: `196.117.5.242`.
- A high-severity Microsoft Sentinel incident was generated.
- The incident contained one alert representing the simulated activity.

**Classification:** True Positive — authorized simulation.

**MITRE ATT&CK:** T1110.003 — Password Spraying.

**Investigation Notes:** The detection successfully identified authentication failures across multiple accounts from the same source IP address.

### 3.3 ENTRA-003 — Successful Sign-in After Multiple Failures

**Objective:** Identify a successful authentication following multiple failed sign-in attempts.

**Simulation:**
- Generated multiple failed authentication attempts against a test account.
- Successfully authenticated using the same account afterward.
- Reviewed the corresponding authentication events in `SigninLogs`.

**Observed Results:**
- Test account: `test.signin@redasarhanihotmail.onmicrosoft.com`.
- Failed attempts were recorded before a successful sign-in.
- Source IP: `196.117.5.242`.
- Application: Azure Portal.
- The alert reported 11 failed attempts before the successful authentication.
- A Microsoft Sentinel alert and incident were generated.

**Classification:** True Positive — authorized simulation.

**MITRE ATT&CK:** T1110 — Brute Force.

**Detection Limitation:** The query counted matching failed authentication events within its lookback window. It did not strictly establish that every counted failure immediately preceded the successful authentication.

### 3.4 ENTRA-004 — Privileged Role Assignment

**Objective:** Detect successful additions of eligible or active members to Microsoft Entra ID roles.

**Simulation:**
- Used Privileged Identity Management (PIM).
- Assigned the Reports Reader role as an eligible permanent assignment to a test account.
- Reviewed the resulting role-management audit events.

**Observed Results:**
- Operation: `Add eligible member to role`.
- Target: `SOC Test User 003`.
- Role: Reports Reader.
- Assignment type: Eligible, permanent.
- The role-management operation completed successfully.
- A high-severity Microsoft Sentinel incident was generated.

**Classification:** True Positive — authorized simulation.

**MITRE ATT&CK:** T1098.003 — Additional Cloud Roles.

**Detection Limitations:**
- Actor information was incomplete in some PIM-generated events.
- The query used `TargetResources[0]` to identify the target user. This assumes the first target is the user, which is not guaranteed across all PIM event types.
- The detection should be improved to handle different audit-event structures reliably.

### 3.5 ENTRA-005 — User Account Creation

**Objective:** Detect successful creation of new Microsoft Entra ID user accounts.

**Simulation:**
- Created a non-privileged test account.
- Reviewed the corresponding `AuditLogs` event.
- Confirmed that the operation was recorded as `Add user`.

**Observed Results:**
- Test account: `soc.testuser005@redasarhanihotmail.onmicrosoft.com`.
- Operation: `Add user`.
- Category: `UserManagement`.
- Result: `Success`.
- A medium-severity Microsoft Sentinel incident was generated.
- The incident was associated with the newly created account.

**Classification:** True Positive — authorized simulation.

**MITRE ATT&CK:** T1136.003 — Cloud Account.

**Investigation Notes:** Actor attribution depends on the information available in the `InitiatedBy` field of the audit event.

## 4. Azure Security Investigations

### 4.1 CLOUD-001 — Azure Storage Account Modification

**Objective:** Detect modifications to Azure Storage Account configurations within the SOC lab resource group.

**Simulation:**
- Modified the configuration of the `cloudsoctest001` storage account.
- Generated an Azure Activity Log event corresponding to the storage account