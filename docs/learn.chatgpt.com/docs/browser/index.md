---
source_type: 'learn'
source_area: 'learn_browser'
source_url: 'https://learn.chatgpt.com/docs/browser'
source_kind: 'learn_markdown'
codex_cli_versions: ["0.146.0", "0.146.1", "0.147.0", "0.148.0", "0.149.0", "0.151.0", "0.152.0", "0.152.1", "0.153.0", "0.153.2"]
codex_cli_versions_raw: ["codex-cli 0.146.0", "codex-cli 0.146.1", "codex-cli 0.147.0", "codex-cli 0.148.0", "codex-cli 0.149.0", "codex-cli 0.151.0", "codex-cli 0.152.0", "codex-cli 0.152.1", "codex-cli 0.153.0", "codex-cli 0.153.2"]
---

# Browser

Source: https://learn.chatgpt.com/docs/browser

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

<ContentModeSwitch group="codex-surface" ids="cli,ide">

Browser isn't available in Codex CLI or the Codex IDE extension. Open the
  ChatGPT desktop app to use the built-in browser.

</ContentModeSwitch>

Browser lets ChatGPT open websites, gather current information, and take action
while you stay in control. Use it to compare options, complete a multi-step task
on a website, or review a page you're building.

Browser is available in ChatGPT on the web and in the ChatGPT desktop app.

