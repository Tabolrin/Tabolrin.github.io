# DnD Portal — AI Injection Guide

This document tells you (the AI) exactly how this project is structured and how to add or modify content. Read this before touching any file.

---

## Hosting: GitHub Pages

- **Free tier, forever** — no bandwidth limits for personal use.
- Everything lives in **one public repo** named `<username>.github.io`.
- The repo root = `https://<username>.github.io/`
- Each campaign = a **subfolder** = `https://<username>.github.io/<campaign-slug>/`

### One-time setup (user does this once)
1. Create a GitHub account.
2. Create a repo named exactly `<username>.github.io` (public).
3. Go to repo Settings → Pages → Source: `main` branch, `/ (root)`.
4. Push files. Live in ~1 minute.

---

## File & Folder Structure

```
<username>.github.io/          ← repo root
│
├── index.html                 ← PORTAL (main landing page)
├── AI-GUIDE.md                ← this file
│
├── ember-crown/               ← CAMPAIGN SUBFOLDER
│   ├── index.html             ← campaign home page
│   ├── notes.html             ← session notes
│   ├── npcs.html              ← NPC tracker
│   ├── map.html               ← world map page
│   └── img/                   ← images for this campaign
│
├── leviathan-sea/
│   └── index.html
│
└── shattered-accord/
    └── index.html
```

**Rules:**
- Slug (folder name) must be lowercase, hyphen-separated, no spaces.
- All links inside a campaign page should be **relative** (e.g., `./npcs.html`, not absolute URLs).
- Images go in `<campaign>/img/` to keep things tidy.

---

## How to Add a New Campaign to the Portal

Open `index.html`. Find the comment:

```html
<!-- ADD CARD PLACEHOLDER — remove when grid is full -->
```

**Paste a new `<article class="campaign-card">` block BEFORE that placeholder.**

### Campaign Card Template

```html
<article class="campaign-card" data-tags="TAG1 TAG2" data-status="STATUS">
  <div class="card-banner">
    <!-- Optional: add style="background-image:url('./SLUG/img/banner.jpg')" to the div -->
    <span class="card-icon">EMOJI</span>
    <span class="card-status status-STATUS">STATUS_LABEL</span>
  </div>
  <div class="card-body">
    <h2 class="card-title">CAMPAIGN NAME</h2>
    <p class="card-system">GAME SYSTEM · Party of N</p>
    <p class="card-desc">
      SHORT DESCRIPTION (2–3 sentences, flavour text welcome).
    </p>
    <div class="card-tags">
      <span class="tag">TAG1</span>
      <span class="tag">TAG2</span>
    </div>
  </div>
  <div class="card-footer">
    <a href="./SLUG/" class="btn btn-primary">Enter Campaign →</a>
    <!-- Optional extra links: -->
    <a href="./SLUG/notes.html" class="btn btn-ghost">Notes</a>
  </div>
</article>
```

### Field Reference

| Field | Values / Notes |
|---|---|
| `data-tags` | Space-separated; must match a `data-filter` value in the filter bar to be filterable. Use: `active`, `complete`, `hiatus`, `planned`, `dnd5e`, `pathfinder`, `homebrew`, or any new tag you add. |
| `data-status` | `active` \| `hiatus` \| `complete` \| `planned` |
| `status-STATUS` class on `.card-status` | Same value — controls the badge colour. CSS classes: `status-active`, `status-hiatus`, `status-complete`, `status-planned`. |
| `.card-icon` | Any emoji that fits the campaign tone. |
| Banner background | Default is a gold/dark gradient. Override inline: `style="background: linear-gradient(…)"` or `style="background-image:url('./slug/img/banner.jpg')"`. |
| `href` on buttons | Always relative. Portal → campaign: `./slug/`. Campaign page link: `./slug/notes.html`. |

### Adding a New Filter Tag

1. Add the button to the filter bar in `index.html`:
```html
<button class="filter-btn" data-filter="NEW-TAG">New Tag</button>
```
2. Add `NEW-TAG` to the relevant cards' `data-tags` attribute.

---

## How to Create a Campaign Sub-Site

Each campaign subfolder needs at minimum an `index.html`. Use the template below as a starting point; it shares the same design tokens as the portal so the look is consistent.

