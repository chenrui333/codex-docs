---
source_type: 'learn'
source_area: 'learn_quickstart'
source_url: 'https://learn.chatgpt.com/docs/quickstart'
source_kind: 'learn_markdown'
codex_cli_versions: ["0.146.0", "0.146.1", "0.147.0", "0.148.0", "0.149.0", "0.151.0", "0.152.0", "0.152.1", "0.153.0", "0.153.2"]
codex_cli_versions_raw: ["codex-cli 0.146.0", "codex-cli 0.146.1", "codex-cli 0.147.0", "codex-cli 0.148.0", "codex-cli 0.149.0", "codex-cli 0.151.0", "codex-cli 0.152.0", "codex-cli 0.152.1", "codex-cli 0.153.0", "codex-cli 0.153.2"]
---

# Quickstart

Source: https://learn.chatgpt.com/docs/quickstart

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

## Where to use ChatGPT

Start [on the web](https://chatgpt.com) or in the [ChatGPT desktop app](https://learn.chatgpt.com/docs/app).
On a phone, use the [ChatGPT app for iOS or Android](https://learn.chatgpt.com/docs/quickstart?setup=mobile#setup-mobile-sign-in).

> Illustration: Cards compare the ChatGPT desktop app and ChatGPT on the web

## Setup

Choose your device below. For a first task you can try in the same chat,
see [Use ChatGPT for work](https://learn.chatgpt.com/docs/use-chatgpt-for-work).

The models and tools you see in the message box depend on your plan and
  workspace settings.

{/* prettier-ignore */}
<Tabs
  id="codex-quickstart-setup"
  param="setup"
  defaultTab="web"
  size="md"
  tabs={[
    { id: "app", label: "Desktop" },
    { id: "web", label: "Web" },
    { id: "mobile", label: "Mobile" },
  ]}
>

The ChatGPT desktop app is available for macOS, Windows, and Linux. Use it for
projects, local files, longer tasks, and quick chats. For supported Linux
distributions and package installation, see the
[Linux desktop app guide](https://learn.chatgpt.com/docs/linux/linux-app).

<WorkflowSteps variant="headings">
1. <h3 id="setup-app-install">Install the ChatGPT desktop app</h3>

    Choose the version for your operating system:

    <CodexAppDownloadCta client:load className="mb-4" />

2.  <h3 id="setup-app-sign-in">Open the ChatGPT desktop app and sign in</h3>

    Open the app, then sign in with your ChatGPT account.

    You may also use Codex with an API key. [Some features might not be available](https://learn.chatgpt.com/docs/pricing#feature-availability).

3.  <h3 id="setup-app-select-workspace">Choose a project or folder</h3>

    For a task that needs local files, open a folder you want ChatGPT to use.
    You can also create a project to keep related chats and files together. [Learn more about chats and projects](https://learn.chatgpt.com/docs/projects).

4.  <h3 id="setup-app-start-task">Start a chat</h3>

                - Select **ChatGPT** in the product selector, then start a new chat.
                - For a quick reply, try **Instant**. To give ChatGPT more time to reason,
                  choose a higher setting in the message box.
                - To work on code with developer tools, select **Codex** in the product selector.

                Learn more about [using ChatGPT](https://learn.chatgpt.com/docs/get-started-with-chatgpt).

          <ChatGPTModeDropdown client:visible />

5.  <h3 id="setup-app-send-message">Send your first message</h3>

    Describe your goal and add any files or context ChatGPT needs. Open an
    example in the desktop app, review the draft, and send it when you’re ready.

**Prepare a decision:**

```text
Review the reports and notes in this project, compare the options, and create a one-page decision memo with a recommendation, risks, open questions, and source links.
```

**Analyze spreadsheets:**

```text
Combine the spreadsheets in this folder, clean inconsistent records, identify the most important trends, and create a concise report with charts and plain-English takeaways.
```

**Improve this app:**

```text
Inspect this app, identify one high-impact usability improvement, implement it, update the relevant tests, and verify the result on mobile and desktop.
```

Explore more [use cases](https://learn.chatgpt.com/use-cases).

</WorkflowSteps>

You can start in your browser and return to the conversation later.

<WorkflowSteps variant="headings">
1. <h3 id="setup-web-sign-in">Open ChatGPT and sign in</h3>

    Go to [ChatGPT](https://chatgpt.com) and sign in with your ChatGPT account.

2.  <h3 id="setup-web-select-workspace">Start a chat or choose a project</h3>

    Start a chat or select a project. Projects can include chats, files, and instructions.

3.  <h3 id="setup-web-start-task">Adjust reasoning if needed</h3>

                Try **Instant** for a quick reply. ChatGPT may use higher reasoning
                for a more involved request. To choose a setting yourself, open
                the model or reasoning control in the message box.

                Learn more about [using ChatGPT](https://learn.chatgpt.com/docs/get-started-with-chatgpt).

> Illustration: The web composer’s thinking effort control opens a slider with Instant on the left.

4.  <h3 id="setup-web-send-message">Send your first message</h3>

    Open an example in ChatGPT, edit the draft, and add any files or context
    it needs before you send it.

**Make a decision:**

```text
Research whether I should [decision], compare the best options, explain the tradeoffs for my situation, and recommend one with citations.
```

**Daily briefing:**

```text
Every weekday at 8:00 a.m., review my connected calendar and recent messages, then send me a briefing with today’s priorities, meeting prep, replies I owe, and blockers.
```

**Plan an event:**

```text
Help me plan my event. Ask me about the occasion, guests, date, location, budget, and anything else you need. Then create a timeline, budget, invitation copy, and checklist, and publish a Site I can use to invite guests and collect RSVPs.
```

</WorkflowSteps>

<WorkflowSteps variant="headings">
1. <h3 id="setup-mobile-sign-in">Open the ChatGPT app</h3>

    On iOS or Android, sign in and start a new chat.

2. <h3 id="setup-mobile-effort">Adjust reasoning if needed</h3>

   Tap the message box. If you see an effort dial, tap it to review your
   choices. Try **Instant** for a quick answer or a higher setting for a
   task such as creating slides from your notes.

> Illustration: The effort dial in the mobile composer opens a slider for the next message.

3. <h3 id="setup-mobile-send">Send your message</h3>

   Describe what you need and attach any source files. In a supported
   conversation you can change effort again before sending a follow-up.

</WorkflowSteps>

</Tabs>

## Next steps

For development in a terminal or editor, try [Codex CLI](https://learn.chatgpt.com/docs/codex/cli) or the
[Codex IDE extension](https://learn.chatgpt.com/docs/codex/ide). For remote coding tasks, select **Work in** >
**Cloud** on the web or desktop, or open **Codex** on mobile. Use the default
environment if available, or [prepare a reusable cloud environment](https://learn.chatgpt.com/docs/environments/cloud-environments#create-and-publish-an-environment).

[Learn more about the ChatGPT desktop app](https://learn.chatgpt.com/docs/app)

Use the ChatGPT desktop app to work with your local projects.

[Import your setup](https://learn.chatgpt.com/docs/import)

Bring supported setup, projects, and recent work into ChatGPT.
