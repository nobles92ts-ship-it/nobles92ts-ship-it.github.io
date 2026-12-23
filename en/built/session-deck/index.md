# Session Deck

> See several AI chats side by side and group them like folders.

- Headline number: Paseo v0.21.3+
- Rendered page: https://aitryed.com/en/built/session-deck/
- Other language: https://aitryed.com/ko/built/session-deck/index.md
- Repository: https://github.com/nobles92ts-ship-it/session-deck
- Site guide for agents: https://aitryed.com/en/llms.txt

---

Session Deck lets you see several AI chats on one screen. It is a plugin, a small add-on, for **Paseo**, the app you use to give work to AI agents.

Think of a desk. Instead of pulling papers out of a drawer one at a time, you spread out everything one job needs. When you move to another job, you switch desks. Each of those desks is a **deck**.

<figure style="margin:24px 0">
  <a href="/images/session-deck/overview-en.png"><img src="/images/session-deck/overview-en.png" width="1280" height="860" style="display:block;max-width:100%;height:auto" alt="Website and Game decks at the top, with the Fix login and Home page chats side by side below."></a>
  <figcaption style="margin-top:8px;font-size:0.875em">1 is a deck, 2 is a session, and 3 is another session beside it. These are sample chats; select the picture to enlarge it.</figcaption>
</figure>

## Three words are enough

| Word | In plain terms | Where to look |
|---|---|---|
| **Session** | One chat with an AI | The name tab above a chat |
| **Deck** | A desk holding related chats | The names along the top |
| **View** | One part of a split screen | The box a chat sits in |

## Installing takes one command

Did the **?** button in Session Deck bring you here? Then it is already installed, and you can skip to the next section.

You need Paseo 0.21.3 or later. On the computer where Paseo runs, open a terminal (the window where you type commands) and paste this line.

```sh
paseo plugin add git:nobles92ts-ship-it/session-deck --ref v0.3.1
```

**Session Deck** then appears in the Paseo sidebar. Even if you use several computers, run this on only one of them.

## Your first deck takes four steps

1. **Make a desk.** Open Session Deck in the sidebar and press **+** beside the deck names at the top.
2. **Put a chat on it.** Press **+** on the row with the chat names. The Add to deck window opens; pick a chat from the list.
3. **Place another beside it.** Drag a chat's name to the right edge of the screen and let go. The screen splits in two. The other three edges work the same way.
4. **Adjust the sizes.** Drag the line between the two views, or double-click it to make them equal again.

To move a chat to another desk, drag its name onto that deck's name at the top.

## You can start a new chat without leaving the deck

Press **+** on the chat row and choose **New session**. Pick a folder, type a name, choose the AI you want, then press **Start in this deck**.

<figure style="margin:24px 0">
  <a href="/images/session-deck/create-en.png"><img src="/images/session-deck/create-en.png" width="1280" height="860" loading="lazy" style="display:block;max-width:100%;height:auto" alt="The Start a session window with a project folder, a name, a provider and a model."></a>
  <figcaption style="margin-top:8px;font-size:0.875em">1 is the folder the AI will work in, 2 is the chat name, and 3 is the AI. The provider is the service behind it, such as Claude.</figcaption>
</figure>

## Dots and rings show who is waiting for you

There is no need to open every chat to check on it. Look at the mark beside its name.

| Mark | Meaning | What to do |
|---|---|---|
| Spinning ring | The AI is working | Wait |
| Red dot | Finished but unread, or waiting for your answer | Open it |
| No mark | Nothing new | Leave it |

Deck names carry the same marks, so you will notice even while you are looking at a different deck.

<figure style="margin:24px 0">
  <a href="/images/session-deck/buttons-en.png"><img src="/images/session-deck/buttons-en.png" width="1280" height="860" loading="lazy" style="display:block;max-width:100%;height:auto" alt="Pencil edits the look, plus adds a chat, two icons split the view, and the diagonal arrow enlarges it."></a>
  <figcaption style="margin-top:8px;font-size:0.875em">What the buttons above a chat do. Point at one to see its name.</figcaption>
</figure>

## A chat and its session always share one name

It would be confusing if the Paseo sidebar called a chat one thing and the deck called it another. So they stay matched: rename either one and the other follows.

<figure style="margin:24px 0">
  <a href="/images/session-deck/names-en.png"><img src="/images/session-deck/names-en.png" width="1280" height="860" loading="lazy" style="display:block;max-width:100%;height:auto" alt="The Fix login chat in the sidebar and the Fix login session in the deck have the same name."></a>
  <figcaption style="margin-top:8px;font-size:0.875em">The chat name in the sidebar (1) and the session name in the deck (2) are the same.</figcaption>
</figure>

**Deck names are separate.** A deck name is a label for the desk, so call it "Website" or "This week" or anything you like. Double-click the name to change it.

## Common questions

**Does closing a session delete the chat?**<br>No. You are only clearing it off the desk. The conversation stays in Paseo.

**Can I see chats on another computer?**<br>Yes, as long as that computer is on and connected to Paseo. Add the small helper described below if you also want to rename its chats.

**Does it work on a phone?**<br>The Paseo mobile app is not supported. Use the desktop app or the web.

**How do I enlarge one chat?**<br>Press the diagonal arrow at the right end of its row. Press it again to go back.

**Is there a faster way to switch?**<br>`Ctrl+1–9` switches decks and `Alt+1–9` switches sessions. You can change the keys in Paseo under Settings → Shortcuts.

**Why do pictures load again?**<br>Chats you viewed recently stay open while you move between decks. If you leave the Session Deck screen and come back, pictures load again. I have not solved that yet.

## The detailed record starts here

### Layouts follow the installation host

The computer where you installed Session Deck (the host) stores your layouts and appearance settings. Connect your other computers to that host to see the same decks. You also need an active connection to the host of any remote chat you open. On the web, use HTTPS or localhost.

### Other computers get a small helper

The helper renames chat tabs and lists subagents on a computer that does **not** have Session Deck itself. Run this there.

```sh
paseo plugin add git:nobles92ts-ship-it/session-deck:companion --ref v0.3.1
```

### When a workspace holds several sessions, the first one matches

A workspace is one row in the Paseo sidebar. If it holds several sessions, the first follows the sidebar name and the others keep their own tab names.

### How images and data are handled

You can decorate decks with PNG, JPEG and WebP images up to 10 MB; they are resized before being saved. Deck names, session and computer identifiers, titles and those images live in the plugin settings on the host, where anyone with access to the settings can see them. Conversations and sign-in details are not copied.

Renaming a tab runs the Paseo command-line tool on the computer that owns the chat. The subagent list is read from the Paseo database file on that computer.

### Sidebar plugins need a compatible integration

The picker lists enabled sidebar plugins that support Session Deck integration. Install those separately.

[GitHub repository](https://github.com/nobles92ts-ship-it/session-deck) · [Registry pull request](https://github.com/getpaseo/plugins/pull/5831) · [Paseo submission](https://github.com/getpaseo/plugins/issues/5830)
