# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**THE ROOM** is a Telegram Mini App — a single-page web application embedded inside Telegram. It is a Russian-language dating/relationship club service. The entire application lives in one file: `index.html`.

There is no build system, no package manager, no test framework, and no CI/CD. Development means editing `index.html` directly.

## Running Locally

Serve the file over HTTP (required for the Telegram WebApp SDK to behave correctly):

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

The app runs fine in a regular browser outside Telegram — the Telegram SDK is loaded from `https://telegram.org/js/telegram-web-app.js` and the code guards every SDK call with `if(tg)` checks. Haptic feedback and `initData` will be no-ops outside Telegram, everything else works.

## Architecture

The entire app is a single `index.html` with three sections:

1. **CSS** (lines 10–153) — CSS variables (`--gold`, `--bg`, `--cream`, etc.), component styles (`.btn`, `.tile`, `.event`, `.opt`), quiz styles, nav styles, and a `@media` breakpoint for small screens (≤360px, e.g. iPhone SE).

2. **HTML** (lines 155–158) — Two elements only: `<div id="screen">` (scrollable content area) and `<nav id="nav">` (fixed bottom navigation).

3. **JavaScript** (lines 160–528) — All application logic. No frameworks.

### JS Architecture

**State** (six module-level variables):
- `active` — current tab id (`'home'|'test'|'date'|'events'|'profile'`)
- `userGender` — `'f'` or `'m'`, set during onboarding
- `userArch` — quiz result letter: `'A'|'B'|'C'|'D'`
- `onboarded` — boolean, gates whether onboarding screen shows
- `step` — current quiz question index (`-1` = intro, 0–6 = questions)
- `scores` — `{A:0, B:0, C:0, D:0}` tally during quiz

**Router**: `route()` calls `renderNav()` then dispatches to one of five page functions based on `active`. `go(tab)` sets `active` and calls `route()`.

**Pages**: `home()`, `datePage()`, `eventsPage()`, `profilePage()`, `quizIntro()` — each sets `screen.innerHTML` with a `.fade`-wrapped HTML string.

**Quiz flow**: `quizIntro()` → `quizNext()` → `quizRender()` (repeat 7×) → `quizResult()`. Questions and results are gender-branched via `getQuestions()` / `getResults()`.

**Archetype system**: Four archetypes keyed by letter:
- `A` = Королева/Король (Ruler)
- `B` = Любовница/Любовник (Lover/Muse)
- `C` = Хранительница/Хозяин (Caregiver/Protector)
- `D` = Искательница/Мудрец (Seeker/Sage)

Each quiz option carries an `a` field with the letter; `quizResult()` picks the letter with the highest `scores` count.

**Telegram integration**:
- `tg` = `window.Telegram.WebApp` (or `null` outside Telegram)
- `haptic(type)` — wraps `tg.HapticFeedback` calls, silently no-ops if unavailable
- `saveToBackend(payload)` — POSTs `{initData, ...payload}` to `API_URL + '/api/save'`, falls back to `tg.sendData()` if no API_URL
- `contactSemya()` — opens `t.me/dimentorblack` with the keyword "Семья" via `tg.openTelegramLink` or `window.open`

**Onboarding**: On first load (`!onboarded`), `onboarding()` hides the nav and shows a gender-selection screen. `setGender(g)` saves `userGender`, calls `saveToBackend({gender})`, shows nav, and routes to home.

## Backend Integration

`API_URL` is hardcoded as an empty string (line 189), disabling HTTP persistence. To enable it, set `API_URL` to the bot's base URL (e.g. `'https://yourdomain.ru'`). The backend endpoint expected is `POST /api/save` accepting JSON `{initData, gender?, archetype?}`.

## Key Conventions

- All text is in Russian.
- The design uses two font families: `Cormorant Garamond` (serif, for headings and archetype names) and `Jost` (sans-serif, for body and UI).
- All page content is rendered via `innerHTML` assignment — there is no virtual DOM or templating library. SVG icons are inline strings in the `icons` object.
- Safe-area insets (`env(safe-area-inset-top/bottom)`) are applied throughout for iOS notch/home-bar compatibility.
- The `.fade` CSS animation class must wrap every page's root element for the entrance transition to work.
