---
source_type: 'learn'
source_area: 'learn_whats_new'
source_url: 'https://learn.chatgpt.com/docs/whats-new/gpt-63-astra'
source_kind: 'learn_markdown'
---

# GPT-6.3 Astra

Source: https://learn.chatgpt.com/docs/whats-new/gpt-63-astra

> For the complete documentation index, see [llms.txt](https://learn.chatgpt.com/llms.txt). Markdown versions of documentation pages are available by appending `.md` to the page URL.

[Back to What's new](https://learn.chatgpt.com/docs/whats-new#december-11-2026)

December 11, 2026

## GPT-6.3 Astra in ChatGPT, Codex, and the API

GPT-6.3 Astra is our most capable model yet for coding, visual design, and analysis. It’s rolling out today in ChatGPT, Codex, and the API.

Astra can take an idea from an early design to working software. It follows the conventions of your project and tests the changes it makes. Now that it can understand audio and video directly, it can also watch and listen to what it builds and refine the result.

In the ChatGPT desktop app, [choose GPT-6.3 Astra](https://learn.chatgpt.com/docs/models?surface=app#app-gpt-63-astra) below the message box. If you see the Power slider, open **Advanced**. In Codex, use the app’s model picker or [`/model`](https://learn.chatgpt.com/docs/developer-commands?surface=cli#set-the-active-model-with-model) in the CLI. In the Responses API, set the model to [`gpt-6.3-astra`](https://developers.openai.com/api/docs/models/gpt-6.3-astra).

## Audio & video understanding

GPT-6.3 Astra can analyze speech, music, and background sounds directly from a recording. It can pick up details a transcript misses, like a change in tone or two people speaking at once. In video, Astra follows movement across frames and matches what it hears to what happens on screen.

With the Responses API, you can [analyze a call](https://developers.openai.com/api/docs/guides/audio-perception) to find when a voice agent interrupts a caller or [review a product demo](https://developers.openai.com/api/docs/guides/tools-video-perception) to check that the narration matches each step. Astra can replay a short exchange or inspect a few seconds of video at a higher frame rate to catch a brief movement.

## Persistent mode

GPT-6.3 Astra can work on a single request for hours, checking its progress and trying different approaches without waiting for another prompt. For example, if you’re building a game, Astra can play through the levels and smooth out sudden jumps in difficulty. Or if you’re making an animation, it can render a scene several times, refining the lighting with each pass. It’s a great way to let Astra handle the trial and error when you have a clear goal in mind.

To [turn on Persistent mode in Codex](https://learn.chatgpt.com/docs/long-running-work?surface=app#app-use-persistent-mode), choose **GPT-6.3 Astra** in the ChatGPT desktop app, then select the infinity button (∞) next to the reasoning slider. Persistent mode can use substantially more tokens.

In the Responses API, [persistent reasoning](https://developers.openai.com/api/docs/guides/persistent-reasoning) is available in beta and gives Astra up to 24 hours to work on a request.

## Where GPT-6.3 Astra shines

### Web design

Astra designs websites with a more distinctive visual style. Its layouts adapt more naturally to different screen sizes, from phones to desktop displays.

### Software engineering

Astra follows the patterns your team uses to write and test code. It’s better at working through problems on its own and recognizing when it needs your input.

### Video and animation

Movement looks more natural, and scenes follow your storyboard more closely. You have finer control over the pacing of a scene and the details of each shot.

### 3D design and engineering

Astra has a better grasp of how parts fit together in complex assemblies. It can use simulation results to refine a design and improve its performance.

### Financial analysis

Astra handles complex financial modeling more reliably. It’s better at identifying what drives a company’s performance and explaining what that means for investors.

### Research and reporting

Astra can draw on evidence from documents, images, and recordings. Given more time to investigate an open question, it can weigh competing explanations and revisit its assumptions.
