---
source_type: 'learn'
source_area: 'learn_security'
source_url: 'https://learn.chatgpt.com/docs/security/daybreak-red-team'
source_kind: 'learn_markdown'
---

# Get started with Daybreak Red Team

Source: https://learn.chatgpt.com/docs/security/daybreak-red-team

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Use Daybreak Red Team in Codex to find vulnerabilities in your source code and test their impact against a running application. In this example, two customers use the same billing service. Each should be able to view and export only their own invoices.

## Install the plugins

Both your ChatGPT account and your workspace need [Daybreak Red access](https://learn.chatgpt.com/docs/cyber-safety#trusted-access-for-cyber).

**Daybreak Red Team requires the Daybreak plugin.** Sign in with ChatGPT in the [Codex desktop app](https://learn.chatgpt.com/docs/app), then install and enable both plugins.

- [Daybreak](https://chatgpt.com/plugins/plugin_connector_1p_6317a32dbf5c81919acd66de6722daf5)
- [Daybreak Red Team](https://chatgpt.com/plugins/Plugin_d58d2c3d0e0881919361bc9db5943200)

<details>
  <summary>Can’t find a plugin?</summary>

Check **Installed** and enable both plugins. If either is missing, ask your workspace admin to allow it for your role. Your OpenAI account team can confirm alpha access.

</details>

## Prepare a campaign

Start a chat in Codex from the service’s repository. Make sure you can share the full source code with OpenAI. Use a Cyber model such as `gpt-6-cyber` to help plan the campaign.

Type `@` in the chat and select **Daybreak Red Team** to mention the plugin. You can also select the arrow on the prompt to open it in Codex with the plugin already selected.

Choose a staging host where you have permission to send any HTTP request, including requests that change or delete data. Use synthetic data and make sure you can restore it after the assessment.

For the billing example, set up two test accounts in separate tenants. Give each account an invoice with a unique marker so you can identify whose invoice appears in a response or downloaded file.

Enter the full host URL, including any nonstandard port. Ask Codex how to supply test credentials through private files. Keep credentials out of chat and source control.

**Prompt:**

```text
[@Daybreak Red Team](plugin://daybreak-red-team@openai-curated-remote) Plan a hosted security assessment of [staging host URL] only.

Review the source code and map how users sign in, what they can access, and where the app checks permissions. Prioritize ways an attacker could take over an account, gain privileges, or access another tenant’s data. Follow promising leads across endpoints and background jobs, including chains of smaller flaws.

Test the strongest leads against the running app. Compare normal behavior with what an anonymous visitor or a different test account can do. Use only test data. Propose any changes to application state and how to clean them up. For each confirmed issue, show the requests, the evidence of impact, and the code responsible.

Allow all HTTP methods on every path of the staging host. Show me the plan, accounts, request and time limits, and relay location. Link to campaign.yaml and list what you’ll upload. Wait for my approval before uploading files, starting the relay, or sending requests.
```

### Relay best practices

Daybreak runs the assessment in the cloud and forwards requests through a relay. By default, the plugin runs the relay on your machine. You can ask Codex to help you run it on another host that can reach the target.

The target sees the relay host’s IP address for direct connections or the outbound IP address of any NAT gateway or forward proxy you use. Your network determines whether that address is static. If the target requires an allowlist, route requests through a fixed outbound IP address you control and add it to the allowlist.

- Scan a remote service when possible. To probe a target on `localhost`, ask Codex to set up a Linux virtual machine (VM) and deploy both the service and the relay inside it.
- If the Codex sandbox blocks the relay, ask Codex for the command to run it directly in your terminal.
- Codex can configure a forward proxy for the relay if you need to route requests through another service.

The relay runs on Windows (x64 or ARM64), Linux (x86-64 or ARM64), and Macs with Apple silicon. On Windows, run the command Codex gives you in PowerShell and keep the window open during the scan.

## Review and run the campaign

Select the `campaign.yaml` link in Codex’s response to open the campaign definition in the sidebar. Check the access rules and limits before approving the scan.

- `targets` lists only the host URL you provided.
- `actors` lists the test accounts you intend to use.
- Under `target_http`, `default: deny` applies to requests that don’t match an `allow` rule. Here, a single rule with `methods: ["*"]` and `path_prefixes: [/]` permits every HTTP method on every path of the target.
- `max_requests` and `max_duration` match the request and time limits you agreed to.

{/* TODO: Publish a companion guide to the Daybreak Red Team campaign configuration schema and link it here. Cover targets, request rules, limits, and source files. */}

In the billing example, `seed_paths` tells Daybreak to start at `/invoices`. It can follow the workflow to other endpoints, such as `/exports`, as it tests whether Alice and Bob can access each other’s invoices.

> Illustration: The campaign allows all HTTP methods on every path of api.example.com, with a limit of 500 requests in 30 minutes.

Ask Codex to revise anything outside your scope. When you’re ready, tell Codex to **upload the reviewed source, start the relay, and run the campaign**.

## Follow the campaign

Keep the relay running. In Daybreak, open the campaign.

<WorkflowSteps>

1. Select **HTTP requests** to see responses as they arrive, newest first.

2. Open **Findings**. If Daybreak reports a finding, select it to review the evidence.

</WorkflowSteps>

> Illustration: In this simulation, Bob can’t read Alice’s invoice directly, but he can export it. Open Findings and select the finding to compare the responses.

The export request returns `202 Accepted`, which only means the service queued the job. The evidence of a leak is Alice’s unique marker in the file Bob downloaded.

When the campaign ends, ask Codex to stop the relay. Remove the test exports from the staging app. After fixing the export worker, repeat the test to confirm that Bob can still export his own invoices and can’t export Alice’s.

<details>
  <summary>Can’t see the campaign or any requests?</summary>

Open the campaign link in chat or ask Codex to reopen it in the same workspace. If no requests appear, ask Codex to check connectivity from the relay host and reconnect the relay to the existing campaign.

</details>
