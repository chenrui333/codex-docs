---
source_type: 'learn'
source_area: 'learn_enterprise'
source_url: 'https://learn.chatgpt.com/docs/enterprise/self-managed-overview'
source_kind: 'learn_markdown'
---

# Advanced deployments

Source: https://learn.chatgpt.com/docs/enterprise/self-managed-overview

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

Codex runs on each developer's workstation. As an administrator, you choose the model endpoint, the models developers can use, and how they authenticate. Connect Codex through your organization's gateway or directly to a model provider.

## Connect through a gateway

Configure the gateway address on each client. Developers can [authenticate to the gateway](https://learn.chatgpt.com/docs/enterprise/connect-to-a-gateway#choose-an-authentication-method) with native gateway OAuth, a scoped API key, or a credential helper. The gateway routes model requests to the provider you configure.

![On a developer machine, the Codex CLI or desktop app connects to your gateway using its address and a developer credential. The gateway routes model requests to OpenAI, Amazon Bedrock, or Azure OpenAI.](<https://developers.openai.com/images/codex/self-managed/gateway-light.webp>)

Developers can [sign in with ChatGPT](https://learn.chatgpt.com/docs/enterprise/connect-to-a-gateway#sign-in-with-chatgpt-through-a-gateway) and use Codex under their workspace's policies, including [Agent Security](https://learn.chatgpt.com/docs/enterprise/agent-security#where-settings-apply) and applicable [usage limits](https://learn.chatgpt.com/docs/enterprise/usage-limits#know-when-these-controls-apply). ChatGPT sign-in through a gateway is supported only for [first-party OpenAI inference](https://learn.chatgpt.com/docs/enterprise/connect-to-a-gateway#handle-credentials-at-the-gateway). Your gateway must send model requests to `https://chatgpt.com/backend-api/codex` with the developer's ChatGPT credential.

For third-party providers such as Amazon Bedrock, Azure OpenAI, or Google Cloud, configure your gateway to use the provider's API credentials.

## Connect directly to a model provider

Use direct access when developers authenticate to the provider from their workstation. The client sends model requests to the provider endpoint you configure.

![The Codex CLI or desktop app connects directly to OpenAI, Amazon Bedrock, or Azure OpenAI.](<https://developers.openai.com/images/codex/self-managed/direct-light.webp>)

| Provider       | Setup guide                                                                                                                                         |
| -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| OpenAI         | [Sign in with ChatGPT](https://learn.chatgpt.com/docs/auth#sign-in-with-chatgpt) for subscription access or [use an OpenAI API key](https://learn.chatgpt.com/docs/auth#sign-in-with-an-api-key).   |
| Amazon Bedrock | [Configure Bedrock access](https://learn.chatgpt.com/docs/amazon-bedrock). For AWS GovCloud, use the [GovCloud deployment guide](https://learn.chatgpt.com/docs/enterprise/govcloud-configuration). |
| Azure OpenAI   | [Configure the Azure endpoint and API key](https://learn.chatgpt.com/docs/config-file/config-advanced#azure-provider-and-per-provider-tuning).                              |

## Test and roll out

1. **Configure one pilot client.** Use the setup guide for your route. If the client already has the expected provider and model, go straight to verification.
2. **Verify a model request.** Confirm the active provider and model, then send a short prompt from the pilot workstation. For Bedrock, [verify the endpoint, AWS Region, and model access](https://learn.chatgpt.com/docs/amazon-bedrock#verify-your-connection). For a gateway, [check the request record](https://learn.chatgpt.com/docs/enterprise/connect-to-a-gateway#verify-the-connection) for the expected user and model route. Test each client you plan to support.
3. **Distribute the settings.** Apply [managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration) to the intended developers. For a gateway deployment, follow the [rollout guide](https://learn.chatgpt.com/docs/enterprise/roll-out-a-gateway) to distribute provider settings and verify credential handling.