### Campaign Page Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>CAMPAIGN NAME — DnD</title>
  <style>
    :root {
      --bg: #0e0c0a; --bg-card: #1a1612; --border: #3d2f1e;
      --accent: #c8922a; --accent-dim: #7a5518;
      --text: #e8dcc8; --text-muted: #8a7a68;
      --font-head: 'Palatino Linotype', serif; --font-body: Georgia, serif;
    }
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
    body { background: var(--bg); color: var(--text); font-family: var(--font-body); padding: 2rem 1rem 4rem; }
    a { color: var(--accent); }
    nav { display: flex; gap: 1rem; flex-wrap: wrap; border-bottom: 1px solid var(--border); padding-bottom: 1rem; margin-bottom: 2rem; }
    nav a { font-size: 0.9rem; }
    h1 { font-family: var(--font-head); color: var(--accent); font-size: clamp(1.8rem, 4vw, 2.8rem); margin-bottom: 0.5rem; }
    h2 { font-family: var(--font-head); color: var(--accent); font-size: 1.4rem; margin: 2rem 0 0.6rem; }
    p { line-height: 1.65; margin-bottom: 0.8rem; }
    .container { max-width: 860px; margin: 0 auto; }
  </style>
</head>
<body>
<div class="container">
  <nav>
    <a href="../">← Portal</a>
    <a href="./index.html">Home</a>
    <a href="./notes.html">Session Notes</a>
    <a href="./npcs.html">NPCs</a>
    <a href="./map.html">World Map</a>
  </nav>

  <h1>CAMPAIGN NAME</h1>
  <p class="subtitle" style="color:var(--text-muted); font-style:italic;">GAME SYSTEM · STATUS</p>

  <h2>Overview</h2>
  <p>CAMPAIGN DESCRIPTION</p>

  <h2>Party</h2>
  <p>PARTY MEMBERS</p>

  <!-- Add more sections as needed -->
</div>
</body>
</html>
```

**Common sub-pages to create:**
- `notes.html` — session-by-session log
- `npcs.html` — NPC tracker (name, faction, notes, status)
- `map.html` — embed an image map or link to a hosted map
- `lore.html` — world-building / setting info
- `rules.html` — house rules

---

## AI Prompt Templates

Use these prompts verbatim (or paste them) when asking the AI to generate content.

### Add a campaign card to the portal
```
Read AI-GUIDE.md. Add a new campaign card to index.html for:
  Name: [CAMPAIGN NAME]
  Slug: [folder-slug]
  System: [game system]
  Status: [active|complete|hiatus|planned]
  Tags: [tag1 tag2]
  Icon: [emoji]
  Description: [2-3 sentences]
  Extra pages: [notes, npcs, map, etc.]
Use the campaign card template from AI-GUIDE.md. Insert before the .card-add placeholder.
```

### Generate a full campaign sub-site
```
Read AI-GUIDE.md. Create the following files for campaign "[CAMPAIGN NAME]" in folder [slug]/:
  - index.html (use campaign page template)
  - notes.html (session log, empty starter)
  - npcs.html (NPC table: name, race, role, allegiance, notes)
  - [any other pages]
Campaign details:
  [paste your notes / setting info here]
Keep styling consistent with the portal design tokens in AI-GUIDE.md.
```

### Add a session log entry
```
Open [slug]/notes.html. Append a new session entry:
  Session #: [N]
  Date played: [date]
  Summary: [paste your notes]
Use an <article> or <section> with an <h2> for the session number/date and <p> tags for the summary.
```

### Update campaign status
```
In index.html, find the campaign card for "[CAMPAIGN NAME]".
Change data-status to [new-status], the .card-status class to status-[new-status],
and the badge text to [New Status Label].
```

---

## Design Tokens (quick theming reference)

All colours and fonts are CSS custom properties on `:root` in each file. To retheme a page, just change these values:

| Token | Default | Purpose |
|---|---|---|
| `--bg` | `#0e0c0a` | Page background |
| `--bg-card` | `#1a1612` | Card background |
| `--border` | `#3d2f1e` | Borders, dividers |
| `--accent` | `#c8922a` | Gold — headings, links, highlights |
| `--accent-dim` | `#7a5518` | Darker gold — buttons, hover states |
| `--text` | `#e8dcc8` | Body text |
| `--text-muted` | `#8a7a68` | Secondary text, placeholders |
| `--font-head` | Palatino | Headers |
| `--font-body` | Georgia | Body text |

To create a variant theme (e.g. a blue ocean theme for a nautical campaign), override these tokens at the top of that campaign's CSS block.

---

## GitHub Deployment Cheatsheet

```bash
# First time
git init
git remote add origin https://github.com/<username>/<username>.github.io.git
git add .
git commit -m "Initial portal"
git push -u origin main

# Every update
git add .
git commit -m "Add [campaign name]"
git push
```

Live URL: `https://<username>.github.io/`

---

*This guide is designed to be read by an AI. Keep it updated when you add new campaigns or change the structure.*
