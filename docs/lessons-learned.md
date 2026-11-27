# Lessons Learned

## 1. Overview

Developing the Cloud SOC Engineering Lab provided practical experience in building a cloud-based security monitoring environment using Microsoft Azure, Microsoft Entra ID, Log Analytics, and Microsoft Sentinel.

The project focused on collecting security telemetry, developing KQL-based detection rules, generating controlled security events, and investigating the resulting alerts and incidents.

This document summarizes the main technical challenges, troubleshooting activities, lessons learned, and skills acquired throughout the project.

## 2. Technical Challenges and Troubleshooting

### 2.1 Azure Activity Log Collection

**Challenge:**

Initially, collecting and querying Azure Activity Logs required understanding how Azure diagnostic settings integrate with Log Analytics.

**Resolution:**

- Configured diagnostic settings to send Azure Activity Logs to the Log Analytics workspace.
- Verified successful ingestion into the `AzureActivity` table.
- Used KQL to inspect resource operations, activity status, callers, and source IP addresses.

**Lesson learned:**

Azure resource operations provide valuable security telemetry. Centralized collection is essential for monitoring administrative activities and investigating changes to cloud resources.

### 2.2 Microsoft Entra ID Log Ingestion

**Challenge:**

Sign-in and audit events did not always appear immediately in Log Analytics. Some events experienced ingestion delays.

**Resolution:**

- Configured Microsoft Entra ID diagnostic settings.
- Enabled the `AuditLogs` and `SignInLogs` categories.
- Sent the logs to the `law-cloud-soc-lab` Log Analytics workspace.
- Verified the availability of the corresponding tables.

**Lesson learned:**

Security monitoring depends on reliable telemetry ingestion. Analysts must account for ingestion delays before concluding that an event was not recorded.

### 2.3 KQL Query Development

**Challenge:**

Developing detection queries required understanding the structure of Azure and Entra ID log tables, filtering relevant events, and extracting useful information.

**Resolution:**

- Used filtering with `where`.
- Aggregated events with `summarize`.
- Used `dcount()` to identify distinct targeted accounts.
- Extracted nested JSON properties using `parse_json()` and `tostring()`.
- Used `mv-expand` to analyze arrays in audit events.
- Used `project` to select investigation-relevant fields.

**Lesson learned:**

KQL is an essential skill for security monitoring in Microsoft Sentinel. Understanding the underlying event schema is just as important as writing the query itself.

### 2.4 Log Schema and Field Identification

**Challenge:**

Some expected fields were unavailable or contained empty values in query results.

For example, Azure resource identifiers were available through `_ResourceId` rather than the expected `ResourceId` field in the relevant query context.

**Resolution:**

- Inspected the actual table schema.
- Examined raw event properties.
- Used the correct system and event fields in subsequent queries.
- Accounted for empty fields when extracting event information.

**Lesson learned:**

Detection engineering requires working with the actual structure of telemetry rather than assuming that every log source uses identical field names.

### 2.5 Microsoft Entra ID Audit Event Analysis

**Challenge:**

Privileged role assignment events generated through Privileged Identity Management did not always contain complete actor information or identical target structures.

**Resolution:**

- Examined the `AuditLogs` table.
- Reviewed `InitiatedBy` and `TargetResources`.
- Compared role-management operations.
- Identified limitations in actor attribution and target extraction.

**Lesson learned:**

Cloud audit events can have different structures depending on the operation and initiating application. Detection queries must account for these differences to avoid incomplete or incorrect investigations.

### 2.6 Detection Validation and Incident Investigation

**Challenge:**

Creating an analytics rule does not guarantee that it will detect the intended activity.

**Resolution:**

- Generated controlled security events.
- Queried the corresponding log tables.
- Monitored Microsoft Sentinel alerts and incidents.
- Reviewed affected accounts, resources, source IP addresses, and operation details.
- Classified simulated activity according to its investigation context.

**Lesson learned:**

Detection rules must be tested against actual telemetry. Successful alert generation confirms that a detection can trigger under the tested conditions, but additional testing and tuning are required before production use.

## 3. Detection Engineering Lessons

The nine implemented detection rules provided practical experience with different categories of cloud and identity threats.

### Microsoft Entra ID

- Repeated authentication failures.
- Password spraying.
- Successful authentication following multiple failures.
- Privileged role assignment.
- User account creation.

### Azure

- Storage account configuration modifications.
- Successful Azure resource deletion.
- RBAC role assignment changes.
- Network access configuration changes.

The exercises demonstrated how different cloud log sources can be used to identify suspicious authentication patterns, identity changes, privilege modifications, and potentially risky infrastructure operations.

## 4. Incident Investigation Lessons

The investigation exercises reinforced several important SOC principles:

- Alert severity helps prioritize investigations but does not establish malicious intent.
- Source IP addresses provide useful context but should not be treated as definitive attribution.
- User identities and resource identifiers help establish the scope of an incident.
- Correlation IDs can help connect related cloud operations.
- Event timelines are important when investigating sequences of authentication activity.
- Incident classification must consider whether the activity was authorized and expected.
- Investigation comments and supporting evidence improve incident documentation and traceability.

## 5. Skills Acquired

### Cloud Security and Identity

- Microsoft Azure resource monitoring.
- Azure Activity Logs.
- Microsoft Entra ID audit and sign-in logs.
- Azure diagnostic settings.
- Identity and access management concepts.
- Azure RBAC.
- Privileged Identity Management (PIM).

### SIEM and Detection Engineering

- Microsoft Sentinel configuration.
- Log Analytics workspace management.
- KQL query development.
- Scheduled analytics rules.
- Alert generation and incident management.
- Detection validation and tuning.
- Security event correlation.

### SOC Investigation

- Alert triage.
- Event analysis.
- Timeline reconstruction.
- Source IP investigation.
- Account and resource investigation.
- Incident classification.
- Investigation documentation.

## 6. Project Limitations

The project was conducted in a controlled cloud environment and focused on Azure and Microsoft Entra ID monitoring.

The following limitations should be considered:

- The scenarios were simulated rather than real-world attacks.
- Some detection queries have known correlation or event-structure limitations.
- Some PIM audit events did not provide complete actor attribution.
- Successful alert generation does not establish production readiness.
- Endpoint monitoring and the planned hybrid infrastructure stages were not implemented.
- The project was stopped after the cloud and identity detection exercises.

These limitations are documented to distinguish completed work from planned functionality.

## 7. Final Reflection

The Cloud SOC Engineering Lab provided practical experience in implementing cloud security monitoring and developing detection rules using Microsoft Sentinel.

The project demonstrated the complete workflow from telemetry collection and KQL query development to controlled event generation, alert validation, and incident investigation.

It also highlighted the importance of understanding log schemas, validating detection logic, analyzing event context, and documenting investigation limitations.

The experience established a practical foundation in cloud security monitoring, SIEM operations, and SOC investigation workflows.