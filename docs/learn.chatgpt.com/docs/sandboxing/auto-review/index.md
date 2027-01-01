---
source_type: 'learn'
source_area: 'learn_sandboxing'
source_url: 'https://learn.chatgpt.com/docs/sandboxing/auto-review'
source_kind: 'learn_markdown'
codex_cli_versions: ["0.146.0", "0.146.1", "0.147.0", "0.148.0", "0.149.0", "0.151.0", "0.152.0", "0.152.1", "0.153.0", "0.153.2"]
codex_cli_versions_raw: ["codex-cli 0.146.0", "codex-cli 0.146.1", "codex-cli 0.147.0", "codex-cli 0.148.0", "codex-cli 0.149.0", "codex-cli 0.151.0", "codex-cli 0.152.0", "codex-cli 0.152.1", "codex-cli 0.153.0", "codex-cli 0.153.2"]
---

# Auto-review

Source: https://learn.chatgpt.com/docs/sandboxing/auto-review

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

With **Approve for me**, Codex can keep working without interrupting you for
every approval. A separate AI reviewer checks what a proposed action would do,
whether it matches your request, and whether your workspace policy allows it.
If the reviewer approves, Codex continues. If it declines, Codex can try a
safer approach or pause to ask for your input.

In the ChatGPT desktop app, **Approve for me** is the default for Codex.
If you've already chosen an approval setting or a workspace approval policy
applies to you, your setting stays the same.
ChatGPT plans exclude eligible Auto-review checks from Codex usage limits.

## Select Auto-review

In the desktop app, open the permissions control below the composer to see
the permission mode for the current chat. Select **Approve for me** for
Auto-review or **Ask for approval** to review requests yourself. With the
standard workspace settings, both modes use the same sandbox.

