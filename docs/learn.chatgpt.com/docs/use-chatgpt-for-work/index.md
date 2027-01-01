---
source_type: 'learn'
source_area: 'learn_use_chatgpt_for_work'
source_url: 'https://learn.chatgpt.com/docs/use-chatgpt-for-work'
source_kind: 'learn_markdown'
---

# Use ChatGPT for work

Source: https://learn.chatgpt.com/docs/use-chatgpt-for-work

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

<a id="introducing-work-mode"></a>
<a id="introducing-chatgpt-work"></a>

<a id="start-with-an-outcome"></a>

<a id="what-is-chatgpt"></a>

ChatGPT started as an AI assistant you could have a conversation with. Today,
you can also ask it to take on bigger tasks, including at work. For example,
you can give ChatGPT a set of customer interviews and ask it to find recurring
themes, write a report, or put together slides for your team.
If you’re new to ChatGPT, see [Get started with ChatGPT](https://learn.chatgpt.com/docs/get-started-with-chatgpt).

[Watch Get started with ChatGPT](https://cdn.openai.com/devhub/videos-learn/work-101/chatgpt-101-v35/getting-started.webm)

[Follow ChatGPT walkthroughs](https://developers.openai.com/training/walkthroughs/getting-started)

Connect your apps and try a prompt with a project of your own.

## What to try first

Open ChatGPT [on the web](https://chatgpt.com), in the [desktop app](https://learn.chatgpt.com/docs/app),
or on your phone. If you need help setting up, see [Quickstart](https://learn.chatgpt.com/docs/quickstart).

Try it with notes from a meeting you attended. Even a few rough bullet points will do.

<WorkflowSteps>

1. Paste your notes into a chat and ask, “What did we decide, and what’s still open?”
2. Read the answer. If ChatGPT mistook a suggestion for a decision, correct it in the same chat. For example, “Friday was just a suggestion. We haven’t picked a date yet.”
3. Ask, “Can you turn that into a short email for the people who missed the meeting?” Check the names, dates, and next steps before you send it.

</WorkflowSteps>

Here are a few more things to try. You can edit any of the prompts to fit your own project.

### Create a presentation

Have a report you need to present? Attach it and tell ChatGPT who’ll be in the room and how much time you have.

> Illustration: A presentation created in ChatGPT

**Example prompt:**

```text
I have five minutes to walk my team through this report. Make three slides about what changed this quarter. Include the figures that explain the biggest change and put the source page in the speaker notes.
```

### Create a comparison spreadsheet

When quotes arrive in different formats, it can be hard to see what each one includes. Attach the quotes and ask ChatGPT to put them side by side.

> Illustration: A comparison spreadsheet created in ChatGPT

**Example prompt:**

```text
Make a spreadsheet comparing these quotes. Give each vendor a row and show the upfront cost, monthly cost, and cancellation terms. If a quote leaves something out, mark it “Not specified” so I know what to ask.
```

### Set up a recurring update

If you pull together the same update every week, tell ChatGPT when you need it and where to look. For this example, [connect Slack and Google Drive](#connect-the-apps-you-use) first.

> Illustration: A recurring update scheduled in ChatGPT

**Example prompt:**

```text
Every Monday morning, review new updates from @Slack and @Google Drive for [project]. Refresh the meeting agenda with decisions, blockers, owners, and open questions. Send me a draft before sharing it.
```

Learn more about [scheduled tasks](https://learn.chatgpt.com/docs/automations?surface=app).

<a id="best-practices-for-using-work"></a>
<a id="best-practices-for-using-work-mode"></a>

<a id="best-practices-for-using-chatgpt-work"></a>

<a id="describe-the-task"></a>

## Best practices for using ChatGPT

- **Say who it’s for.** “Explain this to a new teammate” and “Help me brief our finance lead” give ChatGPT different starting points, even with the same report.
- **Show it an example.** If you liked the format of last week’s update, attach it and ask ChatGPT to use the same headings.
- **Be specific about revisions.** “Keep the chart, but replace the second paragraph with the three biggest changes” tells ChatGPT what to keep as well as what to redo.
- **Ask for sources.** Ask ChatGPT to link to the document or page behind each figure. Check the figures you’ll rely on against the originals.
- **Set a stopping point.** If you want to review something before ChatGPT takes action, say so. For example, “Draft the reply and wait for my approval before sending it.”

See more [prompting examples](https://learn.chatgpt.com/docs/prompting#prompting-for-work).

<a id="add-plugins-for-more-context-and-better-outputs"></a>

## Connect the apps you use

With a [plugin](https://learn.chatgpt.com/docs/plugins), ChatGPT can find a file in Google Drive or look up a conversation in Slack. The plugins you can use depend on your plan and workspace.

> Illustration: The plugins library in ChatGPT

1. Select **Customize**, then **Plugins**, in the sidebar.
2. Install the plugin you want and connect your account if prompted.
3. Type `@` in the chat and select the plugin. For example, ask “Can you find the latest project brief in @Google Drive?”

You can also [create your own plugin](https://learn.chatgpt.com/docs/build-plugins) for a task you repeat.

<a id="use-work-mode-efficiently"></a>

<a id="use-chatgpt-work-efficiently"></a>

<a id="match-effort-to-the-task"></a>

## Choose how long ChatGPT thinks

For a quick question or a short rewrite, try **Instant**. ChatGPT may spend
more time reasoning through a complex request. You can also choose a higher
setting yourself, for example when you want ChatGPT to check figures across
several spreadsheets.

Try GPT-6.2 Sol for everyday writing and coding. If GPT-6.3 Astra is available,
try it for a task that needs careful visual judgment, like turning a sketch into
a working app. See [Models](https://learn.chatgpt.com/docs/models?surface=web) for more options and
[Pricing](https://learn.chatgpt.com/docs/pricing) for how they count toward your plan’s usage.

> Illustration: An example of choosing a model and reasoning level in ChatGPT on the web.

If a task pauses for a safety review, follow the notice and review any available
findings before continuing. See [safety monitoring and paused tasks](https://learn.chatgpt.com/docs/agent-approvals-security#safety-monitoring-and-paused-tasks).

<a id="continue-work-across-devices"></a>

## Continue a chat across devices

To pick up a cloud chat on another device, sign in to the same ChatGPT account
and workspace. For example, you can start a report on your laptop and review
the draft on your phone.

If a task needs files on your computer, start a new chat in the desktop app
and choose the folder ChatGPT can use. Keep the computer online and the app
open while ChatGPT uses those files.

In a workspace with both **Work Cloud** and **Work Local** enabled, new tasks
run in the cloud. To use files on your computer, your admin also needs to
enable **Allow local computer access** under **Work Cloud**. If you only have
**Work Local**, your tasks stay on your computer.

If a task loses access to your files, see what to do when
[your computer goes offline](https://learn.chatgpt.com/docs/reference/troubleshooting#a-synced-task-cannot-use-the-computers-files-or-tools)
or [your admin turns off access](https://learn.chatgpt.com/docs/reference/troubleshooting#a-turn-stopped-after-local-computer-access-was-turned-off).

## More use cases

<CodexCollectionList
  slugs={[
    "productivity-and-collaboration",
    "business-operations",
    "data-science",
    "finance",
    "sales",
    "life-sciences",
    "education",
  ]}
/>
