# optimizerDuck — a free tool that puts 61 hidden Windows settings on one screen

> An Instagram reel sold optimizerDuck as "the ultimate optimizer, now free". I opened the source. GitHub does not make your PC faster; the program you download from GitHub changes Windows settings. I read all 67k lines of C#, and the verdict is "home PC only, and pick by hand" (2026-11-30).

- Headline number: 0 PCs touched · 13,471 stars
- Rendered page: https://aitryed.com/en/teardowns/qa/optimizer-duck/
- Other language: https://aitryed.com/ko/teardowns/qa/optimizer-duck/index.md
- Source (The reel that introduced it (memory.editor, 35 s)): https://www.instagram.com/reel/DgO-7zIoU37/
- Source (github.com/itsfatduck/optimizerDuck): https://github.com/itsfatduck/optimizerDuck
- Source (The disclaimer, DISCLAIMER.md): https://github.com/itsfatduck/optimizerDuck/blob/master/DISCLAIMER.md
- Site guide for agents: https://aitryed.com/en/llms.txt

---

**optimizerDuck is a free Windows program that gathers settings Windows normally buries and turns them into switches on one screen.** I saw an Instagram reel announcing that "a Windows-only optimizer just went free", and opened the original. Short version: the tool is real, and well built. It is not, though, "a GitHub feature that boosts performance". GitHub is only the shop you download it from. The actual work happens inside your own PC, where it rewrites Windows settings.

> **[도판]** GitHub is only for the download. Everything it changes is a Windows setting on your machine, and the old value is saved before each change.
>
> How optimizerDuck works. GitHub is only where the program file is downloaded; everything after that happens inside your own PC. Only the items you pick change the Windows registry, services, power settings and scheduled tasks, and the old value is written to a revert file first. The only things that go out to the internet are an update check and a view-source button.

## First — what does an "optimizer" actually do?

Windows ships to hundreds of millions of PCs with identical defaults. So Microsoft picks settings that are "fine anywhere": save battery, send usage data home, keep apps and features running in case you want them.

Think of moving into a house where every light is on and every appliance is plugged in. An optimizer is a butler who turns off the lights you never use and sets the air conditioner to full blast instead of eco. The house does not get any bigger.

| Stock Windows | With optimizerDuck |
|---|---|
| Sends usage data and error reports to Microsoft | Stops sending them (privacy) |
| Lets the CPU and USB ports nap to save battery | Keeps them awake (power) |
| Animates menus and windows | Trims the effects so things open at once |
| Runs preinstalled apps and services you never touch | Stops or removes only the ones you pick |

