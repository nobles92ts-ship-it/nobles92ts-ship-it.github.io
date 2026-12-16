# Session Deck

> View Paseo sessions from different workspaces and hosts side by side.

- Headline number: Paseo v0.21.3+
- Rendered page: https://aitryed.com/en/built/session-deck/
- Other language: https://aitryed.com/ko/built/session-deck/index.md
- Repository: https://github.com/nobles92ts-ship-it/session-deck
- Site guide for agents: https://aitryed.com/en/llms.txt

---

Session Deck is a Paseo plugin that puts chats from several computers into one view. Put a desktop coding session and a laptop test session in the same deck, then split the screen to follow both. Indicators on the deck show when a session is running or needs attention.

<figure style="margin:24px 0">
  <a href="/images/session-deck/add-session.png"><img src="/images/session-deck/add-session.png" width="1160" height="744" style="display:block;max-width:100%;height:auto" alt="The Session Deck picker showing sessions from a desktop and a laptop"></a>
  <figcaption style="margin-top:8px;font-size:0.875em">The Add to deck picker uses sample data. Open the image to see it at full size.</figcaption>
</figure>

## Install on the host that will store your decks

Use Paseo 0.21.3 or later on desktop or web. Run this command on the host where you want to save your layouts.

```sh
paseo plugin add git:nobles92ts-ship-it/session-deck --ref v0.1.0
```

1. Open **Session Deck** in the Paseo sidebar.
2. Select **+** next to the deck name to create a deck.
3. Select **+** in the session strip, then choose a session in **Add to deck**.
4. Drag a session title to an edge to split the view. Drag the divider to resize the panes.

Installation and launch were verified from the GitHub tag. Paseo has also accepted v0.1.0 into its official plugin registry. [Registry pull request](https://github.com/getpaseo/plugins/pull/5831)

## The detailed record starts here

### Layouts follow the installation host

The host stores your deck layouts and appearance settings. Connect each client to that installation to use the same arrangement across computers. You also need an active connection to the host of any remote chat you open. On the web, use HTTPS or localhost.

Use `Ctrl+1–9` to switch decks and `Alt+1–9` to select a session in layout order. These bindings are configurable in Paseo. Removing a session from a deck keeps the original conversation in Paseo.

### Sidebar plugins need a compatible integration

The picker lists enabled sidebar plugins that support Session Deck integration. Install those separately. Version 0.1.0 supports desktop and web.

[GitHub repository](https://github.com/nobles92ts-ship-it/session-deck) · [v0.1.0 English guide](https://github.com/nobles92ts-ship-it/session-deck/blob/v0.1.0/OVERVIEW.md) · [Korean guide](https://github.com/nobles92ts-ship-it/session-deck/blob/v0.1.0/OVERVIEW.ko.md) · [Paseo submission](https://github.com/getpaseo/plugins/issues/5830)
