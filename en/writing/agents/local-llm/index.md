# Where a local LLM fits

> Ask an AI on your own PC to read a failure log, then check the original evidence. Start with a small QA example and finish with model routing, data boundaries, and how to read the result.

- Headline number: Local run checked on a synthetic log
- Rendered page: https://aitryed.com/en/writing/agents/local-llm/
- Other language: https://aitryed.com/ko/writing/agents/local-llm/index.md
- Source (Official llama.cpp repository): https://github.com/ggml-org/llama.cpp
- Site guide for agents: https://aitryed.com/en/llms.txt

---

## Start with an AI at your desk

Yesterday's quiz had one wrong answer. Today's has two. You hand both sheets to a friend and ask them to circle the question that went wrong today.

<div class="ex">
  <div><b>What the friend gets</b><p>Yesterday, login failed. Today, login and saving failed.</p></div>
  <div class="o"><b>What comes back</b><p>Failures went from 1 to 2. Saving is the new failure.</p></div>
</div>

**A local LLM runs that helper on your own computer.** It can compare the two sheets. To find out why saving failed, you still need an error log or an observation from the app.

## What I tried

I made two synthetic runs with three test cases. In the first run, only `LOGIN-01` failed. In the second, `LOGIN-01` and `SAVE-02` failed. The example contains no application error logs or screenshots.

The `local-llm` runner reported an increase from **one failure to two** and identified `SAVE-02` as the new failure. It also said the evidence could not establish the cause. The counts and the new case ID matched the input in this one run.

| Task | Input | What to look for |
| --- | --- | --- |
| Tidy meeting notes | Notes from the meeting | Decisions and open questions |
| Interpret QA results | Comparable results from two runs | New failures and missing evidence |
| Review a proposed code change | The change and its requirements | Missed conditions and tests to rerun |

These jobs start with evidence in text. To check how a screen rendered or whether a game became faster, I collect screenshots or frame times with the project's runner. Then I can check each claim against something I can inspect.

## How routing and generation work

The runner first chooses a model, then generates an answer.

| Mode | Model selection | Where the source and answer are processed |
| --- | --- | --- |
| `--model auto` | Asks Jev to choose from the task type and difficulty | On the computer that started the run |
| `--model auto --local-only` | Skips Jev and uses local rules | On the computer that started the run |
| `--model mini` or `--model qwen` | Uses the specified model | On the computer that started the run |

When Jev is unavailable or returns low confidence, the runner uses its local rules. A local routing check chose `mini` for summarization and `qwen` for comparison. A request marked as requiring visual review went to `visual-review`. A request marked as missing evidence went to `needs-evidence`. Both of those routes stop before text generation.

The runner sends the prompt and source to `llama.cpp` on an address reachable only from the same computer. The server exits after the inference request. The configured context window is **4,096 tokens**. The question, source, and answer share that space, so I split long logs by time range and task. [llama.cpp repository](https://github.com/ggml-org/llama.cpp)

## Run a check and read the result

Run this example from the runner folder. Put the question in `prompt.txt` and the two runs in `sample-log.txt`. Save both as UTF-8.

```powershell
python run.py --task interpret --model auto --local-only --prompt-file prompt.txt --source sample-log.txt --output-file result.json
```

The synthetic check used `MiniCPM5-15B-A2.5B Q4_K_M`. Its result JSON showed `route.choice=mini`, `route.source=local-rules`, and `finish_reason=stop`. Add `--route-only` to check model selection by itself. A result with `finish_reason=length` hit the output limit. Check that limit or shorten the material before inspecting the missing part.

When reviewing a real QA result, compare the **failure count, case IDs, and original evidence** separately. This check covered one small synthetic log and the routing branches. Accuracy and timing on production logs need measurements with representative inputs.