Before tools like this, each of those meant editing the registry (Windows' hidden settings ledger) or typing commands. This program turns them into a screen of toggles.

## GitHub doesn't boost anything — it is just the shop

This is the part the reel blurs. GitHub is a public warehouse where developers keep code. Here it plays one role: **the place you download the program from.**

Everything after the download stays on your PC. Reading the source, I found two ways out to the internet. One asks "is there a newer version?". The other fetches the original code when you press "show me the code for this setting". I found no code that ships your usage anywhere.

## What it gets right — undo was built with care

The scary case with tools like this is "I changed it and can't change it back". optimizerDuck **writes down the original value before it changes anything.** Reverting walks the list backwards, newest change first. It even guards against a half-written undo file if the PC dies mid-save.

Each item carries a Safe / Moderate / Risky label and states what you gain and what you give up. Most items link to the Microsoft documentation that backs them. That sets it apart from tools that bundle forum folklore.

## What to watch — a few items trade security for speed

Five of the 61 items admit, in their own metadata, that they cost security. The headline one is **turning off Memory Integrity**. Memory Integrity is a shield that stops malicious code from wedging itself deep into Windows; switching it off buys a little game speed and drops the shield. That item is labelled Risky and asks for confirmation before it runs.

Blocking automatic disk encryption (BitLocker) and turning off Find My Device sit on the same side. So "enable everything" is the wrong way to use it. It is a pick-and-choose tool.

## How I'd use it

| Where | Call |
|---|---|
| **Work PC** | Not at all. It runs as administrator and rewrites system policy, which collides with company security |
| **Home gaming PC** | Restore point first, then mostly items labelled Safe |
| **The five security trade-offs** | Leave off. A few percent of speed is not worth what they remove |

One honest gap: I **never ran it** this time. So there is no number for how much faster anything gets. Everything below comes from reading the code and the docs.

## The detailed record starts here

**Verdict: conditional yes on a home PC, picked by hand; no on a work PC.** optimizerDuck is a Windows settings tool written in C# on .NET 10. The repository appeared on 2025-10-31 and gathered 13,471 stars in thirteen months. It is a single executable that runs elevated and, for the items you choose, edits the registry, services, power plans and scheduled tasks. I opened it to check two things: whether the reel's claim held up, and whether it is something I could put on a work machine.

## What it is — 61 tweaks, a settings panel, five tools

| Item | Measured (2026-11-30, commit `434c2a5`) |
|---|---|
| Size | 330 C# files · 67,558 lines including tests · 755 commits · 30 releases |
| Reach | 13,471 stars · 600 forks · v2.29.0 (2026-10-07) downloaded 160,361 times for x64 and 18,920 for arm64 |
| Launch | One portable exe · manifest asks for `requireAdministrator`, so every launch needs an admin prompt |
| Targets | Windows 10 and later · x64 and ARM64 |
| Licence | GPL-3.0. GitHub reports NOASSERTION, most likely because the LICENSE file opens with a two-line project blurb |
| Open issues | 5 — three feature requests, one dependency bump, one community thread |

The window has three parts.

| Part | Contents |
|---|---|
| **Optimize** | Seven categories — performance, privacy, GPU, power, bloatware and services, user experience, AI. **61 items** in a release build |
| **Customize** | Taste settings such as taskbar alignment, dark mode, file extensions (44, per the README) |
| **Tools** | System dashboard · startup manager · scheduled tasks · disk cleanup · bloatware remover |

⚠ The README says "42 tweaks across 7 categories". Counting the category files in the source gives 61, after excluding seven that only compile into debug builds. The docs have fallen behind the code, so I quote the code's number.

## How it works — declare the change, record the old value

Each item is one C# class. Most of them declare a list of "set this registry value to this", and a shared runner applies the list. Turning off Memory Integrity, for example, is one key and one value.

| Part | What the source shows |
|---|---|
| Risk label | `Risk = Safe / Moderate / Risky` per item. Release build: **30 Safe · 28 Moderate · 3 Risky** |
| Gains and costs | Declared with `Improves(…)` and `Costs(…)`. Costs tally: features 21 · power 12 · **security 5** · stability 2 |
| Evidence links | A `Sources` list per item — mostly Microsoft Learn or Support pages, a few pointing at other well-known tools such as WinUtil |
| Revert | `RevertManager` keeps one JSON file per applied item with the original values. It writes to a temp file and swaps it in, so no half-written file survives a crash, and it undoes **last in, first out** |
| Revert kinds | Registry · service · scheduled task · power plan · power setting · hibernation · USB power · shell command — eight in all |
| Restore point | Calls Windows System Restore directly over WMI. Creating one is the user's choice |
| State check | Each item has `IsSystemAtTargetAsync`, which reads the PC to decide whether the change is already in place (the "applied 3 days ago" badge in the reel) |

## What the source confirmed — five findings

1. **Two network paths.** `HttpClient` is used for the update check (`api.github.com/…/releases/latest`) and for view-source (`raw.githubusercontent.com`). A download helper exists (`StreamService.TryDownloadAsync`), but no optimization in this version calls it. There is no telemetry code.
2. **Only one confirmation prompt.** `ConfirmBeforeApply` is set on a single item, the Memory Integrity switch. The other four security trade-offs — blocking BitLocker auto-encryption, disabling Find My Device and the rest — carry a Moderate label and apply straight away.
3. **The three Risky items.** Memory Integrity (HVCI) off · AMD power gating off · NVIDIA dynamic P-state off. The last two keep the GPU from idling, which costs power and heat.
4. **It touches update behaviour too.** The Windows Update item blocks automatic reboots while someone is logged in and opts out of early feature updates. It is labelled Moderate.
5. **Docs and code disagree.** "42" in the README against 61 in the code. Nothing is hidden — the description is just stale — but anyone choosing from the reel or the README is switching on things they have not seen listed.

> **[도판]** The tool is trustworthy; the items still need choosing. Leave out the work PC and anything that gives up security.
>
> The verdict in three boxes. Use: a home gaming PC, restore point first, mostly Safe items. Pick carefully: power and GPU items, which cost electricity and heat. Don't use: a work PC and the five items that give up security. It was run zero times, so there is no speed number yet.

## Against my own setup — no place for it at work

I have two machines. The work PC is where I do game QA, under security software and company policy. Running an elevated tool that rewrites services and security settings there is a policy question before it is a speed question. It also skews QA: tune the test PC away from what ordinary players have, and you get bugs that only fail to show up on your machine.

The home PC is different. It is for games, and with the revert files and a restore point, trying it is cheap.

| Alternative | Relation to optimizerDuck |
|---|---|
| Changing things by hand in Settings | The same work, one at a time — slow, but you know exactly what moved |
| Other well-known tweak tools (WinUtil and similar) | Overlapping. optimizerDuck cites them as the basis for some items |
| Buying hardware | The README itself concedes this is the fastest route |

## Harvest and verdict

| Technique | Call |
|---|---|
| Picking Safe items on a home PC | ✅ **Conditional yes** — make a restore point first |
| Power and GPU items | ⏸ **Hold** — without a measurement, only the power and heat cost is certain |
| The five security trade-offs | ⛔ **No** — Memory Integrity, BitLocker, Find My Device |
| Work PC | ⛔ **No** — company policy, and it pulls the QA machine away from an average PC |
| Design idea: record the original value first and undo newest-first | ✅ **Worth borrowing** — the same order for any automation of mine that edits settings |

Cheap reverts are what hold this verdict up. There is a stop line too: if the restore point fails (the program tells you when System Restore is off), nothing gets applied that day.

## What I did not do

- **Zero runs.** It rewrites the system as administrator, so it never ran on the work PC. There is no speed figure.
- **Did not check the released exe against the source.** I did not build it myself and compare.
- **Did not hear the reel's audio.** The video is age- or region-restricted, so I only checked the on-screen captions.
- **Did not count the Customize items.** The 44 is the README's figure.
