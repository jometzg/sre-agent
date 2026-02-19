# PIM Elevation Agent

An autonomous Azure SRE agent that monitors and audits Microsoft Entra Privileged Identity Management (PIM) activations, correlates them with actual Azure Activity, and assesses whether privileged actions align with their stated justifications.

## Overview

This agent runs daily to provide automated compliance monitoring and security auditing for Azure PIM elevations. It helps organizations maintain accountability and detect potentially suspicious privileged access by:

- **Discovering** all PIM activation events in the last 24 hours
- **Capturing** user justifications for privilege escalations
- **Correlating** actual Azure activities performed during elevated access windows
- **Analyzing** alignment between stated justifications and actual operations
- **Reporting** findings via JSON summaries and email notifications

## Features

- ✅ **Automated Daily Monitoring** - Runs every 24 hours (UTC) to audit PIM activations
- 🔍 **Justification Analysis** - Extracts and analyzes justification text from PIM requests
- ⏱️ **Activation Window Tracking** - Builds precise time windows for each PIM activation/deactivation
- 🔗 **Activity Correlation** - Links Azure Activity logs to specific PIM elevation periods
- 📊 **Alignment Classification** - Categorizes actions as Aligned, Partial, or NotAligned with justifications
- 📧 **Email Notifications** - Sends detailed reports highlighting any non-aligned activity
- 📝 **Dual Output Format** - Produces both JSON (for automation) and human-readable plaintext reports

## Deployment Diagram
The agent is triggered on a schedule.

![PIM Elevation Agent Deployment in Azure](./images/sre-pim-elevation.png)


## How It Works

### 1. PIM Activation Discovery
The agent queries Azure Audit Logs using KQL to identify:
- PIM activation requests and completions
- User principal names (UPN) initiating elevations
- Roles and scopes being activated
- Justification text provided during requests

### 2. Activation Window Construction
For each activation, the agent determines:
- **Start time**: Timestamp of activation request/completion
- **End time**: Earliest of deactivation event, expiration, or current time
- **Window buffer**: ±5 minutes around activation for correlation

### 3. Azure Activity Correlation
During each activation window, the agent:
- Queries `AzureActivity` logs for operations by the elevated user
- Captures operation names, resource groups, status, and timestamps
- Orders activities chronologically

### 4. Alignment Assessment
The agent classifies alignment by:
- Parsing justification text for keywords (e.g., "storage", "blob", "backup")
- Matching Azure operations against expected resource types
- Flagging suspicious operations (e.g., Container Registry writes for storage justifications)
- Assigning verdict: **Aligned** | **Partial** | **NotAligned**

### 5. Reporting & Notification
Generates:
- **JSON Summary**: Structured data with activation details, activity samples, and verdicts
- **Plaintext Report**: Human-readable format with timestamps, justifications, and assessments
- **Email Alert**: Sent to configured recipients, highlighting any non-aligned activities

## Prerequisites

- **Azure Environment**:
  - Microsoft Entra ID with PIM enabled
  - Log Analytics Workspace with diagnostic logs configured
  - Audit Logs from Entra ID exported to Log Analytics
  - Azure Activity Logs exported to Log Analytics

- **Agent Infrastructure**:
  - Azure SRE agent runtime supporting `azuresre.ai/v1` API
  - Access to Log Analytics Workspace ID: `1c638e52-d119-4550-86c0-20f810450c90`
  - Outlook email connector configured (connector ID: `connector-abf2`)

![email connector](./images/sre-office-connector.png)

- **Permissions**:
  - Read access to Azure Audit Logs
  - Read access to Azure Activity Logs
  - SendOutlookEmail capability

## Configuration

The agent is configured via the `pim-elevation-agent.yaml` file:

```yaml
api_version: azuresre.ai/v1
kind: AgentConfiguration
spec:
  name: PIM-Elevation
  agent_type: Autonomous
  tools:
    - QueryLogAnalyticsByWorkspaceId
    - SendOutlookEmail
```

### Key Configuration Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| Workspace ID | Log Analytics workspace to query | `1c638e52-d119-4550-86c0-20f810450c90` |
| Time Window | Analysis period | Last 24 hours (UTC) |
| Email Connector | Outlook connector ID | `connector-abf2` |
| Email Recipients | Alert recipients | Configured in step 8 of system prompt |
| Execution Schedule | Agent run frequency | Every 24 hours (UTC) |

### Customizing Alignment Rules

To modify alignment classification logic:

1. Edit the justification keyword matching in step 5 of the system prompt
2. Adjust operation patterns for different resource types
3. Update flagging criteria for non-aligned actions

Example keywords for storage-related justifications:
```yaml
["storage", "blob", "file", "backup", "backups"]
```

Expected aligned operations:
```
MICROSOFT.STORAGE/STORAGEACCOUNTS*/WRITE
```

## Usage

### Manual Execution

The agent runs autonomously on its 24-hour schedule. For manual trigger or testing, invoke via your Azure SRE agent platform's execution interface.

### Expected Execution Flow

1. **Data Discovery** (2-3 minutes)
   - Query AuditLogs for PIM activations
   - Extract justifications via CorrelationId joins

2. **Window Building** (< 1 minute)
   - Construct activation/deactivation timelines
   - Handle missing deactivation events gracefully

3. **Activity Correlation** (3-5 minutes)
   - Query AzureActivity for each activation window
   - Filter by user principal name

