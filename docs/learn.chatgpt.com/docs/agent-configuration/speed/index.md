---
source_type: 'learn'
source_area: 'learn_agent_configuration'
source_url: 'https://learn.chatgpt.com/docs/agent-configuration/speed'
source_kind: 'learn_markdown'
codex_cli_versions: ["0.146.0", "0.146.1", "0.147.0", "0.148.0", "0.149.0", "0.151.0", "0.152.0", "0.152.1", "0.153.0", "0.153.2"]
codex_cli_versions_raw: ["codex-cli 0.146.0", "codex-cli 0.146.1", "codex-cli 0.147.0", "codex-cli 0.148.0", "codex-cli 0.149.0", "codex-cli 0.151.0", "codex-cli 0.152.0", "codex-cli 0.152.1", "codex-cli 0.153.0", "codex-cli 0.153.2"]
---

# Fast and Ultrafast modes

Source: https://learn.chatgpt.com/docs/agent-configuration/speed

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

> Illustration: An animated starfield illustrates Ultrafast mode.

In ChatGPT and Codex, **Fast** and **Ultrafast** generate tokens faster
than **Standard** on the same model. Both can use more of your plan's
allowance or credits.

## Choose a speed in the composer

To use Fast or Ultrafast with Sol in ChatGPT, select the model name above
the slider, open **Older Models**, and choose **GPT-6.2 Sol Work**. The
default **GPT-6.2 Sol** in ChatGPT uses Standard speed. If your workspace
only gives you **Work Local** access, the Sol settings on the slider already
use GPT-6.2 Sol Work.

In ChatGPT on the web or in the Codex desktop app, open the model or effort
picker in the composer. The speeds you see depend on your plan and permissions.

- If **Ultrafast** is available to you, select the lightning bolt to open the
  speed menu, then choose a speed.
- If your only options are **Standard** and **Fast**, selecting the lightning
  bolt switches between them immediately.

In the advanced picker, select **Speed**. In ChatGPT on mobile, open the
model picker and use the speed setting.

> Illustration: GPT-6.2 Astra speed picker with Standard, Fast, and Ultrafast.

## Fast mode

Fast mode is available with GPT-6.3 Astra, GPT-6.2 Sol in Codex, and
GPT-6.2 Sol Work in ChatGPT. For the full list of supported models and their
usage rates, see
[Fast pricing](https://learn.chatgpt.com/docs/pricing?codex-pricing-speed=fast#speed-multipliers).

With ChatGPT sign-in, you can also use Fast in the Codex CLI and IDE extension.

<a
  id="astra-ultrafast"
  className="block scroll-mt-[var(--docs-scroll-offset)]"
></a>

## Ultrafast mode

<a
  id="gpt-62-speed-options"
  className="block scroll-mt-[var(--docs-scroll-offset)]"
></a>

On GPT-6.2 Astra and supported versions of GPT-6.2 Sol, Ultrafast generates
tokens at up to 4.5 times the speed of Standard on the same model. For Sol,
use **GPT-6.2 Sol Work** in ChatGPT or **GPT-6.2 Sol** in Codex. Choose Ultrafast in the
[composer](#choose-a-speed-in-the-composer) in ChatGPT or the Codex app,
or use the [Codex CLI](#codex-cli-controls).

- **Pro.** On Pro $200, Ultrafast is available only with GPT-6.2 Sol in Codex.
  On Pro $500, both models are available. Ultrafast uses your included
  allowance first, then any available credits.
  [Compare ChatGPT Pro tiers](https://help.openai.com/en/articles/9793128-about-chatgpt-pro-tiers).
- **Enterprise and Edu.** Both models support Ultrafast in eligible workspaces.
  If you don't see it, ask your workspace owner to check
  [model access and Ultrafast permissions](#ultrafast-plan-and-workspace-requirements).

Usage depends on your plan and the speed you select. See
[Ultrafast pricing](https://learn.chatgpt.com/docs/pricing?codex-pricing-speed=ultrafast#speed-multipliers)
for included usage, purchased credits, and eligible pay-as-you-go rates.

GPT-6 Astra and GPT-6.1 Sol also support Ultrafast on Pro $500 and eligible
Enterprise and Edu plans. In Codex, GPT-6 Astra generates tokens at up to
eight times its Standard speed with Ultrafast.

<a id="availability-and-billing-details"></a>

### Ultrafast plan and workspace requirements

Enterprise workspaces need a credit-based or USD usage-based agreement. Edu
workspaces need a credit-based plan.

Workspace owners must enable [the GPT-6.2 models they want members to use](https://learn.chatgpt.com/docs/enterprise/workspace-model-availability#gpt-62-astra-and-gpt-62-sol-in-enterprise-and-edu).
Ultrafast is a separate permission and is off by default. Owners can enable it
for selected users or the whole workspace in
[workspace permissions](https://learn.chatgpt.com/docs/enterprise/roles-and-workspace-permissions).
[Per-user spend controls](https://learn.chatgpt.com/docs/enterprise/usage-limits) apply.

For GPT-6.2 Astra, GPT-6.2 Sol, and GPT-6 Astra, Ultrafast supports inference
residency only in the United States. For GPT-6.1 Sol, it also supports Europe
(EEA and Switzerland).

## Codex CLI controls

In the CLI, type `/` to see which commands are available for your model.
Use `/fast` or `/ultrafast` to choose a speed. Repeat the active command to
return to Standard. The CLI saves your selection. To show Fast mode in the
footer, use `/statusline`.

## API billing

When you sign in to Codex with an API key, you pay API token rates. ChatGPT credit
multipliers apply only when you sign in with ChatGPT. See
[Ultrafast mode in the API](https://developers.openai.com/api/docs/guides/ultrafast-mode) for supported
models, request configuration, and pricing.

## Retirement and migration

[GPT-5.5 retired from Codex](https://learn.chatgpt.com/docs/models#gpt-55-retirement) for users signed
in with ChatGPT on October 14, 2026, at noon PDT (19:00 UTC).
