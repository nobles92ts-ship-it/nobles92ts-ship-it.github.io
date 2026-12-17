# Freefall teardown · How far does it get on Windows?

> Freefall is an MIT-licensed desktop agent that reads the screen and plans clicks. I followed its capture, model and input paths on GitHub, then tested whether a local model could find a game settings button on Windows.

- Headline number: v0.2.0 · Windows preview
- Rendered page: https://aitryed.com/en/teardowns/qa/freefall/
- Other language: https://aitryed.com/ko/teardowns/qa/freefall/index.md
- Source (GitHub repository): https://github.com/walidboulanouar/freefall
- Source (v0.2.0 downloads and release notes): https://github.com/walidboulanouar/freefall/releases/tag/v0.2.0
- Site guide for agents: https://aitryed.com/en/llms.txt

---

I asked Freefall to find one settings button in a game on Windows. Across three runs with a local model, it never produced a usable plan to click the button. The final two runs took 17–18 seconds each.

Freefall takes voice or text instructions, reads the screen and plans clicks or keystrokes. Its maintainer presents it as an alternative to OpenAI Skydive. The code is MIT-licensed, and v0.2.0 includes a Windows installer. [Project overview](https://github.com/walidboulanouar/freefall/tree/v0.2.0) · [MIT license](https://github.com/walidboulanouar/freefall/blob/v0.2.0/LICENSE) · [v0.2.0 release](https://github.com/walidboulanouar/freefall/releases/tag/v0.2.0)

<figure style="margin:32px 0 28px;background:var(--card);border:1px solid var(--hair);border-radius:10px;padding:16px 8px 12px">
  <a href="https://github.com/walidboulanouar/freefall/blob/v0.2.0/assets/freefall-app-popover-light.png"><img src="/images/freefall/upstream-popover.webp" alt="The macOS Freefall popover shown in the GitHub repository" width="720" height="762" style="display:block;max-width:100%;width:350px;height:auto;margin-inline:auto" /></a>
  <figcaption style="margin-top:12px;font-size:12px;color:var(--gray);line-height:1.55">The macOS app as shown in the Freefall repository. Select the image to open its source.</figcaption>
</figure>

## How a screenshot turns into a click

1. **The client reads the screen and UI.** On Windows, it uses Windows Graphics Capture for frames and UI Automation for the controls an app exposes. Private mode captures the selected app’s windows. [Windows client documentation](https://github.com/walidboulanouar/freefall/blob/v0.2.0/clients/windows/README.md)
2. **The planner proposes clicks or keystrokes.** An optional decision model can handle narrower questions. When there are several candidates under the cursor, for example, the decision model can pick one from a list. Freefall has an adapter for Jev via TypeSafe or OpenRouter. [Planner loop](https://github.com/walidboulanouar/freefall/blob/v0.2.0/src/freefall/brain/loop.py) · [Jev adapter](https://github.com/walidboulanouar/freefall/blob/v0.2.0/src/freefall/decide/jev.py)
3. **The client checks whether it can act.** Dry-run checks a plan without sending input. Background mode uses UI Automation or messages to the target window. The v0.2.0 Windows client restricts foreground Drive mode. [Windows modes and limits](https://github.com/walidboulanouar/freefall/blob/v0.2.0/clients/windows/README.md)

## Windows installation and model choices

| Question | What the repository shows |
| --- | --- |
| Can I install it on Windows? | v0.2.0 ships an unsigned x64 MSI as a preview. Linux is also a preview. The macOS DMG targets Apple silicon on macOS 14 or later. |
| Do I need Claude or Codex? | You can choose a model. The project supports Anthropic, ChatGPT through a signed-in Codex CLI, and local providers such as Ollama. It also documents a separate MCP route for Claude Code or Codex to delegate work to Freefall. |
| Can I use a local Qwen model? | The project has Ollama and OpenAI-compatible adapters. I confirmed requests and responses with Qwen3-VL 2B Instruct in Ollama. This trial did not measure Qwen4, Claude or Codex click accuracy or speed. |

[Installers and platform limits](https://github.com/walidboulanouar/freefall/releases/tag/v0.2.0) · [Model and MCP setup](https://github.com/walidboulanouar/freefall/blob/v0.2.0/README.md) · [Local model adapter](https://github.com/walidboulanouar/freefall/blob/v0.2.0/src/freefall/providers/openai_compatible.py)

## Finding a game settings button

I gave Freefall the same goal three times in an Unreal Editor play session on Windows. I targeted one app and used dry-run to inspect the plan without sending input. The model server ran on the same PC.

| Run | First model response | End to end | Observation |
| --- | ---: | ---: | --- |
| First | 8.906 s | 22.296 s | Off-screen coordinates and `stale_target` rejections |
| Second | 2.672 s | 18.022 s | The parser rejected the model’s click syntax |
| With a syntax example | 2.625 s | 17.336 s | Syntax rejections disappeared, and `stale_target` occurred six times |

None of the three runs produced a usable click plan. I could not establish the cause of the final error. End-to-end time runs from client launch to exit. Game response time after an actual click and speed relative to a person remain unmeasured.

## Reading one frame and operating a game

In a separate trial, I asked Jev 1.14.0 to classify the topmost dialog in seven synthetic UI images. All seven matched the expected labels. The median from reading the image to receiving a response was 630 ms. This trial called Jev directly. Click speed with Jev inside Freefall and Jev’s accuracy on real game footage remain unmeasured.

When a game test knows a button’s widget name and expected state, the test runner can check the state directly. For a popup that can only be distinguished visually, a classifier can choose the popup type and a test script can define the action for each type. The measurements here cover Freefall’s click planning attempts and Jev’s synthetic screen classification.