4. **Alignment Analysis** (< 1 minute)
   - Parse justifications and match against activity
   - Generate verdicts and rationales

5. **Report Generation & Email** (< 1 minute)
   - Create JSON and plaintext outputs
   - Send email via configured connector

**Total execution time**: ~5-10 minutes

### Handling Scenarios

**No Activations**: Agent produces summary with status `"No PIM activations in last 24h"`

**Missing Logs**: Agent verifies diagnostic settings and proceeds with available data

**Multiple Activations**: Agent processes each independently with separate verdicts

**Overlapping Windows**: Agent tracks per-user, per-scope activations individually

## Output Format

### JSON Summary Structure

```json
{
  "runUtc": "2026-02-19T08:00:00Z",
  "windowStartUtc": "2026-02-18T00:00:00Z",
  "windowEndUtc": "2026-02-19T00:00:00Z",
  "activations": [
    {
      "user": "admin@contoso.com",
      "role": "Contributor",
      "scope": "/subscriptions/xxx/resourceGroups/prod-rg",
      "requestedUtc": "2026-02-18T14:23:45Z",
      "completedUtc": "2026-02-18T14:24:12Z",
      "endedUtc": "2026-02-18T18:24:12Z",
      "justification": "Need to restore backup files from storage account",
      "activitySample": [
        {
          "time": "2026-02-18T14:25:30Z",
          "op": "MICROSOFT.STORAGE/STORAGEACCOUNTS/WRITE",
          "rg": "prod-rg",
          "status": "Succeeded"
        }
      ],
      "alignment": "Aligned",
      "alignmentNotes": "Storage operations match backup restoration justification"
    }
  ]
}
```

### Plaintext Report Format

```
PIM Elevation Alignment Report
Run Date: 2026-02-19 08:00:00 UTC
Analysis Window: 2026-02-18 00:00:00 UTC to 2026-02-19 00:00:00 UTC

=== Activation #1 ===
User: admin@contoso.com
Role: Contributor
Scope: /subscriptions/xxx/resourceGroups/prod-rg
Requested: 2026-02-18 14:23:45 UTC
Completed: 2026-02-18 14:24:12 UTC
Ended: 2026-02-18 18:24:12 UTC (4h duration)
Justification: "Need to restore backup files from storage account"

Key Activities:
  14:25:30 - MICROSOFT.STORAGE/STORAGEACCOUNTS/WRITE (prod-rg) - Succeeded
  14:27:15 - MICROSOFT.STORAGE/STORAGEACCOUNTS/BLOBSERVICES/WRITE (prod-rg) - Succeeded
  14:28:00 - MICROSOFT.STORAGE/STORAGEACCOUNTS/READ (prod-rg) - Succeeded

Alignment: Aligned
Notes: Storage operations match backup restoration justification
```

## Alignment Criteria

### Classification Logic

| Verdict | Criteria |
|---------|----------|
| **Aligned** | All operations directly support the stated justification |
| **Partial** | Some operations align, but other unrelated actions detected |
| **NotAligned** | Operations do not match justification or suspicious activity found |

### Common Patterns

**Aligned Examples**:
- Justification: "storage backup" → Storage account writes
- Justification: "VM troubleshooting" → Virtual machine restarts/diagnostics
- Justification: "network issue" → Network security group modifications

**NotAligned Examples**:
- Justification: "read-only audit" → Resource deletions
- Justification: "storage access" → Container Registry modifications
- Justification: "temporary access" → Policy changes or role assignments

## Security Considerations

- **Read-Only Operations**: Agent performs no remediation or resource modifications
- **Audit Trail**: All agent executions are logged for compliance
- **Sensitive Data**: Justification text may contain customer context; handle appropriately
- **Email Recipients**: Ensure distribution list includes appropriate security/compliance teams
- **False Positives**: Review flagged activations for legitimate multi-purpose elevations

## Troubleshooting

### Common Issues

**No activations detected**:
- Verify PIM is actively used in the environment
- Check Audit Logs diagnostic settings in Entra ID
- Confirm logs are flowing to the specified workspace

**Empty Azure Activity**:
- Verify Activity Logs export from subscriptions
- Check diagnostic settings on target subscriptions
- Ensure sufficient retention period in Log Analytics

**Email not sent**:
- Verify Outlook connector `connector-abf2` is configured
- Check email recipient addresses in system prompt
- Review agent execution logs for SMTP errors

**Alignment always "NotAligned"**:
- Review keyword matching logic in step 5
- Verify operation name patterns match your environment
- Consider adding custom keywords for your use cases

## Roadmap

- [ ] Support for Azure AD role activations (not just Azure RBAC)
- [ ] Machine learning-based anomaly detection
- [ ] Integration with SIEM platforms (Sentinel, Splunk)
- [ ] Custom alignment rules via external configuration
- [ ] Weekly/monthly rollup reports
- [ ] Risk scoring for activations

## Contributing

This agent configuration can be extended and customized for your organization's needs. Consider:

- Adding resource-specific alignment rules
- Integrating with incident management systems
- Customizing email templates and formatting
- Adding Slack/Teams notifications
- Implementing automated remediation workflows (with caution)

## License

MIT License.

---

**Last Updated**: February 2026  
**Agent Version**: 1.0  
**API Version**: azuresre.ai/v1
