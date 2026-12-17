# Analyzing Kling 4.5 · a 15-second battle from one prompt line

> Kling 4.5 Preview generates up to 45 seconds of video with dialogue, music and sound effects in one pass. I sorted out what the official docs say, then made an Arceus battle from one prompt line and one first-frame image and analyzed it scene by scene.

- Headline number: 4.5 Preview · one 480p draft
- Rendered page: https://aitryed.com/en/teardowns/games/kling-45/
- Other language: https://aitryed.com/ko/teardowns/games/kling-45/index.md
- Source (Kling 4.5 Preview feature page and FAQ): https://kling.ai/feature/kling-4-5-preview
- Source (Kling 4.5 Preview launch blog): https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access
- Site guide for agents: https://aitryed.com/en/llms.txt

---

Kling 4.5 Preview is the video model that Kling AI, Kuaishou's video generation service, released on December 14, 2026. Give it text or an image and it returns **3 to 45 seconds of video with dialogue, music and sound effects already attached**, in a single pass. The weights are not public. You use it in the Kling web or desktop app, and the video is rendered on Kling's servers.

My input was one prompt line and one picture of Arceus. I ran a single 480p draft, which free accounts can do, and got a 15-second fight. That result is below. I trimmed only the first 1.08 seconds, where my source picture showed through unchanged. Everything else is as generated.

<figure style="margin:32px 0 28px;background:var(--card);border:1px solid var(--hair);border-radius:10px;padding:16px 8px 12px">
  <video controls playsinline preload="metadata" poster="/images/kling45/arceus-battle-poster.webp" width="368" height="448" style="display:block;max-width:100%;width:368px;height:auto;margin-inline:auto;border-radius:6px"><source src="/images/kling45/arceus-battle.mp4" type="video/mp4" />Your browser cannot play this video.</video>
  <figcaption style="margin-top:12px;font-size:12px;color:var(--gray);line-height:1.55">Kling 4.5 Preview, 480p draft, 13.96 s, with sound. Prompt (in Korean): "A scene of Arceus and evil Arceus fighting fiercely." Arceus is a Pokémon character; this is a personal experiment.</figcaption>
</figure>

## One pass gives you picture and sound together

Most video models only make the picture, and sound gets added in a separate step. 4.5 Preview generates dialogue, music and effects alongside the frames, and the dialogue covers dozens of languages including Korean. Here is what the official feature page and FAQ state.

| Item | What Kling says |
| --- | --- |
| Length | 3 to 45 seconds per run, in one-second steps |
| Sound | Dialogue, music and effects generated together; two-channel stereo music |
| Quality | Check the idea as a 480p draft, then regenerate a 1080p final |
| Inputs | Text only · a first-frame image · first and last frame images |
| Not available | Intermediate keyframes, Omni Reference |
| Where | Web and desktop. Mobile is coming; API only for selected enterprises and developers |
| Price | 480p drafts work without a paid plan (credits are spent). Subscribers get up to 50% off until Dec 21 (UTC−8), from $0.014 per second |

[Feature page and FAQ](https://kling.ai/feature/kling-4-5-preview) · [Launch blog](https://kling.ai/blog/kling45preview-is-now-live-subscribers-get-early-access)

The row that matters most here is Inputs. The FAQ says the model runs **only in Keyframes mode** in the video workspace. So an image you upload is not a style reference. It becomes the **literal opening frame** of the clip, and that is exactly what showed up in my first second.

## The whole input was one line and one picture

| Input | Value |
| --- | --- |
| Prompt | One Korean line: 「아르세우스랑 악한 아르세우스가 치열하게 전투하는 장면」 ("a scene of Arceus and evil Arceus fighting fiercely") |
| First frame | A single Arceus PNG on a transparent background |
| Settings | 480p draft, 15 seconds |
| File returned | 368×448, 24 fps, 15.04 s, AAC stereo |

The file carries three separate AI labels: a "KlingAI 4.5 Preview" watermark in the lower right, an "AI" tag in the upper left, and an `AIGC` entry in the file metadata (`ContentProducer: kling`). The official pages don't mention any of them.

## Seven scenes in fifteen seconds

<figure style="margin:32px 0 28px;background:var(--card);border:1px solid var(--hair);border-radius:10px;padding:16px 8px 12px">
  <img src="/images/kling45/arceus-storyboard.webp" alt="Eight stills from the trimmed clip, 0.3 s to 13.4 s: two Arceus on a grid stage, blue and yellow beams colliding, an ice crystal, a golden vortex, a pillar of light, and scattering fragments" width="1490" height="902" style="display:block;max-width:100%;height:auto;margin-inline:auto" />
  <figcaption style="margin-top:12px;font-size:12px;color:var(--gray);line-height:1.55">Times refer to the trimmed clip. Every cut was chosen by the model.</figcaption>
</figure>

| Time | Scene |
| --- | --- |
| 0–1.5 s | The camera pulls back to reveal a digital grid arena with the two Arceus facing off |
| 1.5–3.5 s | A blue beam and a yellow beam meet head-on |
| 3.5–5.5 s | An ice crystal and a white sphere fill the frame |
| 6–7 s | Close-up on an Arceus wearing its golden ring |
| 7.5–9 s | A pillar of light rises from the empty arena |
| 9–12 s | They clash again on either side of the pillar |
| 12.5–14 s | The arena shatters and the clip ends |

I never split the prompt into shots. The model still built its own order of collision, crystal, close-up, pillar and collapse. On a spectrogram, the loud spikes line up with the collisions. Nothing in the audio looked like speech.

## What worked and what didn't

| What worked | Why I say so |
| --- | --- |
| Seven scene changes still read as one clip | Arena colours and beam colours hold to the end |
| Effects land with the picture | Audio peaks match the collision times |
| Wide shots keep the design | White body, golden ring and green gems survive across scenes |

| What didn't | Why I say so |
| --- | --- |
| My picture plays unchanged for the first second | Keyframes mode makes it the opening frame, transparency checkerboard and all |
| "Evil Arceus" never appears | The opponent is the same white and gold; only the beam colour (blue vs yellow) tells them apart |
| Close-ups smear | In close shots and fast moves, the body and legs blur into each other |
| No winner | It ends on drifting fragments |

The one lesson: **the first-frame slot sets the opening shot; it is not a reference slot.** If all you want is to show the model what a character looks like, upload a finished scene with a background, or plan to trim the start. I cut 26 frames (1.08 s) in an editor.

## What I didn't do

- **No 1080p final.** One draft is all I ran, so I can't say whether the final fixes the smearing.
- **No second run with the same input.** I don't know whether the scene order repeats or this run was luck.
- **No speech recognition on the audio.** "No dialogue" comes from reading the spectrogram by eye.
- **No first-plus-last-frame test.** Whether an evil Arceus image as the last frame would separate the two is the next experiment.
- **No timing or credit count** for the generation.
