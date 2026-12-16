# Loki

> Loki searches documents on my PC from Slack. Link reading is optional. Odin is my separate home installation.

- Headline number: v1.13.0
- Rendered page: https://aitryed.com/en/built/loki/
- Other language: https://aitryed.com/ko/built/loki/index.md
- Repository: https://github.com/nobles92ts-ship-it/loki-agent
- Site guide for agents: https://aitryed.com/en/llms.txt

---

From my phone, I ask in Slack, “What cancellation terms did we agree on last time?” **Loki** searches the documents it can access on my PC and replies in the same conversation.

## I use Loki at work and Odin at home

**Odin** is a separate installation I use at home. I haven’t confirmed a public repository or a separate release for Odin. The version and features below apply to the public release of Loki.

## What changed in Loki v1.13.0

With local semantic search enabled, [Loki v1.13.0](https://github.com/nobles92ts-ship-it/loki-agent/releases/tag/v1.13.0) mixes keyword matches with titles of documents that use related wording. Loki still checks the same file permissions before reading the original text.

Loki can read links the owner pastes directly into Slack only if that installation has a reader configured. This release also restores compatibility with the latest Codex CLI in sealed, read-only mode.

Since the previous public release, Loki has also started flagging partial results and caching text from unchanged files. [Commands](/en/built/loki/commands/index.md) shows how to interpret a partial count and which links qualify.

## How a message reaches the PC

The top of the diagram follows a request and its reply. Below it are the permissions for each sender and the programs you can swap.

> **[도판]** The top is the path a message takes, bottom left is who may ask for what, bottom right is how the ends swap. The <a href="/en/built/loki/architecture/">Architecture</a> part takes them apart one at a time.
>
> Loki on one page. 1, the path one message takes: it passes five stops, messenger, adapter, job line, AI and my PC, with a line a human holds between the adapter and the job line, and the answer walks the same path back. 2, before crossing that line, the adapter sorts the sender into three tiers. The owner can do everything, an org member can read named folders and use allowed commands, and a guest can only read allowlisted folders, with commands and tools blocked. 3, the messenger at the front and the AI at the back can be swapped, and the middle is only one thing.

## It suits jobs that take hours

Its best use is work that outlives the conversation. I send "run this job" from my phone, put the phone away and do something else, and hours later the report lands in that thread.

The PC does the work and the messenger is just a handle. Where I am does not matter, as long as I did not shut the machine down on my way out.

## The source is published

The source is open for anyone to look at. Something did come of that: a person using it found a bug and sent it back with the diagnosis and the fix attached.

## Written up in four parts

The architecture part covers swapping both the messenger and the AI while keeping one core. Commands asks how much a chat box can do. Permissions and guards is about letting other people use something that can touch my whole machine. Silent failures covers the bugs, and almost every one was "returned success and did nothing."

The last one is the most expensive story this project produced.

## The detailed record starts here

Mention it in Slack and it does the thing on the machine sitting under your desk. Discord runs on the same core.

Loki runs a CLI such as Claude Code or Codex that’s already signed in on the PC. In sealed mode, Loki selects material the sender can access and passes it to the model. The model cannot open files or run commands itself.

## Written up in four parts

| | The problem |
|---|---|
| [Architecture](/en/built/loki/architecture/index.md) | Swapping both the platform and the brain while keeping one core |
| [Commands](/en/built/loki/commands/index.md) | How much you can actually ask for through a chat box |
| [Permissions and guards](/en/built/loki/permissions/index.md) | Opening an agent with shell access on your own PC to other people |
| [Silent failures](/en/built/loki/silent-failures/index.md) | Almost every bug returned success and did nothing |

## What it's actually used for

For example, I can ask Loki to compare two versions of a long document. When I return to the conversation, I can see the progress updates and read what changed.

And one more — a session on another machine posts to Slack as me, and the Loki on this PC runs it. That story lives under [silent failures](/en/built/loki/silent-failures/index.md), because **it's a feature that came out of fixing a bug.**
