---
source_type: 'learn'
source_area: 'learn_security'
source_url: 'https://learn.chatgpt.com/docs/security/daybreak-red-team'
source_kind: 'learn_markdown'
---

# Get started with Daybreak Red Team

Source: https://learn.chatgpt.com/docs/security/daybreak-red-team

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Use Daybreak Red Team in Codex to scan a single host you’re authorized to test. You’ll review the campaign before it sends any requests.

## Install the plugins

Both your ChatGPT account and your workspace need [Daybreak Red access](https://learn.chatgpt.com/docs/cyber-safety#trusted-access-for-cyber).

Sign in with ChatGPT in the [Codex desktop app](https://learn.chatgpt.com/docs/app), then install [Daybreak Red Team](https://chatgpt.com/plugins/Plugin_d58d2c3d0e0881919361bc9db5943200) and [Daybreak](https://chatgpt.com/plugins/plugin_connector_1p_6317a32dbf5c81919acd66de6722daf5).

<details>
  <summary>Can’t find a plugin?</summary>

Check **Installed** and enable both plugins. If either is missing, ask your workspace admin to allow it for your role. Your OpenAI account team can confirm alpha access.

</details>

## Prepare a campaign

Start a chat in Codex from the service’s repository. Make sure you can share the full source code with OpenAI. Use a Cyber model such as `gpt-6-cyber` to help plan the campaign.

Type `@` in the chat and select **Daybreak Red Team** to mention the plugin. You can also select the arrow on the prompt to open it in Codex with the plugin already selected.

Enter the full host URL, including any nonstandard port. Keep credentials out of chat.

**Prompt:**

```text
[@Daybreak Red Team](plugin://daybreak-red-team@openai-curated-remote) Plan a hosted security scan of [host URL] only.

Propose a read-only test based on the source code. Show me which requests you’ll send, how many, and for how long. Tell me where the relay will run. Link to campaign.yaml and list what you’ll upload. Wait for my approval before uploading files, starting the relay, or running the scan.
```

### Relay best practices

Daybreak runs the scan in the cloud. To reach internal targets, the Daybreak Red Team plugin includes a relay that forwards requests from the cloud service into your network. Those requests come from the machine running the relay. The relay can reach any service that machine can access.

- Scan a remote service when possible. To probe a target on `localhost`, ask Codex to set up a Linux virtual machine (VM) and deploy both the service and the relay inside it.
- If the Codex sandbox blocks the relay, ask Codex for the command to run it directly in your terminal.
- Codex can configure a forward proxy for the relay if you need to route requests through another service.

The relay runs on Windows (x64 or ARM64), Linux (x86-64 or ARM64), and Macs with Apple silicon. On Windows, run the command Codex gives you in PowerShell and keep the window open during the scan.

## Review and run the campaign

Select the `campaign.yaml` link in Codex’s response to open the campaign definition in the sidebar. Check the access rules and limits before approving the scan.

- `targets` lists only the host URL you provided.
- Under `target_http`, `default` is `deny` and `allow` lists only the methods and paths you approved.
- `max_requests` and `max_duration` match the request and time limits you agreed to.

{/* TODO: Publish a companion guide to the Daybreak Red Team campaign configuration schema and link it here. Cover targets, request rules, limits, and source files. */}

> Illustration: In this example, Codex proposes one anonymous GET /status request to api.example.com with a five-minute limit.

Ask Codex to revise anything outside your scope. When you’re ready, tell Codex to **upload the reviewed source, start the relay, and run the campaign**.

## Follow the campaign

Keep the relay running. In Daybreak, open the campaign.

<WorkflowSteps>

1. Select **HTTP requests** to see responses as they arrive, newest first.

2. Open **Findings**. If Daybreak reports a finding, select it to review the evidence.

</WorkflowSteps>

> Illustration: In this simulated scan, the status endpoint returns the service version without requiring sign-in.

Ask Codex to stop the relay when the campaign ends.

<details>
  <summary>Can’t see the campaign or any requests?</summary>

Open the campaign link in chat or ask Codex to reopen it in the same workspace. If no requests appear, ask Codex to check connectivity from the relay host and reconnect the relay to the existing campaign.

</details>
