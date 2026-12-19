# I turned on speculative decoding for a local LLM — excerpts got faster, questions got slower

> n-gram speculative decoding helped when the model re-copied text it had already seen and hurt when it wrote something new. Two small batches, and the design change that followed — the model stops writing sentences and only picks.

- Headline number: excerpts ~24% faster · question writing ~16% slower
- Rendered page: https://aitryed.com/en/writing/agents/speculative-decoding/
- Other language: https://aitryed.com/ko/writing/agents/speculative-decoding/index.md
- Source (Video (YouTube Shorts) — "LLM의 Fast Mode원리 (?)", where the idea for this experiment came from): https://youtube.com/shorts/fXaK-tzDMNk
- Source (llama.cpp docs — Speculative Decoding): https://github.com/ggml-org/llama.cpp/blob/master/docs/speculative.md
- Source (Paper — Fast Inference from Transformers via Speculative Decoding (Leviathan et al., ICML 2023)): https://proceedings.mlr.press/v202/leviathan23a.html
- Site guide for agents: https://aitryed.com/en/llms.txt

---

**In one line — I switched on a feature that lets a model on my own PC guess ahead at text it has already produced (speculative decoding). Re-copying source text got about 24% faster, writing fresh questions got about 16% slower, so the next design stops the model from writing sentences at all and has it only pick.**

## First, a faster way to take dictation

Picture a dictation where the teacher reads the same sentence twice. The classmate next to you says "I wrote this line a minute ago" and pencils in the next eight characters before the teacher gets there. The teacher only skims them. If they are right, you gained eight characters in one step. If not, you rewrite from the first wrong one.