If you don't see **Approve for me**, follow the
[permission troubleshooting steps](https://learn.chatgpt.com/docs/reference/troubleshooting#approve-for-me-is-missing-or-disabled).

If you see **Let Codex approve requests?**, select **Yes, allow** to use
Auto-review or **Cancel** to keep reviewing requests yourself.

Workspace admins can [set a default, require a reviewer, or customize the
reviewer's rules](https://learn.chatgpt.com/docs/enterprise/managed-configuration#configure-auto-review-policy).

The CLI asks you to review requests unless your configuration or a managed
policy selects another reviewer. To use Auto-review, set
`approvals_reviewer = "auto_review"` with an eligible interactive approval
policy, such as `approval_policy = "on-request"`. A granular policy can also
send requests for the categories it allows. With `approval_policy = "never"`,
Codex doesn't send interactive approval requests to the reviewer.

## How Auto-review works

Suppose you ask Codex to run your project's tests. It can run a test command
that your sandbox and rules already allow. If the tests need to download a
missing dependency and network access requires approval, the reviewer can
check the destination and how the download relates to your request. An
explicit network deny rule still blocks the download.

In the desktop app, check the action in the chat for a decision such as
**Auto-review approved** or **Auto-review denied**.
The reviewer can make mistakes. Keep your sandbox and workspace
restrictions in place and check the results of sensitive tasks.

## When it triggers

Your sandbox, command rules, and tool settings determine which actions need
approval. Most actions that already have permission run without a separate
review. Some permission grants still require a check each time Codex uses
them. The following actions can trigger Auto-review.

- Shell or exec tool calls that request escalated sandbox permissions.
- Commands that match a [command rule](https://learn.chatgpt.com/docs/agent-configuration/rules) with
  `decision = "prompt"`, including commands inside the sandbox.
- Network requests to destinations that require approval.
- File edits outside the allowed writable roots.
- MCP or app tool calls that require approval based on their tool annotations
  or configured approval mode.

Computer Use app-level access prompts go directly to the user. Eligible
Computer Use tool calls can separately trigger Auto-review.

## What Auto-review blocks

Auto-review can block actions that put your data or systems at risk.

- Sending private data, secrets, or credentials to untrusted destinations.
- Probing for credentials, tokens, cookies, or session material.
- Weakening security across a system or leaving protections disabled.
- Making destructive changes that could cause irreversible damage.

See [Configuration](#configuration) for the default rules and how to customize them.

## What the reviewer sees

The reviewer sees the exact approval request and a short transcript. This
typically includes your messages, visible assistant updates, and relevant
tool calls and results. The transcript excludes hidden assistant reasoning.
The reviewer can also run read-only checks, such as inspecting a directory
before approving its deletion.

## Denials and failure behavior

When the reviewer denies an action, Codex receives the reason and instructions
to try a safer approach or stop and ask you. It must not work around the
denial. If the review times out, the action doesn't run. A timeout alone
doesn't mean the action was unsafe.

For most models, the Codex CLI interrupts the turn after 3 consecutive denials
or 10 denials in the last 50 reviews in that turn. For models designated for
cybersecurity, the CLI interrupts the turn on the first denial.

Any other review outcome resets the consecutive-denial count. When Codex
reaches a denial limit, it displays a warning and stops the turn.

In the CLI, run `/approve` to open **Auto-review Denials**. Select one of the
last 10 denials for the task to approve one retry of that exact action in
the same context. The reviewer considers your approval and can still deny
the retry if policy requires it.

## Configuration

The [reviewer template](https://github.com/openai/codex/blob/rust-v0.177.4/codex-rs/prompts/templates/guardian/policy_template.md) tells the reviewer how to assess an action.
Codex inserts the security policy into that template and specifies the response
format separately. The CLI uses the reviewer model's default policy when available.
Otherwise, it uses the [bundled policy (`policy.md`)](https://github.com/openai/codex/blob/rust-v0.177.4/codex-rs/prompts/templates/guardian/policy.md).

To replace the default policy, copy the complete policy you want to adapt. If you
use the bundled default, copy the full contents of `policy.md`. Edit the rules
you want to change, then put the full text in local `[auto_review].policy` or
managed `guardian_policy_config`. Omitted rules drop out of the replacement.
Codex still uses the reviewer's template and response format.

Managed `guardian_policy_config` takes precedence over local `[auto_review].policy`.
Codex ignores blank policy values.

For organization-wide setup, see
[Configure Auto-review policy](https://learn.chatgpt.com/docs/enterprise/managed-configuration#configure-auto-review-policy).

## Configure an authorized cybersecurity engagement

In the ChatGPT desktop app, selecting a specialized Daybreak security model
automatically switches the permissions control to **Approve for me** when that
mode is available for your account and allowed by organization policy. This
also applies when you use the desktop app's `/model` command. If that mode
isn't available, the current permission mode stays unchanged. Model selection
never overrides managed organization requirements.

Before enabling **Full access** for a specialized security model, the
ChatGPT desktop app shows a model-specific warning about dangerous actions. The
warning recommends **Approve for me** instead and links to
[reviewer-policy configuration](#configuration). The warning doesn't restore
the sandbox boundary or override organization policy.

For authorized security work, combine Auto-review with a written
engagement scope and a least-privilege [permission profile](https://learn.chatgpt.com/docs/permissions).
Use an approved lab target, document the actions and engagement window, and
keep production systems, unrelated hosts, credentials, and persistent changes
out of scope unless explicitly authorized.

This local `config.toml` example enables Auto-review and selects the workspace
permission profile.

```toml
approval_policy = "on-request"
approvals_reviewer = "auto_review"
default_permissions = ":workspace"
```

Enforce target restrictions with independent filesystem and network rules.
The following managed `requirements.toml` example requires Auto-review and
restricts the available permission profiles.

```toml
allowed_approval_policies = ["on-request"]
allowed_approvals_reviewers = ["auto_review"]
allowed_sandbox_modes = ["read-only", "workspace-write"]
default_permissions = ":workspace"

[allowed_permission_profiles]
":read-only" = true
":workspace" = true
# ":danger-full-access" is omitted, so it is denied.
```

`allowed_permission_profiles` controls current permission profiles.
`allowed_sandbox_modes` also prevents full access in deployments that still use
legacy `sandbox_mode`.

Keep `approval_policy = "on-request"` or another
eligible interactive approval policy and keep an enforceable sandbox boundary.
With `approval_policy = "never"`, `:danger-full-access`, or `--yolo`, an action
can avoid creating the boundary-crossing approval request that review requires.

A network destination on the allowlist doesn't trigger review by itself. Add
explicit [command rules](https://learn.chatgpt.com/docs/agent-configuration/rules) with
`decision = "prompt"`, or configure sensitive MCP tools to require approval,
when actions inside the sandbox must still reach the reviewer.

See [Models and Trusted Access](https://learn.chatgpt.com/docs/cyber-safety) and [recommended
configuration](https://learn.chatgpt.com/docs/cyber-safety/recommended-configuration) for model access,
engagement setup, and custom agent workflows. For custom API or
Agents SDK harnesses, use [Guardrails and human review](https://developers.openai.com/api/docs/guides/agents/guardrails-approvals#review-cybersecurity-actions-before-execution).

## Reduce review volume without weakening security

If routine tasks repeatedly need approval, check which files and commands they
use. Limit access changes to what those tasks need.

- Add narrow
  [`writable_roots`](https://learn.chatgpt.com/docs/config-file/config-advanced#approval-policies-and-sandbox-modes)
  for scratch directories or neighboring repos you intentionally use.
- Add narrowly scoped [prefix rules](https://learn.chatgpt.com/docs/agent-configuration/rules). Prefer precise command
  prefixes such as `["cargo", "test"]` or `["pnpm", "run", "lint"]` over broad
  patterns such as `["python"]` or `["curl"]`. Broad rules often erase the
  boundary Auto-review is meant to guard. For cybersecurity models, the CLI
  ignores `allow` prefix rules and honors `prompt` and `forbidden` rules.

Auto-review session transcripts are retained under `~/.codex/sessions` by
default, so you can ask Codex to analyze past traffic there before changing
policy or permissions.

## Limits

Auto-review only evaluates eligible approval requests. The reviewer can
misinterpret your intent or miss a risk, especially when a task involves
untrusted content. Keep sandbox restrictions, monitoring, and workspace
policies in place.

For the research rationale and published evaluation results, see the
[Alignment Research post on Auto-review](https://alignment.openai.com/auto-review/).
