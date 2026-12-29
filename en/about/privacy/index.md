# Privacy

> This site collects page view counts and basic visitor statistics via Google Analytics 4. There are no accounts or comments, and external font, hosting, and analytics services keep their own logs.

- Headline number: view count and analytics
- Rendered page: https://aitryed.com/en/about/privacy/
- Other language: https://aitryed.com/ko/about/privacy/index.md
- Site guide for agents: https://aitryed.com/en/llms.txt

---

**In one line — this site has no sign-ups or comments, and collects page view counts plus traffic statistics through Google Analytics 4. It also fetches fonts from elsewhere, and the hosting and analytics services keep their own logs.**

⚠ **The actual policy is the text below "The detailed record starts here."** What follows here is that, in plain terms.

## What I collect — view counts and traffic statistics

| What sites usually have | Here |
|---|---|
| Sign-up | **None** |
| Forms | **None** |
| Comments | **None** |
| Cookies | ⚠ **Used** — for Google Analytics 4 measurement |
| Traffic analytics | ⚠ **Used** — Google Analytics 4 (pageviews, visitors, device, country) |
| View count | ⚠ **Counted** — simple per-page counter |

The built-in view count simply adds 1 to how many times a page has been opened. Since 17 December 2026, this site also uses **Google Analytics 4 (GA4)** to measure pageviews, monthly active users (MAU), desktop vs. mobile usage, and country-level traffic.

When you choose a language, this browser saves it in `localStorage` for your next visit. Clearing site data resets your choice.

**One `sessionStorage` slot is kept in your browser** so refreshing the same page in the same tab does not increment the built-in view count twice; it disappears when you close the tab. GA4 sets browser cookies to distinguish visits and sessions.

Opening a page sends requests to **five places.** And each of them **keeps its own records.**

| Where | What is passed | Why it is needed |
|---|---|---|
| **Where the site is hosted** | Your address, the time, browser details | **To send you the page** |
| **Font provider 1** | The same | **Latin typefaces** |
| **Font provider 2** | The same | **Korean typefaces** |
| **Where the count is kept** | The same, plus **the address of the page you are reading** | **How many times that page was opened** |
| **Analytics (Google Analytics 4)** | Connection details, page URL, device/browser, cookie ID | **Visitor and traffic statistics** |

⚠ The fourth (built-in view count) is called **only on documents and the front page.** The fifth (GA4) runs across **all pages.**

In other words: **to use nice typefaces, a visitor's connection details reach those companies once.**

## Why bother writing that down

I do not have to. Plenty of sites stop at **"we collect nothing,"** and **that sentence is not a lie.**

But a reader hears it as **"no record of me exists anywhere."** And that is not true.

> **Me not collecting and no record existing are different things. Leave the difference unstated and the unstated reading is the flattering one.**

So **the places I do not control are written down too.**

## The detailed record starts here

**Updated 17 December 2026**

## What this site collects — built-in view counts and Google Analytics 4

It's a static site, so there is no user server. No accounts, no forms, no comments. Since 17 December 2026, it uses **Google Analytics 4 (GA4)** alongside its lightweight view counter.

- **Built-in view counter**: On document pages and the front page a separate counting function (`aitry-views.vercel.app`) increments a cumulative counter for that path. **What is stored is a pair — address and cumulative count — with no visitor identifier.** One `sessionStorage` slot avoids duplicate counts on refresh within the same tab and is deleted when the tab closes. Where Pixling's download count is shown, the same function only reads the public GitHub release count. For the number on the Stained Glass Race card, the same server reads a single total, the number of races started by everyone, from the game's server.
- **Google Analytics 4 (`G-QTDFHGF8M1`)**: Collects aggregated traffic statistics including pageviews, active users (MAU), device and browser breakdown, country/region, and referral sources. Google may set analytics cookies (such as `_ga`) in your browser. You can opt out via your browser's cookie controls or the [Google Analytics Opt-out Browser Add-on](https://tools.google.com/dlpage/gaoptout).

Search runs inside your browser — the index is fetched once from this site and filtered locally. **What you type is never sent anywhere.**

## Five places requests are sent

Opening a page makes requests to the five places below.

| Where | What reaches them | Why |
|---|---|---|
| **GitHub Pages** — hosting | IP address · timestamp · browser details | To send you the page |
| **Google Fonts** | the same | Latin typefaces (Inter · IBM Plex Mono) |
| **jsDelivr** — CDN | the same | Korean typeface (Pretendard) |
| **Vercel** — view counting | the same, plus **the page address being viewed** | Cumulative view count for that page |
| **Google Analytics 4** (`googletagmanager.com`) | connection details · page URL · device/browser · cookies | Site traffic statistics |

All five operate under their own privacy policies. **The records the first three keep, I neither see nor retain.**

⚠ **The fourth and fifth are my own accounts.** I run the Vercel counting function and the Google Analytics 4 property, and only inspect aggregated statistics and view counts.

⚠ The fourth request happens **only on document pages and the front page.** The fifth (GA4) runs across **all pages.**

⚠ Something else held the fourth slot once — Hugging Face, serving card images in Just out. **It was removed on 20 August 2026**, the built-in view count was added on **17 September 2026**, and **Google Analytics 4** was added on **17 December 2026**, making five places. **Nothing leaves the table above while you are on this site.**

## Ads — none at present

**As of 19 August 2026, this site carries no advertising.**

If Google AdSense is served here in future, the following will apply.

- Third-party vendors, including Google, **use cookies** to serve ads based on prior visits to this site or others.
- Personalised advertising can be turned off at [Google Ad Settings](https://adssettings.google.com).
- Third-party vendor cookies can be declined in bulk at [aboutads.info](https://www.aboutads.info/choices/).

⚠ This section gets rewritten **on the day ads actually go live** — the "none at present" line comes out then. It will not claim ads are running while they are not.

## About Just out

Just out gathers titles and links from public places — arXiv, Hugging Face, GitHub, Hacker News, and company blogs.

- **It does not use anything about you.** What gets collected is decided without reference to the visitor. There is no personalisation and no recommendation.
- **Originals are not reproduced here.** Only a title, a short quote, and a link back. You read the thing where it lives.
- The "location, estimated" badge on a card is a guess from **one self-written profile string on a public account**. It has nothing to do with you.
- The image on a paper card is **the share card Hugging Face generates for that paper** — not the paper's own figures.
  Linking the original would make your browser call out to them, so **I fetch it, shrink it, and serve it from here.**
  The source is named on every card, and the title links to the original on arXiv.

## When it changes, it changes here

If a tracking tool goes in, ads start, or the list of things fetched from elsewhere grows, this page gets corrected starting with its date. **The built-in view count on 17 September 2026 and Google Analytics 4 on 17 December 2026 were both documented here as promised.** If this document disagrees with what the site actually does, that is my fault.

## Contact

Open a GitHub issue — the link is at the bottom left.