**That is speculative decoding.** An AI writes in small pieces called tokens, roughly a short word or a syllable or two. Normally the big model does one full calculation for every token. With speculative decoding a cheap "guesser" proposes a few next tokens first, and the big model checks all of them in one go. Whatever was right costs one calculation instead of many. The [paper](https://proceedings.mlr.press/v202/leviathan23a.html) describes it as a way to speed things up while the big model still has the final say.

The version I used has no separate guesser. llama.cpp's `ngram-simple` looks back through the tokens so far for the same last four tokens. If it finds them, it proposes up to eight tokens that followed them last time. It is like flipping back in a notebook to see what came after this phrase before. No small draft model is involved, and the [llama.cpp docs](https://github.com/ggml-org/llama.cpp/blob/master/docs/speculative.md) call it the simplest self-speculative approach.

## It moved in opposite directions depending on the job

I ran two batches of local QA-review jobs on the same inputs in the same order. The model was already loaded, and for each batch I added up the round-trip time of every request.

| Job | Normal run | Speculative | Change | Proposed → accepted |
|---|---:|---:|---|---:|
| Source excerpts plus follow-up questions, 8 requests | 5.31 s | 4.03 s | about 24% faster | 1,032 → 700 tokens |
| Writing short review questions, 12 requests | 2.58 s | 2.99 s | about 16% slower | 272 → 49 tokens |

The first job re-copies text that was already in the input, so most proposals landed. The second writes new questions, and few did. It got slower where proposals rarely hit; I suspect the cost of making and checking wrong guesses, but I did not measure that part separately.

All this supports is a narrow observation: **acceptance was high on a repetitive job.** It is not evidence that the overall work got faster or more accurate.

## So the model no longer writes the sentence

Something worse than speed showed up along the way. When the model wrote the review questions freely, it sometimes turned a negative condition in the source into a positive one. Here is the same shape, rebuilt with invented sentences.

<div class="ex">
  <div><b>Model writes the question freely</b><p>Source: "A temporary password cannot be used 10 minutes after it is issued." → Question: "Did you confirm it can still be used after 10 minutes?"</p></div>
  <div class="o"><b>Code picks the span from the source</b><p>"A temporary password <strong>cannot be used 10 minutes after it is issued.</strong>" — the highlighted words are the source's own.</p></div>
</div>

A faster pipeline just produces the wrong question sooner. So I split the work. Code builds highlight candidates from the source first, and only when there are several does the model pick one starting position. That is where its job ends. The model does not decide whether a test passed.

I ran the new method on 78 earlier review records. Rules alone settled 24, five reused the choice from an identical request, and the model was actually called 49 times. With the model already loaded, all 78 finished in 12.592 s. Speculative decoding was off for this step.

## The detailed record starts here

**Recorded 2026-12-20.** One PC, a small experiment. It is not a product comparison or a benchmark — it asks whether this feature helps my own jobs.

## 1. Setup and measurement conditions

| Item | Value |
|---|---|
| GPU | RTX 5070 Ti 16 GB |
| Model | MiniCPM5-15B-A2.5B, Q4_K_M (a compressed build that takes less memory) |
| Runner | llama.cpp b13043, CUDA 13.5 |
| Context | 4,096 tokens (the space the question, source and answer share) |
| Temperature | 0 (always take the single most likely token) |
| Slots | 1 (one request at a time) |
| Speculative decoding | `ngram-simple`, 4-token lookup, up to 8 tokens proposed, no draft model |
| Comparison | average of 2 normal runs against 1 speculative run |
| Timing | after the model was loaded, the sum of per-request round trips for each batch |

The current llama.cpp docs default to a 12-token lookup and a 48-token proposal. I lowered both, to 4 and 8. I did not compare against the defaults.

The base setup is the same family as [Where a local LLM fits](/en/writing/agents/local-llm/index.md). That post is about running locally at all; this one adds a single feature on top.

## 2. The two batches

**Source excerpts and follow-up questions, 8 requests** went from 5.31 s to 4.03 s, about 24% faster. Of 1,032 proposed tokens, 700 were accepted, roughly 68%.

**Writing short review questions, 12 requests** went from 2.58 s to 2.99 s, about 16% slower. Of 272 proposed tokens, 49 were accepted, roughly 18%.

The two results point opposite ways, so the only thing they support is a hypothesis: whether to switch this on depends on how much the job repeats earlier text. Two points cannot say where the break-even acceptance rate is. Output length and wording also differed from run to run, and I did not look into why. These are similar jobs compared, not identical ones.

## 3. The flipped question and the redesign

With question writing left to the model, a source condition ending in "cannot" came back as a question that assumed "can". Someone following that question would check for the opposite behavior. That worried me more than the slowdown, because a wrong question comes out looking just as confident as a right one.

The fix removes the model's sentence writing.

1. Code reads the source and builds candidates for what to highlight.
2. If there is one candidate, or rules decide it, the model is not called.
3. If there are several, the model picks a single starting position.
4. The highlighted text is taken from the source as it is.

The model only chooses among candidates, so it has no room to turn a negative into a positive.

## 4. Checking the new method

I ran it over 78 earlier review records.

| How it was handled | Count |
|---|---:|
| Rules alone | 24 |
| Reused the choice from an identical request | 5 |
| Model actually called | 49 |
| Total | 78 |

With the model ready, the whole run took 12.592 s. The output matched the source text and the 78 earlier records. Speculative decoding was off for this step, and a comparison with it on is not included here.

## 5. What I have not checked

| Area | Where it stands |
|---|---|
| Number of runs | Two normal runs averaged, one speculative run. I do not know the spread. |
| Sample size | 8 and 12 requests. Small. |
| Output | Length and wording changed between runs, and I did not find out why. |
| Break-even | I did not measure the acceptance rate where it starts to pay off. |
| Draft-model approach | Not used. These results apply to `ngram-simple` only. |
| Choice of highlight position | I did not check whether the position the model picks is the best one. What I checked is that the sentence is the source's own wording. |
| Commercial services | The video gave me the idea. I do not know what any commercial service's fast mode does inside, and I am not claiming to. |

These numbers come from two small experiments. Please do not quote them as an overall speed or accuracy gain.
