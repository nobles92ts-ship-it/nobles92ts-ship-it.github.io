# Brain 2.0 first build — subscription fallback and excerpt checks

> Inspired by Anthropic's Knowledge Wiki, this first module chains existing Claude and Codex subscriptions with local Ollama — no Managed Agents API — and verifies 243 extracted paragraphs against the source.

- Headline number: 20 docs · 243 excerpts matched
- Rendered page: https://aitryed.com/en/writing/agents/brain-wiki/
- Other language: https://aitryed.com/ko/writing/agents/brain-wiki/index.md
- Source (Ollama official site): https://ollama.com/
- Site guide for agents: https://aitryed.com/en/llms.txt

---

**In one line — without opening a new paid API, I chained my existing Claude and Codex CLI subscriptions with a local Ollama model to build the first Brain 2.0 module that extracts real source paragraphs and checks every excerpt against the original document.**

## Why extract source paragraphs instead of writing summaries

What appealed to me in Anthropic's Knowledge Wiki approach is accumulating topic-organized knowledge pieces instead of rereading long sources from scratch every time. The catch is that asking an AI to write fresh summaries always invites plausible-sounding sentences that never existed in the source.

So the first Brain 2.0 module does not store rewritten summaries. Instead, it asks the model to pick **paragraph numbers from the cleaned source, then cuts and stores the original paragraphs verbatim.** Think of it as highlighting passages in a book and recording page numbers. When you search later, you get exact text that actually lived in the source.

> **[도판]** Existing subscription CLIs and local Ollama run in order on quota errors, without a separate Managed Agents API.
>
> Flow from document input through local-only or cloud fallback order Claude, Codex, local Ollama, then paragraph number and count validation, then SHA-256 and source text check

## Chaining existing subscriptions with a local PC instead of a new API

Rather than paying for the Managed Agents API, the runner connects **already-signed-in Claude and Codex CLI subscriptions** with **local Ollama**. Local-only execution is the default. Cloud models are only called when a document is explicitly marked safe to send out.

The fallback rule is strict. Only quota limits or recognized connection errors move to the next provider. Unexpected failures or out-of-range paragraph indices **halt immediately without writing a bad card.**

## What broke on the first run — and how it was fixed

Running 20 small video-analysis HTML documents through the local model hit a snag right away: **8 of the 20 failed paragraph-index validation on the first pass.** The model either returned numbers outside the document or exceeded the expected selection bounds, so the guard stopped them from saving.

<div class="ex">
  <div><b>First run (unbounded selection)</b><p>12 of 20 passed · 8 stopped at paragraph-index validation</p></div>
  <div class="o"><b>After constraining allowed indices &amp; count</b><p>12 cached results reused · 8 failed docs reprocessed → 243 excerpts matched the sources</p></div>
</div>

After tightening the allowed paragraph-number range and maximum count, only the 8 failed files were re-run while the 12 unchanged files reused their cache. Opening all 20 cached outputs again and checking every excerpt against the source confirmed **243 excerpts matched verbatim.**

## The detailed record starts here

**Recorded 15 December 2026** · Scope is a single PC. The existing [Second Brain](/en/built/second-brain/index.md) index and source files were left untouched; the new local wiki module sits alongside them.

## 1. Fallback routing and simulated quota test

When cloud transmission is opted in, the default order is `Claude → Codex → local Ollama (gemma4:26b)`. Flags can swap the first two or pin a single provider. The runner does not pre-query remaining token balances; each extraction starts from the top of the priority list.

To verify provider switching, I ran a synthetic museum document against the real models while **injecting only simulated quota errors.** Every actual extraction response came from the live CLI or local model.

| Injected condition | Model that answered | Paragraphs returned | Exit code |
|---|---|---:|---:|
| Simulated quota errors on both Claude and Codex | Local Gemma (`gemma4:26b`) | 2 | 0 |
| Simulated quota error on Claude only | Codex subscription | 2 | 0 |
| No injected errors | Claude subscription | 2 | 0 |

Sixteen unit tests passed, and combined statement coverage across the core provider and wiki modules reached **90%.**

## 2. Twenty-document local pilot and 243-excerpt check

Twenty small video-analysis HTML documents were processed in local-only mode. Each excerpt is a whitespace-normalized paragraph from HTML text and tables, numbered against the cleaned document.

1. **First run**: 12 of 20 succeeded; **8 failed paragraph-index validation** and were rejected before saving.
2. **Constrained retry**: After restricting the **allowed paragraph numbers and maximum selection count**, the 8 failed documents succeeded on retry while the original 12 reused their cached cards.
3. **Full re-check**: Re-reading all 20 cached files verified source SHA-256 hashes, paragraph numbers, **243 cleaned excerpts**, and the local processing path with exit code 0.

If a source file is edited or deleted, its hash no longer matches and stale excerpts drop out of search automatically. Running search with the combined flag returns local wiki hits and legacy Second Brain results in **separate fields** — a test query (`Knowledge Wiki`) returned 5 wiki excerpts alongside 5 legacy index results without modifying the old index.

## 3. What is still unmeasured and undone

The 243-excerpt figure proves only **extraction fidelity against the source** — that the stored paragraphs exist verbatim in the cleaned document. Several bigger questions remain open.

| Area | Current status |
|---|---|
| **Scope of the 243 matches** | Verified by re-running the same HTML parser for excerpt comparison. **Missed key points, factual accuracy, and search accuracy or speed gains are not measured yet.** |
| **Conditions of the fallback test** | Only quota errors were injected synthetically. **Real quota exhaustion, real network outages, and live `llama.cpp` runs** have not been tested yet. |
| **Deployment & tool integration** | Tested on a single PC only. **Work PC deployment, [tc-team](/en/built/tc-team/index.md) and [Loki](/en/built/loki/index.md) integration, guest permission isolation, and TC evidence cross-checking** are not wired up yet. |

Next comes measuring whether retrieval accuracy and latency actually improve on a shared question set against the legacy index, before rolling out to a second PC or integrating with `tc-team` and `Loki`.

[Previous article · How Qwen4 and Jev handle one question](/en/writing/agents/qwen4-jev/index.md)
