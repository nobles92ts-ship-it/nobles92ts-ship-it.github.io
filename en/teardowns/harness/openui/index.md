# OpenUI — When an AI answer becomes a screen you can use

> Start with a box of bricks, then try three examples from chat, QA, and AI TRY. Finish with OpenUI Lang, streaming behavior, benchmark numbers, and deployment costs.

- Headline number: Local parser check · 3 examples
- Rendered page: https://aitryed.com/en/teardowns/harness/openui/
- Other language: https://aitryed.com/ko/teardowns/harness/openui/index.md
- Repository: https://github.com/thesysdev/openui
- Source (Introductory YouTube Short): https://www.youtube.com/shorts/tmTtG91_Kf4
- Source (OpenUI Lang documentation): https://www.openui.com/docs/openui-lang/overview
- Source (Token benchmark): https://www.openui.com/docs/openui-lang/benchmarks
- Site guide for agents: https://aitryed.com/en/llms.txt

---

## OpenUI for a five-year-old

Give the AI a box of toy bricks. One brick is a title, another is a table, and another is a button.

“Show me what I have to do today.”

The AI puts a list under a title and adds a button to open more. Ask it to compare two things and it reaches for the table brick. **OpenUI assembles the bricks the AI picks into a screen you can use.**

<div class="ex">
  <div><b>Box of bricks</b><p>Title · Table · Button</p></div>
  <div class="o"><b>The answer the AI built</b><p>Today’s tasks → 30-minute schedule → Open another answer</p></div>
</div>

The three examples below are built into this article. Open any prepared question to see its answer. The QA numbers are fictional.

## Example 1 · An AI answer you can explore

> I have 30 minutes. Should I tidy the docs or review code first?

<details open>
<summary>Show the AI answer</summary>

**Review code for 20 minutes.** A colleague waiting on the review can then get back to their work. Use the remaining 10 minutes for the docs.

| Order | Task | Time |
| --- | --- | ---: |
| 1 | Code review | 20 minutes |
| 2 | Documentation | 10 minutes |

</details>

<details>
<summary>What if nobody is waiting for the review?</summary>

Spend 15 minutes on the docs and 15 minutes reviewing the smallest change first.

</details>

A short recommendation, a schedule, and an answer to the follow-up fit on one screen. The AI can select the summary card, the table, and the disclosure.

## Example 2 · Find new failures in a QA tool

> Which features failed more often than yesterday, and how can I reproduce the failures?

The two fictional runs went from **3 failures to 6**. The comparison shows where failures increased.

| Feature | Yesterday | Today | Change |
| --- | ---: | ---: | ---: |
| Login | 1 | 3 | +2 |
| Checkout | 0 | 1 | +1 |
| Search | 2 | 2 | 0 |

<details>
<summary>See the login reproduction evidence</summary>

- Fictional case `AUTH-014`. Go offline on the verification screen, reconnect, then tap Resend.
- Expect one new code. The fictional run recorded the button sticking in its pending state.
- A real interface can link the recording or execution log from here.

</details>

Failure counts, case IDs, and evidence URLs come from the test runner’s ledger. The model chooses the comparison table and the reproduction card. The application owns the calculations and the saved verdict.

## Example 3 · Find something to read on AI TRY

Open either prepared question. The demo uses the same site index and shows a different answer for each question.

<details name="aitry-openui-en" open>
<summary>Where should I start with test-case generation?</summary>

Start with **tc-team**. It reads a specification, drafts test cases, and tracks coverage in a separate ledger. [Read about tc-team](/en/built/tc-team/index.md)

</details>

<details name="aitry-openui-en">
<summary>What if I want to see Windows settings in one place?</summary>

Open the **optimizerDuck** analysis. It covers what the tool changes and how it records the values needed to roll back. [Read the optimizerDuck analysis](/en/teardowns/qa/optimizer-duck/index.md)

</details>

In a live implementation, a model could look up related articles and the app could fill out registered cards with their real titles and links. This demo runs in HTML. The official Playground shows a model generating and streaming a UI. [OpenUI Playground](https://www.openui.com/demo/openui-vs-json)

## What goes over the wire

The developer registers component names and argument types. OpenUI generates model instructions from that catalog. The model streams OpenUI Lang, and a parser hands the resulting tree to a renderer. With fictional components for the QA screen, it could read like this.

```text
root = Stack([title, comparison])
title = Title("Failures that increased since yesterday")
comparison = FailureTable("run-today", "run-yesterday")
```

The first line refers to `title` before the next line defines it. I checked this locally with `@openuidev/lang-core` 1.2.1. The reference resolved when the definition arrived. An unregistered component and an extra argument produced parser errors, while the valid title made it into the result.

That lets the screen begin to render early and retain valid pieces when a piece fails. A QA app still needs to check that all required rows and evidence links made it into the completed answer. If something is missing, it can show the ledger’s standard table. [OpenUI Lang overview](https://www.openui.com/docs/openui-lang/overview) · [Renderer behavior](https://www.openui.com/docs/openui-lang/renderer)

## What the numbers mean for deployment

| Comparison | Result | Scope |
| --- | --- | --- |
| Seven equivalent UIs in the vendor benchmark | 4,800 OpenUI Lang tokens, 10,180 Vercel json-render tokens | 52.8% fewer output tokens in total |
| The contact form, the largest reduction | 67.1% fewer tokens than Vercel json-render | The case behind the headline maximum |
| Full browser bundle 0.2.4, gzipped locally | About 884 KiB JS and 38 KiB CSS | Includes React and the bundled components |

The token benchmark compares representations of seven equivalent UIs. End-to-end latency depends on when the model begins streaming, the network, and when the browser paints the result. A smaller custom bundle needs its own measurement. [Benchmark methodology](https://www.openui.com/docs/openui-lang/benchmarks) · [Browser bundle](https://github.com/thesysdev/openui/tree/main/packages/browser-bundle)

The core is MIT-licensed and can use a model you connect yourself. The optional hosted Gateway can repair malformed output and switch providers when one fails. A static site like AI TRY needs a separate server to hold provider keys and answer live visitor requests. [MIT license](https://github.com/thesysdev/openui/blob/main/LICENSE) · [Gateway](https://www.openui.com/cloud/gateway) · [GitHub Pages static hosting](https://docs.github.com/en/pages/getting-started-with-github-pages/what-is-github-pages)

My first test would be whether someone can find the right failure evidence faster than they can with a fixed QA table. Use the same execution ledger for both screens and check that every count and evidence link still matches. That gives the comparison a concrete job.
