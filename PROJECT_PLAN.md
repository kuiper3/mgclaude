# Magic Garden Tracker — Project Plan

## Overview
A modular web app for tracking plants, pets, and profits in the Magic Garden Discord game (magicgarden.gg). Hosted on **Vercel**, with **Supabase** for persistent data. The **Stock Tracker** remains a separate app hosted on **Railway** (Discord bot polling architecture).

---

## File Structure

```
magic-garden-tracker/
├── index.html              ← Main entry point (shell + nav)
├── PROJECT_PLAN.md         ← This file
├── css/
│   ├── main.css            ← Global styles, CSS variables, layout
│   ├── nav.css             ← Sidebar/nav styling
│   ├── plants.css          ← Plant tracker styles
│   ├── pets.css            ← Pet tracker styles
│   └── profits.css         ← Profit manager styles
├── js/
│   ├── app.js              ← Router / page switching logic
│   ├── modules/
│   │   ├── plants.js       ← Plant tracker logic & rendering
│   │   ├── pets.js         ← Pet tracker logic & rendering
│   │   └── profits.js      ← Profit manager logic & rendering
│   └── utils/
│       ├── supabase.js     ← Supabase client init & helpers
│       └── storage.js      ← Local fallback / caching helpers
└── assets/                 ← Icons, images (added as needed)
```

---

## Pages / Sections

| Section         | Description                                      | Status  |
|-----------------|--------------------------------------------------|---------|
| **Plants**      | Track 47 crop types × 12 variants, check off collected | Planned |
| **Pets**        | Track 21 pet types × 4 variants, check off collected   | Planned |
| **Profits**     | Profit calculator / manager (TBD details)              | Planned |
| **Stock Tracker** | Opens existing Railway-hosted stock tracker (external link) | Existing |

---

## Architecture

- **index.html** — Single shell with a sidebar nav and a `<main id="content">` container
- **app.js** — Listens for nav clicks, dynamically loads the correct module's `render()` function into `#content`
- **Each module** (plants.js, pets.js, profits.js) exports a `render()` function that returns HTML and an `init()` function that binds events
- **supabase.js** — Initializes the Supabase client; all DB reads/writes go through helper functions here
- **CSS files** — One per section so styles stay isolated and manageable

---

## How to Update (for Claude in future chats)

1. Shawn pushes code to GitHub
2. Shawn shares the repo link at the start of a new chat
3. Claude fetches the repo via `web_fetch` to see current state
4. Shawn tells Claude which feature/fix to work on
5. Claude outputs **only the specific file(s)** that changed, with the exact path
6. Shawn copies those files into the repo, commits, and pushes

**Never output all files at once unless asked.** Always reference file paths relative to the repo root.

---

## Tech Stack

- HTML / CSS / Vanilla JS (ES modules)
- Supabase (database + auth if needed later)
- Vercel (hosting)
- No build step, no bundler, no framework — plain files served statically

---

## Design Theme

Carries over the same theme from the previous Magic Garden Tracker build. Dark theme with garden/nature-inspired accents. Details TBD once Shawn confirms the look.

---

## Current Status

- [x] Project plan created
- [x] Folder structure defined
- [x] Initial scaffolding built (index.html, app.js, main.css, nav.css)
- [ ] Plant tracker module
- [ ] Pet tracker module
- [ ] Profit manager module
- [ ] Supabase integration
- [ ] Deploy to Vercel
- [ ] Connect Stock Tracker link
