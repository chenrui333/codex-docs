---
source_type: 'learn'
source_area: 'learn_enterprise'
source_url: 'https://learn.chatgpt.com/docs/enterprise/dots-admin-guide'
source_kind: 'learn_markdown'
---

# Manage dots permissions and capabilities

Source: https://learn.chatgpt.com/docs/enterprise/dots-admin-guide

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

A dot is a personal agent in ChatGPT that can take on ongoing work, use connected apps, and delegate tasks to ChatGPT or Codex. You choose who can use dots, configure their capabilities, and manage personal dots across your workspace. Members connect their accounts and tell their dots what to work on.

**[dots security guide](https://learn.chatgpt.com/docs/enterprise/dots-security)**

Use the dots security guide for a detailed review with your security team. This admin guide covers workspace setup, access, and day-to-day management.

For current availability, supported plans, and workspace settings, see [Managing dots in ChatGPT workspaces](https://help.openai.com/en/articles/20001554-managing-dots-in-chatgpt-workspaces).

## Find what you need

| If you need to…                                    | Start here                                                                                                                        |
| -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Give a group access                                | [Set up dots for work](#set-up-dots-for-work)                                                                                     |
| Choose who can take meeting notes                  | [Manage access to dots in meetings](#manage-access-to-dots-in-meetings)                                                           |
| Choose which data and tools a dot can use          | [App access](#2-configure-app-access) and [computer capabilities](#available-admin-controls)                                      |
| Manage email and Slack access                      | [Communication channels](#3-configure-communication-channels)                                                                     |
| Review usage before expanding a pilot              | [Usage counts](#monitor-usage) and [billing terms](#access-and-billing)                                                           |
| Find, pause, resume, or delete a personal dot      | [Manage dots in your workspace](#manage-dots-in-your-workspace)                                                                   |
| Track adoption or investigate an action            | [Monitor usage](#monitor-usage) and [Review admin activity and compliance records](#review-admin-activity-and-compliance-records) |
| Remove access when someone changes roles or leaves | [Manage access changes](#manage-access-changes)                                                                                   |

## Access and billing

Giving members access doesn’t create a dot for them. Each member chooses whether to set up a personal dot.

Before expanding a pilot, check the Help Center for [current availability and access defaults](https://help.openai.com/en/articles/20001554-managing-dots-in-chatgpt-workspaces) and [Enterprise pricing and billing](https://help.openai.com/en/articles/20001641-pricing-and-billing-for-dots-in-chatgpt-enterprise).

## Set up dots for work

### 1. Configure role-based access

Before enabling dots, ask your workspace security administrator to check **Admin Console** > **Agent Security** > **Global** > **Requirements**. Under **Approval policies**, allow **Ask when needed**. Under **Allowed approval reviewers**, allow **Automatic review**. Neither has to be the default. Keep existing defaults and other allowed values, and check for conflicts with saved policies.

Workspace owners manage access through workspace defaults and custom roles. To give selected groups access, keep the workspace default off and assign a custom role to those groups. Check every role assigned to a member: if one role grants access, turning it off in another role won't remove it.

Review these permissions in **Permissions**:

- **Use dots**: Allow members to use dots.

- Allow members to connect their dots to Slack where available.

- **Allow local computer access**: Allow dots to use a member’s connected computer. Local access is unavailable if a Codex or ChatGPT Work policy targets a specific operating system. Dots can still use a cloud computer if your workspace allows it.

- **Use custom rules for dots**: Allow members to add or edit rules for their dots.

For role creation, assignment, and access checks, see the [role-based access control guide](https://learn.chatgpt.com/docs/enterprise/roles-and-workspace-permissions#set-the-workspace-default-then-create-targeted-custom-roles).

1. Open **Admin Console** > **Permissions**.

2. Under Permissions &gt; Workspace default &gt; Workspace capabilities, enable **Use dots** if it should be available by default; otherwise grant access through a custom role.

3. Set Slack participation and custom dot rules. Local computer access requires a separate admin opt-in; review [local computer access setup](https://learn.chatgpt.com/docs/enterprise/cloud-local-access#enable-local-computer-access) before enabling it.

4. Under **Let agents use cloud computers**, review **Use a browser**, **Allow network access**, and **Allow computer use** where your policies allow browsing websites, accessing online services, and interacting with apps. Review both workspace defaults and custom roles.

5. Under Workspace capabilities, set Use password manager according to your workspace policy.

6. Wallet is off by default for Enterprise workspaces. Once the setting is available, go to **Admin Console → Permissions → Workspace capabilities → Use Wallet** to give eligible members access. Members must review and approve each Wallet payment using biometrics.

7. Save your changes. For a group pilot, compare the effective permissions of a member in the group with those of someone outside it. If both have access, check the workspace default and each person's roles for another **Use dots** grant.

When you enable dots, you may be asked to turn on cloud computer capabilities that are still off. Dots, Work Cloud, and team automations share these permissions. Choose the capabilities your organization's policies allow.

To review them later, go to **Admin Console** > **Permissions** > **Workspace default** > **Workspace capabilities** > **Let agents use cloud computers**. Local computer access is a separate opt-in.

Members still need to complete [Slack](https://learn.chatgpt.com/docs/dots/channels#slack) and [local-computer setup](https://learn.chatgpt.com/docs/dots/computers-and-apps#connect-your-computer) after you enable access. Supported app connections they've already set up may be available to their dot.

### 2. Configure app access

A personal dot can use its owner's existing ChatGPT app connections. Through each connection, it can read or change only what the connected account permits and the workspace allows. When setting up access, check:

1. **Which apps members can use.** Set available apps and allowed actions in [Plugin controls](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors).
2. **What the connected account can access.** Check the account's permissions in the source app. Enabling dots doesn't give it access to every shared drive, channel, or document.
3. **When approval is required.** Check the connected app's approval setting for the specific action, such as sending a message. Enabling the app alone does not authorize a send. See [app permissions](https://help.openai.com/en/articles/20001495-managing-app-permissions-in-chatgpt) for the options.

A read-only connection prevents a dot from editing a shared document through that app. If the workflow also uses a browser, check the account the dot uses on the website. That account may have permission to edit the same document. See [how permissions apply in each environment](https://learn.chatgpt.com/docs/enterprise/dots-security#controls-by-work-environment).

For Auto-review and the difference between authorizing a draft and authorizing a send, see [approvals and unattended work](https://learn.chatgpt.com/docs/enterprise/dots-security#set-rules-for-approvals-and-unattended-work).

### 3. Configure communication channels

#### Email

During the Enterprise email preview, **Use dot’s email** is off by default. This setting controls the dot’s own address, independently of connected email apps. A member can forward a thread to that address without giving the dot access to the rest of their inbox.

Only the owner can give a dot a task by email. With the updated Enterprise email experience, messages from the dot’s own address go only to its owner, even if the owner includes other people in **To** or **Cc**. Those people still receive the original message from the owner. See [email permissions and recipients](https://learn.chatgpt.com/docs/enterprise/dots-security#email-your-dot) and [current email availability and recipient rules](https://help.openai.com/en/articles/20001732-set-up-and-use-your-dots-email).

#### Slack

Members can connect Slack to their dot in two ways:

| Setup                                              | Member experience                                                                                              | What to configure                                                           |
| -------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| Connect the member’s Slack account through Plugins | Members talk to their dot in ChatGPT. It can use their Slack connection without having its own Slack identity. | Slack plugin access, the connected account, allowed actions, and approvals. |
| Give the dot its own Slack identity                | The owner can message or mention the dot in Slack, and its posts are visible to people in that conversation.   | Dots messaging permission, Slack app approval, and each member’s dot setup. |

Turning off a dot's Slack identity doesn't remove its access through the member's connected Slack account. Check both when removing Slack access. For member setup, see [Messaging](https://learn.chatgpt.com/docs/dots/channels#slack).

**Before members connect their dots to Slack**

- **ChatGPT workspace owner:** Enable **Use dots** and the permission to connect dots to Slack for the intended members through workspace defaults or custom roles.

- **Slack workspace owner or app manager:** Ensure the ChatGPT app is installed in Slack. Approve app requests if required by your workspace. See [Slack’s app approval guidance](https://slack.com/help/articles/360024269514-Manage-app-requests-for-your-workspace).

- **Each member:** Connect your dot to Slack from its profile. See [Message your dot in Slack](https://learn.chatgpt.com/docs/dots/channels#slack).

Enabling the ChatGPT permission does not install an app in Slack or connect a member’s dot.

### Manage access to dots in meetings

Members can use a personal dot to take notes during a meeting and ask it questions privately. They need the ChatGPT app for macOS (version 26.1218.0 or later). Meeting notes are available globally in eligible Business and Enterprise workspaces at no extra charge, including workspaces with US, EU, or APAC data residency. Workspaces with EU inference residency are also eligible.

- **Business Standard and Business Premium** workspaces have meeting notes on by default.
- **Enterprise** admins can turn on meeting notes for selected roles or the whole workspace during the admin preview. Meeting notes are off by default during the preview and on by default afterward.

**What happens when a member starts taking notes?** The app sends audio from the member’s microphone and computer to OpenAI for transcription. The dot follows the live transcript without joining the call or notifying participants. By enabling dots in meetings, you are responsible for ensuring that workspace members have the permission of all conversation participants before recording a call or meeting. Members must get everyone’s permission each time before selecting **Take notes** and select **Stop** when they’re done. Only the member who takes notes can see them unless they share them.

**Review retention before granting access.** In the Admin Console, go to **Features** > **Dots** > **Settings** > **Meetings**. Check **Workspace retention and filtering** before members start taking notes.

- **Audio.** By default, OpenAI deletes audio after processing. For error recovery, the app can keep a separate copy of the audio on the member’s Mac for up to 24 hours. Admins can’t change this local retention period.
- **Transcripts.** By default, the workspace keeps raw transcripts indefinitely. If you create filtered transcripts, the workspace keeps them indefinitely too. To create a filtered transcript, select **Filter transcripts** > **Set prompt** and describe what to remove. Set retention for the raw and filtered transcripts separately.
- **Meeting notes.** Members can find their notes in **Space** > **Meetings**. Your workspace’s Space retention policy applies to these notes.

For audio sent to OpenAI and each type of transcript, you can set the workspace to delete the data after processing or keep it for 24 hours, 48 hours, 7 days, 30 days, 90 days, or indefinitely. Members can’t override these settings.

**Set and verify access.** Under **Access by role**, use **Enable local meetings** to grant access to the workspace or selected roles. Role settings override the workspace default. Members can also turn off meeting notes for their own dot. To limit access, leave the default off and enable local meetings only for the roles you choose.

Ask a member in an allowed role to open **Meetings** in their personal dot’s chat and check for **Take notes**. If you restricted access, verify that an excluded member can’t start taking notes. To remove access, check the workspace default and every role assigned to the member. Turn off local meetings where needed and test again.

**Switching from Record?** Record retires with ChatGPT Classic. Before switching, verify that members can take notes with their dot.

Show members how to [take meeting notes with their dot](https://learn.chatgpt.com/docs/dots/meetings). For more details, see the Help Center article on [Dots in meetings](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot#get-permission-to-listen-to-a-meeting).

### Verify an approved workflow

After configuring access, test the workflow with the member, connected accounts, and computer environment intended for the work. Use disposable documents and test recipients.

1. **Check effective permissions.** Review workspace defaults and every assigned role. Confirm which apps, cloud capabilities, and local connections the workflow needs.
2. **Prepare a draft from an allowed source.** Check the source, connected account, and output. If the workflow uses both an app and a signed-in website, use the same test document in each. For a read-only workflow, check that the dot can summarize the document and that each access method blocks edits.
3. **Test approval behavior.** Use a harmless action and test recipient. Record the instruction, any approval request, and the final state in the receiving service. A written policy alone does not create a product-enforced restriction.
4. **Review available records.** Check activity and compliance records to confirm which parts of the test you can reconstruct. Document any missing records.

Compare the result with the requirements approved by your security team. Resolve any gaps in required restrictions or records before using the workflow with affected data.

## Available admin controls

| **Area**                            | **Admin capability**                                                                                                      |
| ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| Access to dots                      | Grant or revoke dots access through workspace permissions.                                                                |
| Cloud and connected local computers | Control Use a browser, Allow network access, Allow computer use, Use password manager, and local-computer access.         |
| Wallet                              | Give eligible members access to Wallet. Off by default for Enterprise workspaces.                                         |
| Messaging and participation         | Manage Slack participation and the dot's own email address where available.                                               |
| Connected apps                      | Set available apps and allowed actions through [Plugin controls](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors).                  |
| Custom dot rules                    | When disabled, members cannot add or edit custom rules, and their saved personal rules do not apply.                      |
| Models                              | Enterprise model controls and defaults do not apply to the main dot. Review delegated ChatGPT and Codex tasks separately. |

For cloud browser site rules and network settings, see [browser, network, and device access](https://learn.chatgpt.com/docs/enterprise/dots-security#review-browser-network-and-device-access). For connected computers and delegated tasks, see [controls by work environment](https://learn.chatgpt.com/docs/enterprise/dots-security#controls-by-work-environment).

## Review availability and data requirements

Before enabling dots, review current availability in [Getting started with your dot](https://help.openai.com/en/articles/20001530-getting-started-with-your-dot) and the workspace notices shown during setup. Use the Help Center’s [Data residency and inference residency for ChatGPT](https://help.openai.com/en/articles/9903489-data-residency-and-inference-residency-for-chatgpt) for current regional availability and coverage; review the security guide’s [eligibility and data requirements](https://learn.chatgpt.com/docs/enterprise/dots-security#confirm-eligibility-and-data-requirements) for additional rollout considerations. Confirm that your workspace configuration, any applicable business associate agreement (BAA), and the intended workflow meet your organization's requirements before enabling access.

Check requirements for the dot itself, tasks it delegates to ChatGPT or Codex, and any connected computer. For cloud browser, network, and computer use, see [cloud security](https://learn.chatgpt.com/docs/enterprise/chatgpt-work-cloud-security). For work on employee devices, see [local computer access](https://learn.chatgpt.com/docs/enterprise/cloud-local-access).

## Manage dots in your workspace

Open **Admin Console** > **Dots** to see the personal dots created in your workspace. Use the inventory to find a dot and review its owner and status, then open its details to manage it.

### Review a dot's details

The details include the member who created the dot, its active or paused status, its identity, and its Slack connection status. The identity is the dot's service account, or its dot ID when a service account isn't available. Connection status shows whether Slack is connected; the [messaging permission](#3-configure-communication-channels) controls who can set up that connection.

### Pause and resume a dot

Workspace owners and admins can pause or resume a personal dot in Admin Console. An admin pause prevents the member from resuming the dot. Check the inventory to confirm that its status is paused.

Resuming a dot restores its previous user state. A dot that was active becomes active again; a dot that the member had already paused stays paused.

### Delete a dot

Only workspace owners can delete a personal dot in Admin Console. If you’re a workspace admin without the owner role, ask a workspace owner to delete the dot. After deletion completes, it no longer appears in the inventory. Deletion removes the dot's context; it does not preserve the dot for later resumption.

Files, Codex threads, and ChatGPT conversations the dot created are stored separately and aren't deleted with it. Review and delete those items in their respective locations when needed. Use pause when you want to preserve the dot and resume it later.

### Revoke and restore access

Before you end a pilot, open [each dot's details](#review-a-dots-details) and record its ID. Ask members to check **Activity** and **Scheduled** for work to stop or hand over. Admin access doesn't include these personal views. Independent schedules and delegated ChatGPT or Codex tasks can continue after a dot stops.

To remove a member's permission to use dots, review the workspace default and every role assigned directly or through groups. Remove every applicable **Use dots** grant. Turning off one role's permission does not remove access if another role still grants it.

| Change                               | What happens to the dot                                                                | What to check                                                                       |
| ------------------------------------ | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Revoke the member's dots permission  | The dot pauses. The member can't see or resume the dot until you restore access.       | Check that the member's effective permissions no longer include **Use dots**.       |
| Restore the member's dots permission | The dot returns to its previous user state. If it was active, it becomes active again. | Check the restored permission and whether the dot is active or remains user-paused. |

After you revoke access, the dot is marked disabled. The inventory filters exclude disabled dots, so a dot can disappear from the list without being deleted.

For offboarding, also review the connections and delegated work in [Manage access changes](#manage-access-changes).

## Monitor usage

Workspace analytics includes enabled-dot counts and total active users of dots. Enabled dots are dots that are not paused. Use these measures together to understand how many dots are enabled and how many people are using them.

For daily reporting by member or workspace, use the [Analytics API](https://learn.chatgpt.com/docs/enterprise/analytics-api). The daily usage endpoint `/v1/analytics/workspaces/{workspace_id}/usage` identifies dots with `client_id = DOTS`.

Suppose you give 20 people access to dots. If 12 create a dot and you pause 2, the pilot has **10 enabled dots**. The daily active user count can be lower. It counts members who sent their dot a message that day. Background work alone doesn't count.

When reviewing usage, check ChatGPT Work and Codex reports for separate tasks a dot started. For current terms, see [Pricing and billing for dots in ChatGPT Enterprise](https://help.openai.com/en/articles/20001641-pricing-and-billing-for-dots-in-chatgpt-enterprise) in the Help Center.

## Review admin activity and compliance records

Audit logs capture admin actions on dots, including pause, resume, delete, manage, and saved-tier changes. Use these records to review changes made by administrators.

To investigate work a dot has done, use the [Compliance API](https://learn.chatgpt.com/docs/enterprise/compliance-api#confirm-the-administration-boundaries). Supported dots records include user prompts and responses, supported tool-call events, and connected-app MCP calls and results. Dots-attributed records use `client_id = DOTS`; the agent object includes the dot ID, name, and type when available.

Workspace owners or admins can select their workspace in Admin Console, then open **Credentials** > **Admin keys** and create a key with the appropriate available permissions: `enterprise.analytics.usage.read` for unified usage reporting, or `CODEX_LOG` access for dots compliance records. Only workspace owners can grant broad compliance or **Conversation messages** access where supported. Use the [Admin API reference](https://chatgpt.com/public/admin/api-reference) to list and download compliance JSONL files and select records with `client_id = DOTS`.

### Check records for an investigation

To see who paused a dot, find its ID in the audit log. To check whether a dot posted a message in Slack, compare the tool call in the compliance records with the message in the destination channel. See [how to trace an action](https://learn.chatgpt.com/docs/enterprise/dots-security#trace-an-action).

To follow a delegated task, [check the agent trace](https://learn.chatgpt.com/docs/enterprise/compliance-api#verify-your-first-agent-trace) for the steps the dot assigned and the results it received. Traces can be incomplete or redacted. Verify the outcome in the destination app.

### Review a personal dot’s memory

An activity record can show that a dot requested a file. It doesn’t show everything the dot remembered. To review the dot’s current context, use the workspace ID and the full dot ID from the Admin API to [request a memory summary](https://learn.chatgpt.com/docs/enterprise/dots-security#review-a-personal-dots-memory-summary). The summary can omit details and excludes private research notes and earlier versions.

Protect downloaded records according to the sensitivity of the messages and connected data they contain.

## Manage access changes

For planned changes, [review the member's work before removing access](#revoke-and-restore-access). If the member is unavailable, check any tasks and schedules you can access and record what you couldn't verify.

1. **Remove dots access.** Check the workspace default and every role assigned directly or through groups. Remove each permission that grants access; any remaining grant can keep it enabled.
2. **Check connected accounts and devices.** Review plugin authorizations, website sessions, local computer access, and the dot's Slack identity. Each has its own settings.
3. **Decide what happens to ongoing work.** Review the [pause and deletion controls](#manage-dots-in-your-workspace), then check active tasks, recurring schedules, and tasks delegated to ChatGPT or Codex separately. Decide what should stop and who should take over any remaining responsibilities.
4. **Delete data where needed.** Access changes and deletion are separate steps. Follow the deletion process for the dot's context and any files or tasks stored elsewhere.

For adding and removing workspace members, see [User lifecycle management](https://learn.chatgpt.com/docs/enterprise/user-lifecycle). For dots access removal, see [Managing dots in ChatGPT workspaces](https://help.openai.com/en/articles/20001554-managing-dots-in-chatgpt-workspaces).

### Record access-removal results

After completing the access-change checklist, record which permissions, app authorizations, website sessions, computer connections, and messaging identities were removed. Check active work and schedules separately, including work delegated to ChatGPT or Codex. Record any work that remains active and its responsible owner.

Removing access does not reverse actions already completed in another service. Check the receiving service when an action needs to be undone.

### Respond to an unexpected action

Pause the dot from Admin Console, confirm its paused status in the inventory, and ask the member to review the affected task. Save the task link and available activity records, check the app or computer permissions involved, and follow your organization's incident process. Whether you can undo an action depends on the action and the service.

## Help members work well with dots

Help members choose how to handle a project update based on how often they need it.

- For a quick answer, ask ChatGPT what changed in today's notes.
- For a one-time task, ask ChatGPT to turn the notes and project plan into a brief.
- For ongoing work, ask a dot to check those sources every Friday and draft an update for review.

Asking for a draft keeps the member in charge of sharing it. “Post the approved update in the team channel every Friday” also gives the dot permission to post.

If your organization restricts model use, review [which model controls apply](https://learn.chatgpt.com/docs/enterprise/dots-security#controls-by-work-environment). Enterprise model controls and defaults don't apply to the main dot conversation. Tasks a dot delegates to ChatGPT or Codex follow that product's model permissions.

Members should check important results and know how to review activity, change a schedule, and pause their dot. Share [Getting started](https://learn.chatgpt.com/docs/dots/getting-started), [Tasks and memory](https://learn.chatgpt.com/docs/dots/tasks-and-memory), and [Controls](https://learn.chatgpt.com/docs/dots/controls) to help them get started.
