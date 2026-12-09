# How Qwen4 and Jev handle one question

> Jev picks a model and Qwen4 answers on my PC. Follow a synthetic QA log from model selection through checking the answer against the source.

- Headline number: Routed a synthetic QA example
- Rendered page: https://aitryed.com/en/writing/agents/qwen4-jev/
- Other language: https://aitryed.com/ko/writing/agents/qwen4-jev/index.md
- Source (Official Qwen4 repository): https://github.com/QwenLM/Qwen4
- Source (Official llama.cpp repository): https://github.com/ggml-org/llama.cpp
- Site guide for agents: https://aitryed.com/en/llms.txt

---

## Two test papers and a help desk

I bring yesterday’s test paper and today’s to a help desk and ask, “Which question did I get wrong for the first time today?” **Jev is the help desk that picks who should take the job.** **Qwen4 is the friend who reads both papers and finds what changed.** That friend runs on my PC.

## How a question becomes an answer

> **[도판]** The synthetic QA example took the highlighted route. Local rules selected Qwen4.
>
> A QA comparison goes through Jev or local routing rules, then the selected model answers on the PC and the result is checked against the source

## What happened with a QA log

I made up two QA runs. In the first, only `LOGIN-01` failed. In the second, `SAVE-02` failed as well. Jev’s confidence fell below the threshold, so the local rules selected Qwen4.

<div class="ex">
  <div><b>What I asked</b><p>How did the failure count change? Which case newly failed, and what is still unknown?</p></div>
  <div class="o"><b>What I checked against the log</b><p>Failures went from one to two. SAVE-02 was the new failure. Finding the cause would require error logs or reproduction evidence.</p></div>
</div>

The counts and case ID matched the source. Another language also appeared in part of the model’s answer. The example above summarizes the result in plain English.

## How the runner selects a model

| Selection | What the runner does |
| --- | --- |
| `--model auto` | Sends the task type and difficulty to Jev. Uses Jev’s pick when confidence reaches 0.8. |
| Jev is unavailable or confidence is low | Uses local rules. A simple summary goes to MiniCPM. Complex comparisons, design, review, and coding go to Qwen4. |
| `--local-only` | Uses local rules for automatic selection. |
| `--model qwen` | Selects Qwen4 directly. |

In my setup, `qwen` points to **Qwen4-35B-A3B Q4_K_M**. Once the model has been selected, `llama.cpp` reads the prompt and source on my PC and generates an answer. Jev receives the task type and difficulty. The prompt and log are read on the PC after model selection.

The output’s `route.source` field shows who made the choice. This run recorded `local-rules` and `Qwen4-35B-A3B Q4_K_M`. I then counted the failures and checked the case ID against the input. When a verdict depends on pixels or timing, I collect those observations with the project’s runner first.

[Previous article · Where a local LLM fits](/en/writing/agents/local-llm/index.md)
