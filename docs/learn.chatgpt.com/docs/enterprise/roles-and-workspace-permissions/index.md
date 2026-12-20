---
source_type: 'learn'
source_area: 'learn_enterprise'
source_url: 'https://learn.chatgpt.com/docs/enterprise/roles-and-workspace-permissions'
source_kind: 'learn_markdown'
codex_cli_versions: ["0.146.0", "0.146.1", "0.147.0", "0.148.0", "0.149.0", "0.151.0", "0.152.0", "0.152.1", "0.153.0", "0.153.2"]
codex_cli_versions_raw: ["codex-cli 0.146.0", "codex-cli 0.146.1", "codex-cli 0.147.0", "codex-cli 0.148.0", "codex-cli 0.149.0", "codex-cli 0.151.0", "codex-cli 0.152.0", "codex-cli 0.152.1", "codex-cli 0.153.0", "codex-cli 0.153.2"]
---

# Roles and workspace permissions

Source: https://learn.chatgpt.com/docs/enterprise/roles-and-workspace-permissions

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

**Unified Chat and Work (Beta)**

If your workspace offers the preview, you may see Chat and Work permissions
together under **Chat**. [Compare the permission labels in both views](#review-work-local-and-work-cloud-permissions)
before you change access for a role.

Different settings cover different parts of your organization's ChatGPT
experience. Giving someone access in one area doesn't automatically give them
access in another. Use this page to see how the six control boundaries work
together, then follow the linked guidance for current setup steps.

In workspace settings, **Codex and Work Local** combines local Codex and Work
access under **Allow members to use Codex and Work Locally**. Other workspaces
separate **Codex Local** and **Work Local** into independent sections. In that
layout, **Allow members to use Codex locally** grants local Codex access, and
**Use Work locally** grants local Work access. Enabling one doesn't grant
access to the other. These labels identify workspace permissions, not separate
products or clients. Token permissions and credential lifetime limits appear
in either an **Access tokens** section or the local-access section, depending
on the workspace. Managed configuration is a separate layer that constrains
supported runtime behavior for covered capabilities in those clients. Features
and effective requirements can differ by client and version.

## Understand the control boundaries

| Boundary          | What it controls                                                                                                                                                                                      | What it doesn't control                                                                          | Current source                                                                                                                                                                                           |
| ----------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ChatGPT workspace | Membership, seats, built-in administration roles, and role-based access to supported workspace features                                                                                               | Local agent permissions, Platform API organization access, or permissions in a connected service | [ChatGPT workspace access](https://help.openai.com/en/articles/8266401-managing-members-seat-types-roles-and-access-in-chatgpt-enterprise) and [RBAC](https://help.openai.com/en/articles/11750701-rbac) |
| Local clients     | Runtime behavior for covered capabilities in the ChatGPT desktop app, Codex CLI, and IDE extension, including approvals, filesystem and network access, permission profiles, and allowed integrations | A ChatGPT seat, feature or model entitlement, or access to external data                         | [Managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration) and [Permissions](https://learn.chatgpt.com/docs/permissions)                                                                                                   |
| Codex cloud       | Eligibility to use hosted Codex workflows and the cloud environments made available to the user                                                                                                       | Local runtime policy or the repository permissions granted by a source system                    | [Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments)                                                                                                                                             |
| Platform API      | Organization and project membership, API keys, model access, usage, and billing for API-authenticated work                                                                                            | ChatGPT workspace membership, local-client access, or Codex cloud access                         | [OpenAI API Platform](https://platform.openai.com/docs/overview)                                                                                                                                         |
| Plugins           | Plugin availability and installation, bundled skills, connector access, and supported connector actions                                                                                               | Authorization in the connected service or broader local and cloud runtime permissions            | [Plugin controls](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors)                                                                                                                                                 |
| Connected systems | Which repositories, files, messages, and actions the authenticated account can access in the source system                                                                                            | ChatGPT workspace, plugin, Codex cloud, or Platform API entitlement                              | The connected service's administration and access controls                                                                                                                                               |

A request must pass every boundary that applies to it. For example, workspace
access can make a plugin available, but the connected service still decides which
data the signed-in account can read. A local permission profile can restrict a
run in a supported local client, but it can't grant a workspace feature or
model.

## Assign workspace access

ChatGPT workspace administration separates product access from administrative
authority.

### Understand the difference between a seat, an admin role, and a custom role

A seat determines which product surfaces a member can access. Depending on the
workspace plan, available seat types can include ChatGPT and Codex seats.

Built-in workspace roles determine administrative authority. The **Owner** role
manages workspace-wide settings, the **Admin** role manages supported operations
and groups, the **Member** role doesn't have administrative rights, and the
**Analytics Viewer** role can access workspace analytics.

Custom roles define which supported features a member can use. They don't
replace seat or plan eligibility, grant permissions in a connected system, or
change local runtime requirements.

  <iframe
    src="https://player.vimeo.com/video/1215495812"
    title="Role-based access control walkthrough"
    loading="lazy"
    allow="autoplay; fullscreen; picture-in-picture"
    allowFullScreen
    referrerPolicy="strict-origin-when-cross-origin"
    class="h-full w-full border-0"
  ></iframe>

### Set the workspace default, then create targeted custom roles

Workspace owners can create custom roles for role-based access control (RBAC)
and assign them through groups or directly to members where supported.
Workspace settings establish the baseline for eligible permissions. Groups can
be manually managed or SCIM-synced, and a member can receive more than one custom role.

For eligible permissions, **Default** inherits the workspace setting, **On**
grants access through that role, and **Off** does not grant access through that
role. Available permission states can vary by feature.

Ordinary role permissions combine additively. For example, **On** in one role
allows a feature even if another role sets it to **Off**. Review direct and group
role assignments.

Lockdown Mode restrictions and product eligibility still apply when an ordinary
role grants access. For plugins,
see [plugin access troubleshooting](https://learn.chatgpt.com/docs/enterprise/apps-and-connectors#troubleshoot-disabled-by-admin).

### Review Work Local and Work Cloud permissions

Configure **Cloud browser use** and **Cloud network access** under **Admin Console > Permissions & roles > Workspace capabilities > Cloud computer capabilities**. These shared capabilities are available to Work Cloud and dots and can be configured independently of Work Cloud access. A Work task still needs Work access and permission to use each capability it requires. Review browser access and code or shell network access separately. Disabling one does not automatically disable the other.

When your workspace offers **Work Local** and **Work Cloud**, check both the
workspace default and each applicable custom role. Work is available only to
eligible workspaces, and available controls can differ by plan, workspace
configuration, and rollout. A role can't expand the access allowed by a
member's seat.

In **Admin Console > Permissions**, select the workspace default or the role
you want to check. The permission labels depend on your Admin Console view.

{/* Preserve the capital A in the Admin Console label. */}

- **Separate Chat and Work sections.** Under **Chat**, check **Enable Chat**
  if available. Under **Work**, check **Use Work**.
- **Combined Chat section.** Under **Chat**, check **Use instant chat** if
  available. Open **Use Agentic reasoning and tools** to review local and
  cloud access. Under **Cloud**, check **Allow local computer access** if
  members need files on a connected computer.

In either view, check **Locally on the ChatGPT desktop app** and
**In the cloud on ChatGPT web, mobile, and desktop** separately.

In the Enterprise preview, a member's permissions determine where new
desktop tasks run.

- **Work Local and Work Cloud.** New tasks run in the cloud. Members can't
  choose to run them locally. Work Local alone doesn't give cloud tasks access
  to files on a connected computer. If a team needs those files, review the
  [local computer access requirements](https://learn.chatgpt.com/docs/enterprise/cloud-local-access#enable-local-computer-access)
  before you turn on the setting for their role.
- **Work Local only.** Tasks continue to run on the member's computer.
  Members can use **Instant** on the web. For deeper reasoning, they need
  the latest version of the ChatGPT desktop app.

During the Enterprise beta, the default model for Sol reasoning levels
depends on the member's access:

- **Work Cloud, with or without Work Local.** The slider uses **GPT-6.2 Sol**
  by default. To use **Fast** or **Ultrafast**, members with access to those
  speeds must open the model picker and choose **Older models** →
  **GPT-6.2 Sol Work**.
- **Work Local only.** The desktop slider already uses **GPT-6.2 Sol Work**.
  Members with access to **Fast** or **Ultrafast** don't need to switch models.

**Work Cloud** governs supported ChatGPT tasks in the cloud. When the
controls are independent, **Work Local** without **Work Cloud** allows local
work in the ChatGPT desktop app but doesn't allow members to start cloud tasks.
Local Codex access uses **Allow members to use Codex locally** in **Codex
Local**. Changing **Use Work locally** doesn't change local Codex access or
replace local runtime requirements.

Some workspaces instead show the combined **Codex and Work Local** section. In
that layout, **Allow members to use Codex and Work Locally** controls both
products.

For current eligibility and settings, see
[usage and availability for ChatGPT and Codex](https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex).

Because available seats, roles, and permissions change with product and plan
updates, use the Help Center for the current permission list and setup
procedure:

- [Manage members, seat types, roles, and access](https://help.openai.com/en/articles/8266401-managing-members-seat-types-roles-and-access-in-chatgpt-enterprise)
- [Configure role-based access control](https://help.openai.com/en/articles/11750701-rbac)
- [Manage groups](https://help.openai.com/en/articles/9083985-group-permissions-in-gpts)

### Review Codex Cloud access and environment administration

Review these permissions separately:

| Permission                        | What it controls                                            |
| --------------------------------- | ----------------------------------------------------------- |
| **Use Codex in the cloud**        | Access to run tasks in Codex Cloud                          |
| **Manage workspace environments** | Creating and editing environments shared with the workspace |

**Manage workspace environments** sits under **Use Codex in the cloud**,
requires Cloud access, and is off by default. Review its grants before rollout.
Members with Cloud access can create and edit their own personal environments
without the management permission. Access to a shared environment doesn't by
itself grant authority to change its configuration.

Verify both workflows with representative identities: a member using an
environment and the person responsible for managing it. Each still needs the
appropriate access in connected repositories and services. See
[Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments) for setup and sharing,
and the [admin rollout guide](https://learn.chatgpt.com/docs/enterprise/admin-setup#step-5-configure-codex-cloud)
for cloud policy planning.

### Local computer access with Work Cloud

A workspace owner can enable **Allow local computer access** for eligible users. Enable Work Cloud for the intended users. **Allow local computer access** is nested under Work Cloud. You do not need to enable **Use Codex locally on the ChatGPT desktop app**. Members must sign in with ChatGPT to the intended workspace. If `enforce_residency` is enabled in any cloud policy, **Allow local computer access** is disabled for both Work and dots. This safeguard does not configure workspace residency or, by itself, disable Work Cloud or dots.

Before enabling sync, review Agent Security requirements for local execution. If you currently deliver policies only through MDM, review the applicable local policy order before configuring Agent Security. For local execution, MDM and legacy managed-device requirements rank above Agent Security, while the system requirements file ranks below it. Supported Global policy governs cloud orchestration when managed policy is enabled; local execution requirements govern the connected computer. Work cloud containers retain existing Work Cloud policies.

Use the policy API to manage Global settings. To manage Local or Codex Cloud settings, use the Agent Security UI. Existing Global API workflows remain available after migration. Test your scripts and Terraform integrations, and confirm that policy assignments and ordering are unchanged.

Set and verify access:

- Keep the workspace default appropriate for the wider organization.

- Assign supported custom roles to the users or groups who need access.

- Review every applicable role. Turning a permission off in one ordinary role does not remove access granted by another.

- Test access with a member who has the intended permissions.

Review seats, connected-app access, operating-system permissions, and Codex
Local access separately. Members can keep workspace access after you turn off
local computer access. For the effect on running tasks, see the
[rollout guide](https://learn.chatgpt.com/docs/enterprise/admin-setup#if-you-need-to-turn-local-computer-access-off). For policy scope and compatibility requirements,
see [Managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration) and the
[Work admin FAQ](https://learn.chatgpt.com/docs/enterprise/work-admin-faq).

### Control Computer History access

[Computer History](https://learn.chatgpt.com/docs/customization/computer-history) is off by default for
Business and Enterprise workspaces. Members cannot turn it on until a workspace
owner explicitly grants access. Enterprise workspace owners can grant access
by role:

1. Open [**Workspace Settings > Permissions & roles**](https://chatgpt.com/admin/settings).
2. Find **Computer History** and choose the workspace role that should have
   access.
3. Turn on **Enable Computer History** for that role.

This permission only allows assigned members to turn on Computer History; it
does not turn on the feature for them. Each member must opt in from the ChatGPT
desktop app on macOS and can choose which apps and websites contribute. Members
without the required workspace permission cannot enable the feature through
local settings.

## Apply local runtime policy

Local runtime policy constrains covered capabilities in the ChatGPT desktop
app, Codex CLI, and IDE extension. Cloud-managed requirements additionally
depend on supported ChatGPT sign-in and plan eligibility. Permission profiles
and managed requirements can constrain commands, filesystem access, network
access, approvals, and other local runtime behavior. They don't change the
user's seat, workspace role, model entitlement, or permissions in an external
system.

Users can select a built-in or custom permission profile when local policy
allows it. Administrators can distribute defaults and requirements through the
supported managed-configuration channels. See [Permissions](https://learn.chatgpt.com/docs/permissions)
for profile behavior and [Managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration)
for requirements, delivery, and precedence.

## Related docs

- [Admin rollout guide](https://learn.chatgpt.com/docs/enterprise/admin-setup)
- [Groups and provisioning](https://learn.chatgpt.com/docs/enterprise/groups-and-provisioning)
- [User lifecycle management](https://learn.chatgpt.com/docs/enterprise/user-lifecycle)
- [Workspace model availability](https://learn.chatgpt.com/docs/enterprise/workspace-model-availability)
- [Access tokens](https://learn.chatgpt.com/docs/enterprise/access-tokens)
- [Managed configuration](https://learn.chatgpt.com/docs/enterprise/managed-configuration)
- [Authentication](https://learn.chatgpt.com/docs/auth)