For tasks that need visual judgment, choose [GPT-6.3 Astra](https://learn.chatgpt.com/docs/models#recommended-models)
from the model picker.
For example, ask ChatGPT to check a page against a screenshot and list any
differences.

For managed desktop environments, administrators can restrict browser origins,
uploads, downloads, and developer access. See
[managed browser controls](https://learn.chatgpt.com/docs/enterprise/managed-configuration#control-browser-and-computer-use).

Treat page content as untrusted context. Review the site and proposed action
before sharing sensitive information or allowing ChatGPT to act.

## Inspect a web app in Codex Cloud

### Use the cloud browser or computer

In a [Codex Cloud](https://learn.chatgpt.com/docs/cloud) task with Browser Use access, ask Codex to
open a URL, interact with the page, and check the result in the cloud browser.
If Computer Use is available to the task, you can ask Codex to interact with
apps on the cloud computer. Both tools run in the cloud. You don't need to
install Playwright to use either one.

For example, ask Codex to start your app on port 3000, open
`http://localhost:3000`, turn on email reminders, and reload the page to
check that the setting persists. Here, `localhost` refers to the task's
cloud computer.

If **Desktop** appears in the task's side panel, open it to watch Codex
work. Select **Take over** to use the mouse and keyboard yourself, then
**Return control** when you're done. To open just the app in your own
browser, use a [private HTTP preview](https://learn.chatgpt.com/docs/environments/cloud-environments#preview-an-app-or-connect-over-ssh).

> Illustration: Desktop panel with email reminders enabled at localhost:3000. Below the browser, Codex has control appears beside Take over.

In Enterprise workspaces, Browser Use and Computer Use in Codex Cloud inherit the applicable Global Agent Security requirements. Admins can customize supported execution requirements for Codex Cloud in the policy's `requirements.toml` under **Admin Console** > **Agent Security** > **Codex Cloud** without changing the Global baseline. See [Where Agent Security settings apply](https://learn.chatgpt.com/docs/enterprise/agent-security#where-settings-apply).

### Run Playwright tests

For repeatable browser tests, you can also ask Codex to run Playwright in
headless mode. These tests run without opening an interactive browser window
and don't use Browser Use or Computer Use.

If you choose Playwright, install it in the cloud environment along with its
browser binaries, system dependencies, and your app's dependencies. If the script needs an external
service, [check the environment's network settings](https://learn.chatgpt.com/docs/environments/cloud-environments#connect-to-services)
or use local test data.

Give Codex the command to start the app, the port it listens on, and the test
command or behavior to verify. For example, ask Codex to run a Playwright test
that changes a setting, reloads the page, and checks that the change persists.

<ContentModeSwitch group="codex-surface" ids="app,cli,ide">

## Use the desktop browser

The built-in browser in the ChatGPT desktop app gives you and ChatGPT a shared
view of websites and local web apps inside a chat. Use it to preview a page,
leave visual feedback, or let ChatGPT interact with a site on your behalf.

The built-in browser uses a browser profile that is separate from your regular
browser. It doesn't automatically share your existing tabs or browser session.
You can sign in directly when a task requires an account. Open **Settings >
Browser** to manage browser data and any profile-import features available on
your device.

Browser downloads go to your system Downloads folder by default. In **Settings >
Browser**, you can choose another download location, reset it to the system
default, or turn on **Ask where to save downloads**.

Use the [browser extension](https://learn.chatgpt.com/docs/chrome-extension) instead when ChatGPT needs
to work in an existing Chrome, Edge, Brave, Opera, or Vivaldi tab or use your
regular browser profile.

Select **New tab**, then enter a URL to open the built-in browser. You can also
open a URL from the chat or press <kbd>Cmd</kbd>+<kbd>T</kbd>
(<kbd>Ctrl</kbd>+<kbd>T</kbd> on Windows and Linux) to open a browser tab.

> Illustration: ChatGPT desktop app showing a browser comment on a local web app preview

## Arrange tabs and chat

Select **Enter full view** to expand the current tab, or **Enter split view**
to show the chat and tab side by side. Use <kbd>Cmd</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd>
(<kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>B</kbd> on Windows and Linux) to return from
full view to split view, or to show or hide tabs beside the chat.

## Search from the address bar

Start typing in the built-in browser's address bar to find pages from its
browsing history. Select a matching page to reopen it, or enter a search term
to search Google when no history result matches.

The built-in browser keeps its own profile and browsing history. Results don't
automatically include pages from your regular Chrome profile or other browsers.

## Manage browsing history

Open **Settings > Browser** to search the built-in browser's history, reopen a
visited page, or remove history entries when your organization permits it. Use
**Clear browsing data** to choose a time range and the types of browsing data
you want to remove.

When available, ChatGPT can ask to search your browsing history to find a page
that matters to the current task. Review the request before allowing access.
Browsing history can include internal URLs, search terms, and other sensitive
information, so allow it only when the task requires that context.

<a id="browser-use"></a>

## Computer Use in the browser

In the desktop app, Computer Use lets ChatGPT or Codex operate the
built-in browser directly. The selected experience can open pages, click, type,
inspect rendered state, take screenshots, and verify the result of its work in
the page.

Browser is included with the desktop app and installs automatically. Ask ChatGPT
or Codex to use the built-in browser in your task, or reference it directly with
`@Browser`.

For example:

```text
Use the browser to open http://localhost:3000/settings, reproduce the layout
bug, and fix only the overflowing controls.
```

In **Settings > Browser > Agent permissions**, choose default permissions for
browsing, downloads, and uploads, and add exceptions for specific websites.
Removing a site's custom permissions restores its defaults. Your organization
can restrict these controls. ChatGPT also
asks for confirmation before sensitive actions such as submitting information,
making a purchase, changing permissions, or deleting data. ChatGPT can't
automate file uploads in the built-in browser.

Instructions on a page can be misleading or malicious. A website permission
  lets ChatGPT interact with that site; it doesn't make the site's content
  trustworthy or approve every action.

## Preview a page

1. Start your app's development server in the [integrated terminal](https://learn.chatgpt.com/docs/integrated-terminal) or with a [local environment action](https://learn.chatgpt.com/docs/environments/local-environment#actions).
2. Open the local route, file-backed page, or public page by clicking a URL or
   navigating manually in the browser.
3. Review the rendered state alongside the code diff.
4. Leave browser comments on the elements or areas that need changes.
5. Ask ChatGPT to address the comments and keep the scope narrow.

For example:

```text
I left comments on the pricing page in the built-in browser. Address the mobile
layout issues and keep the card structure unchanged.
```

## Comment on the page

When a bug is visible only in the rendered page, use browser comments to give
ChatGPT precise feedback.

> Illustration: ChatGPT's built-in browser toolbar with the Annotate button highlighted

1. Select **Annotate** in the browser toolbar to enter **Annotation mode**.
2. Click an element, or drag to select an area.
3. Write and save your comment.
4. Send a message in the chat asking ChatGPT to address the comments.

Comments work best when you name the problem and the result you want:

```text
This button overflows on mobile. Keep the label on one line if it fits,
otherwise wrap it without changing the card height.
```

```text
This tooltip covers the data point under the cursor. Reposition the tooltip so
it stays inside the chart bounds.
```

<section class="feature-grid">

### Styling feedback

When you add an annotation to a section on the page, select **Adjust** next to
the text input to give ChatGPT more granular style feedback. You can change
values such as font, text, spacing, and color, preview the result on the page,
and then send the annotation with a clearer target.

> Illustration: ChatGPT desktop app showing built-in browser annotation style controls

</section>

## Keep browser tasks scoped

Keep each browser task small enough to review in one pass.

- Name the page, route, or URL.
- Name the state you care about, such as loading, empty, error, or success.
- Leave comments on the exact elements or areas that need changes.
- Review the page again after ChatGPT finishes.
- Ask ChatGPT to start or check the development server before it opens a local
  page.

For repository changes, use the [review pane](https://learn.chatgpt.com/docs/code-review?surface=app) to
inspect the changes and leave comments.

<section class="feature-grid">

## Developer mode

Developer mode works with Computer Use in Chrome and the built-in browser. It
gives ChatGPT controlled access to the Chrome DevTools Protocol (CDP). Use it to
profile JavaScript, inspect console output and network traffic, examine the DOM
and applied styles, or diagnose an issue in the live browser.

To enable it, open [**Settings > Browser**](codex://settings/browser-use) and,
under **Developer mode**, turn on **Enable full CDP access**. If your
organization has disabled this setting, you can't enable it locally. Admins can
set `browser_use_full_cdp_access = false` under `[features]` in
[`requirements.toml`](https://learn.chatgpt.com/docs/enterprise/managed-configuration#pin-feature-flags)
to disable full CDP access and prevent users from enabling the corresponding
setting in the ChatGPT desktop app.

Full CDP access can expose sensitive browser internals. ChatGPT asks for
explicit approval before it uses full CDP to inspect a website. Review the
site, task, and requested access before approving it.

Use `@Browser` for the built-in browser. To use Developer mode in Chrome,
[set up the Chrome extension](https://learn.chatgpt.com/docs/chrome-extension) and invoke `@Chrome`.

For example:

```text
This app is slow. Use @Browser to capture a performance trace and inspect
network traffic, then identify the bottleneck.
```

> Illustration: ChatGPT desktop app Browser settings showing Developer mode with full CDP access enabled

</section>

</ContentModeSwitch>

<ContentModeSwitch group="codex-surface" id="web">

<a id="web-use-chatgpt-work-to-get-things-done-across-the-web"></a>

## Complete tasks on the web

ChatGPT can complete tasks across websites, including sites where you need to sign in.

The browser runs on a separate computer in the cloud.

When you start a browser task on web or mobile, ChatGPT can read, click, and type into web pages even after you close your computer. Depending on your request, it may use a plugin, its browser, or both.

For example, ChatGPT can help you:

- Find and book a DMV appointment.
- Sign in to your utility account and compare plans.
- Find and save apartments that match your criteria.
- Research competitors on social media.
- Close the books in your accounting software.

You control which websites ChatGPT can access, and it is trained to ask for confirmation before consequential actions, such as completing a booking or payment. If ChatGPT is ever blocked for any reason, you can take over its computer and use it yourself on mobile and desktop.

Website sign-in is available on web and mobile on Plus, Pro, and Business plans.

Availability depends on rollout. Website sign-in isn't available for Enterprise or Edu workspaces.

<a id="web-how-chatgpt-works-computer-works"></a>

## How the cloud browser works

When your task requires a website, ChatGPT uses its own browser to navigate pages, gather information, and complete steps online.

By default, ChatGPT asks before accessing a new website. You can choose to approve requests individually or adjust your settings to let ChatGPT automatically approve websites relevant to your task. ChatGPT will always ask for confirmation before consequential actions, such as submitting your information to book an appointment or completing a payment.

## Sign in to a website

When a website requires authentication, ChatGPT asks you to sign in. After you authenticate, it will continue working on the signed-in website. Your session will remain active for future tasks, so you do not need to sign in every time.

### Sign in with 1Password

You can use 1Password to sign in to websites for ChatGPT or your dot without sharing your password with the model.

1. In ChatGPT, go to **Settings** > **Passwords** and select **Connect** next to **1Password**. Follow the prompts to connect your account.
2. When ChatGPT or your dot asks you to sign in, select **Fill with 1Password** or **Sign in with 1Password**.
3. Check the website address in 1Password and approve the login. Complete any additional verification the website requires.

> Illustration: Example sign-in request for venues.example.com with Fill with 1Password and Use another method.

1Password is available on ChatGPT Plus, Pro, and Business. You’ll need the latest 1Password app and a [supported individual or family account](https://support.1password.com/1password-dots/).

### Use the secure sign-in form

ChatGPT cannot see your username or password, and they are never seen by the model or used in model training. ChatGPT does not store your username or passwords. You can delete your browsing history from all sites or one site individually at any time from **Settings** > **Cloud browser** > **Browser data**, which will log you out from that site.

When ChatGPT encounters a login screen, it pauses and asks you to enter your credentials and two-factor authentication codes as needed. On iOS, you can use a supported password manager to sign in seamlessly.

Use the sign-in form provided by ChatGPT. Don't send passwords in the chat.

> Illustration: Secure sign-in form on iOS showing the website address, username, and masked password.

### Sign in on the web page

If offered, select **Sign in on web page instead** to sign in directly in the cloud browser. The task pauses while you sign in. Select **I'm done** to return control to ChatGPT, or skip or cancel the request.

<a id="start-a-browser-task"></a>
<a id="start-browser-work"></a>
<a id="web-start-browser-work"></a>

<a id="web-how-to-get-started-with-a-task-in-chatgpt-work"></a>

## Start a browser task

1. Start a chat on the web or in the ChatGPT mobile app.
2. Describe what you want ChatGPT to do.
3. Approve website access if prompted.
4. Sign in directly if a website requires it.
5. Follow the task's progress in the conversation.
6. Review the result and approve any consequential actions.

You don't need to select the browser separately. ChatGPT decides when to use it based on your request.

Some websites block access. If that happens, ChatGPT will let you know and, when possible, try another way to complete the task.

<a id="website-permissions-and-confirmations"></a>
<a id="web-website-permissions-and-confirmations"></a>

## Security and user controls

In ChatGPT settings, open **Cloud browser** to manage website permissions. Available options include:

- **Always ask**: Review every website access request manually.
- **Auto approve**: Let ChatGPT automatically approve access after it checks for the relevancy of the website to your task.
- **Always allow**: Allow website access without that additional review step. We offer this option for minimal friction, but do not recommend this option.

> Illustration: Cloud browser settings showing the Always ask, Auto approve, and Always allow website permission options.

You can also allow or block individual websites to override your default permissions.

Before ChatGPT asks you to sign in to any website, an additional review model checks the sign-in request and where your information will be entered for signs of phishing or deception. We test the agent against risks including prompt injection, phishing, and unintended actions.

For full transparency, you'll see the website's address and a preview of its sign-in form, and you can inspect the live website before continuing. Credentials entered through the secure sign-in form go directly to the browser and are not visible to the model.

<a id="browser-data"></a>
<a id="web-browser-data"></a>

## Privacy and browser data

ChatGPT's computer runs separately from the browser on your device. It maintains its own cookies, browser data, and signed-in sessions. Information ChatGPT uses while completing a task follows the ChatGPT data-control settings you choose. You can review these in ChatGPT web and mobile under **Settings** > **Data controls**.

It doesn't use your personal browser's open tabs, browsing history, saved passwords, cookies, extensions, or existing signed-in sessions.

To clear browser data, go to **Settings** > **Cloud browser** > **Browser data** > **Clear all**. This signs you out of websites in ChatGPT's browser, so you'll need to sign in again for future tasks.

> Illustration: Cloud browser settings showing the Cookies control under Browser data.

## Limitations

- Website sign-in isn't available in every workspace or rollout. If a task requires a sign-in method that isn't supported, complete that step yourself or use another available tool.
- Some sites block automated browsers or require a CAPTCHA. ChatGPT may not be able to complete a task on those sites.
- Availability of cloud browsing can depend on your plan, workspace settings, and rollout. Cloud browsing is available in all regions on paid plans other than Free and Go. Enterprise admins must enable cloud browsing for their workspace.

During rollout, the browser might not appear immediately even when your plan supports it.

</ContentModeSwitch>
