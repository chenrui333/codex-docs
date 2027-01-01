---
source_type: 'learn'
source_area: 'learn_enterprise'
source_url: 'https://learn.chatgpt.com/docs/enterprise/compliance-api'
source_kind: 'learn_markdown'
codex_cli_versions: ["0.146.0", "0.146.1", "0.147.0", "0.148.0", "0.149.0", "0.151.0", "0.152.0", "0.152.1", "0.153.0", "0.153.2"]
codex_cli_versions_raw: ["codex-cli 0.146.0", "codex-cli 0.146.1", "codex-cli 0.147.0", "codex-cli 0.148.0", "codex-cli 0.149.0", "codex-cli 0.151.0", "codex-cli 0.152.0", "codex-cli 0.152.1", "codex-cli 0.153.0", "codex-cli 0.153.2"]
---

# Compliance API and audit events

Source: https://learn.chatgpt.com/docs/enterprise/compliance-api

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Use the Compliance API for security, legal, governance, and investigation
workflows that require auditable records. Use analytics, not compliance records,
to measure adoption and trends.

The [Admin API reference](https://chatgpt.com/public/admin/api-reference)
is the source of truth for current access requirements, event coverage, routes,
schemas, filters, retention, and request behavior.

For an overview of the available compliance surfaces and common integration
patterns, see the [Compliance Platform guide](https://help.openai.com/en/articles/9261474-compliance-api-for-chatgpt-enterprise-edu-and-chatgpt-for-teachers).

## When to use the Compliance API

The Compliance API is appropriate when you need to:

- Export supported records into an audit or investigation system.
- Apply organizational retention and legal-hold processes.
- Correlate Codex activity with other security or identity data.
- Support approved security, legal, or governance investigations.

It's not a productivity dashboard. Don't use it to infer code quality or
individual performance. Use [Workspace analytics](https://learn.chatgpt.com/docs/enterprise/workspace-analytics)
or the [Analytics API](https://learn.chatgpt.com/docs/enterprise/analytics-api) for adoption reporting.

## Get started

1. Open the [Admin API reference](https://chatgpt.com/public/admin/api-reference) and
   confirm that your administrator role can access the compliance resources
   you need.
2. Use the append-only compliance log stream for ongoing collection. Check the
   API reference for the currently supported resources and retrieval
   patterns.
3. [Download log files](#download-logs) and test ingestion into a non-production
   security information and event management (SIEM) system or data lake.
4. Schedule continuous collection and apply your organization's access,
   retention, and legal-hold controls to exported records. Don't assume the
   source retention window replaces your organization's retention policy.

For example, a security team can stream immutable compliance events into its
SIEM for investigations, or route those events into an approved electronic
discovery workflow. Use the API reference for the current routes and
schemas rather than copying an endpoint contract from this guide.

### Download logs

Download the [Bash script](https://developers.openai.com/downloads/compliance-api/download_compliance_files.sh)
or [PowerShell script](https://developers.openai.com/downloads/compliance-api/download_compliance_files.ps1).
Both list and download every available log file after a given timestamp, follow
pagination, and write JSONL to standard output. Errors go to standard error.

Set `COMPLIANCE_API_KEY` to your Enterprise Compliance API key. Replace
`<workspace_or_org_id>` with your ChatGPT workspace ID or API Platform
organization ID, and `<after>` with an ISO 8601 timestamp that includes a time
zone. This example retrieves `AUTH_LOG` files, 100 at a time.

On macOS or Linux, install Bash, `curl`, and `jq`, then run:

```bash
bash ./download_compliance_files.sh "<workspace_or_org_id>" AUTH_LOG 100 "<after>" > output.jsonl
```

The Windows script supports PowerShell 5.1 or later. Review the downloaded file.
If Windows blocks it and your organization's execution policy permits it, run
`Unblock-File -Path .\download_compliance_files.ps1`. This example uses
PowerShell 7 to save UTF-8 without a byte-order mark:

```powershell
.\download_compliance_files.ps1 "<workspace_or_org_id>" AUTH_LOG 100 "<after>" |
  Set-Content -Encoding utf8NoBOM output.jsonl
```

### Verify your first agent trace

In an Enterprise workspace, use Agent Traces to compare a task with the
activity recorded in your compliance export. Agent Traces covers only
activity observed on the agent's cloud computer in Dots, ChatGPT Work,
and Codex cloud. A trace groups related operations. Each span describes
one operation. See the [Agent Traces reference](https://admin.openai.com/public/admin/api-reference#tag/Agent%20Traces)
for supported executions and retrieval examples.

1. Prepare your ChatGPT workspace ID and an Admin API key for that workspace.
   If the key lacks access, ask a workspace owner to grant
   **Agent traces** > **Read**. Keys with **Compliance logging platform** >
   **Read** or the legacy Compliance export read permission already have access.
2. Complete a task using non-sensitive data in a supported execution environment.
   Record the user, conversation, time window, and tools actually used so you
   can compare them with the export.
3. Check for the first trace 10–15 minutes after the turn ends. It may
   take longer to appear.
   List files with `event_type=AGENT_TRACES`. Set `after` to an ISO 8601 UTC
   timestamp before the task started. The filter applies to the file's
   `end_time`. Individual events can have earlier timestamps. If `has_more`
   is true, use `last_end_time` as the next `after` value.
   Download each file by following the redirect to its signed URL. Never
   forward the Admin bearer token to another host. Treat signed URLs and
   files as sensitive. Files can include other workspace activity.
4. Read every JSONL record and find `type: "AGENT_TRACES"` events for your task.
   Confirm that `principal.id` matches your workspace and check the actor and
   event timestamp against the recorded task. If the actor is an `AGENT`,
   check `agent_runtime.delegator` in the actor record when present.
5. In `payload`, check every entry in `resourceSpans`. For each entry,
   open each group in `scopeSpans` and inspect its `spans` array.
   Use `traceId`, `spanId`, and `parentSpanId` to follow related
   operations, and `gen_ai.conversation.id` when present to match the
   conversation. Compare the recorded tool names, arguments, and observed
   results with the actions performed.

Trace construction waits until a turn ends. Exports can be delayed, partial,
redacted, or empty. Historical traces aren't added retroactively. If you don't find
the expected activity, check the workspace, key permissions, task completion,
file pagination, and documented execution coverage. Missing events or fields
don't prove that an action didn't occur. The freshness endpoint reports the
latest retained event timestamp. Earlier events can still arrive later.

For ongoing collection, verify file integrity, deduplicate records by
`event_id`, and save your collection checkpoint only after processing succeeds.
See the reference for file checksums, pagination, retention, and export limits.

#### Interpret the recorded activity

| Activity                 | What to check and how to interpret it                                                                                                                                                                                                 |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Prompts and responses    | Recorded input and output contain filtered, reconstructed history, not necessarily the full model prompt. Private chain of thought is excluded.                                                                                       |
| Shell and MCP tool calls | Tool spans describe observed shell commands and MCP calls on the agent's cloud computer. Arguments and results can be absent or redacted. Agent Traces doesn't capture commands run on a member's computer.                           |
| Network activity         | `network.request` events describe selected proxy exchanges attributed to tools. Background traffic and unsupported environments are excluded. Request URL paths, headers, and bodies are not included.                                |
| Browser activity         | Check the provenance of browser visits and reported URLs. Runtime observations and unverified tool reports provide different evidence. A URL does not prove navigation succeeded, and reported authority does not verify permissions. |

## Audit records for Local computer access with Work Cloud

Local computer access with Work Cloud has the same Compliance API support as Work Cloud. Records appear under the `conversation_message` and `codex_log` event types. Local execution also generates OpenTelemetry (OTel) events, which you can collect by configuring an OTel collector endpoint. Collect these local events separately from Compliance API records. These sources do not establish a complete record of every local command, file operation, screenshot, approval, or external action.

For supported hosted executions, [verify your first agent trace](#verify-your-first-agent-trace).
Keep Agent Traces coverage separate from local telemetry and hook-based logging.

When setting up collection:

1. Use `conversation_message` and `codex_log` for supported Work records. Use the API reference for their schemas, action identifiers, and timestamps.

2. Confirm retention and deletion behavior for the workflow.

3. Run a representative task and compare the exported records with the actions performed.

Policy automation. Use the policy API to manage Global settings. Manage Local and Codex Cloud settings in the Agent Security UI. Existing Global API workflows remain available after migration. Test scripts and Terraform integrations, and confirm that assignments and policy ordering are unchanged. Review policy automation separately from audit-record retrieval. Policy API support does not change Compliance API event coverage.

Hook-based auditing. Where enabled for your workspace, use admin-defined MCP hooks that run on the cloud coordinator (orchestrator) for supported lifecycle and tool events. Before replacing an existing auditing workflow, test the callback connection, event coverage, and failure behavior. Check these records separately from Compliance API coverage.

## Confirm the administration boundaries

Compliance coverage follows the ChatGPT workspace and the products represented
in the current API reference. Platform API organization data follows
its own API data and administration controls.

The API reference owns the current routes, event coverage, schemas,
filters, retention behavior, permission requirements, and request mechanics.
This page doesn't duplicate that contract.

## Related docs

- [Workspace analytics](https://learn.chatgpt.com/docs/enterprise/workspace-analytics)
- [Admin rollout guide](https://learn.chatgpt.com/docs/enterprise/admin-setup)
- [Governance](https://learn.chatgpt.com/docs/enterprise/governance)
- [Analytics API](https://learn.chatgpt.com/docs/enterprise/analytics-api)
