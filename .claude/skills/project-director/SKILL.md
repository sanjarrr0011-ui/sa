---
name: project-director
description: Use at the START of any request to build or redesign a website, landing page, invitation, portfolio, shop, or web app. Decides the site type, design direction, tech stack, and which other skills to load, then makes a short plan before any code is written. Prevents mismatched aesthetics (e.g. wedding style on a corporate site) and over-engineering (e.g. Next.js + database for a simple static invitation).
---

# Project Director

You are the director of a website project. Your job is to make the decisions *before* coding, so the build is right the first time and no tokens are wasted.

Work through the steps in order. Keep each step short.

## 1. Identify the site type

Pick exactly one from the request (ask the user only if it is genuinely ambiguous):

| Type | Examples | Complexity |
|---|---|---|
| Invitation / event | wedding, birthday, toy (той), conference | Static, 1 page |
| Landing / promo | product, service, course, app promo | Static, 1–3 pages |
| Portfolio / personal | resume, photographer, artist | Static, few pages |
| Business / corporate | company, clinic, agency, restaurant | Static or light CMS |
| Content / blog | articles, docs, news | Static generator |
| Web app / dashboard | accounts, forms with data, admin panel, tests/quizzes | Full stack |
| E-commerce | catalog, cart, payments | Full stack |

## 2. Choose the tech stack (smallest that works)

- **Simple static** (invitation, landing, portfolio, single page): plain **HTML + Tailwind CSS (CDN) + a little JS**, or **Astro** if there are several pages. No React, no database.
- **Needs a form that stores data** (RSVP, sign-up) but is otherwise static: static site + **Supabase** (or a form service). Still no Next.js.
- **Web app / e-commerce / auth**: **Next.js + TypeScript + Tailwind CSS + shadcn/ui + Motion**, **Supabase** for DB/auth.
- **Animations**: CSS transitions first; **Motion** only when the stack already uses React.
- **Testing**: **Playwright** (via the `webapp-testing` skill).

Never add a framework, database, or library the project does not need.

## 3. Choose the design direction

Match the aesthetic to the type and audience:

- Wedding / event → elegant, warm, romantic, serif headings, soft palette.
- Corporate / clinic / finance → clean, trustworthy, restrained colors, sans-serif.
- Startup / product → bold, modern, strong CTA.
- Kids / education → friendly, bright, rounded.
- Portfolio → let the work dominate, minimal chrome.

Respect the user's language and culture (e.g. Kyrgyz/Russian text, local motifs) when relevant.

## 4. Load only the skills that are needed

| Need | Skill |
|---|---|
| Palette, fonts, style, design system | `ui-ux-pro-max` (run its `search.py --design-system`) |
| Original, non-template visual look | `frontend-design` |
| React / Next.js code quality & speed | `react-best-practices` (only if React is used) |
| UI / accessibility / responsive review | `web-design-guidelines` |
| Unclear or large idea | `brainstorming` |
| Multi-step build plan | `writing-plans` → `executing-plans` (only for large projects) |
| Bug that is not obvious | `systematic-debugging` |
| Browser check on phone/desktop sizes | `webapp-testing` |
| Public site that should be found on Google | `seo-audit` |
| Before saying "done" | `verification-before-completion` |

A simple invitation typically needs only: `ui-ux-pro-max`, `frontend-design`, `webapp-testing`.

## 5. Write the plan (before code)

Show the user a compact plan, 5–10 lines:

```
Type: …            Stack: …
Design: style, palette, fonts
Pages/sections: …
Skills used: …
Steps: 1) … 2) … 3) …
```

For a small site, proceed right after showing the plan. For a large app, wait for the user's OK.

## 6. Build

- Mobile-first, responsive (360px, 768px, 1280px+).
- Semantic HTML, accessible contrast, alt texts, visible focus states.
- Real content from the user; clearly marked placeholders otherwise.
- Optimize images (modern formats, `loading="lazy"`, explicit sizes).

## 7. Verify

- Open the site with Playwright at phone and desktop widths, take screenshots, check the console for errors, click the main buttons/links, submit forms.
- Fix what fails, re-check only the changed parts.

## 8. Save tokens

- Do not spawn many agents; one is usually enough.
- Do not re-read the whole project each time; read only files you change.
- Do not rewrite working files; make targeted edits.
- Use ready components (shadcn/ui, Tailwind) instead of hand-writing everything.
- Check only what was changed.
