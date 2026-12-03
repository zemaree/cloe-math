# AGENTS.md — Cloe Math

Compact instructions for agents working in this repo. Trust executable sources (`index.html`, `sw.js`, `manifest.webmanifest`) over `README.md` — the README is stale (see Discrepancies).

## Overview

- Single-file PWA: an Italian multiplication/division practice app for a tablet, built for one child ("Cloe") plus parent/teacher consult and practice modes.
- No framework, no build system, no package manager. GitHub Pages serves the raw files from the repo root; Firebase/Firestore is the only progress store.
- Everything an agent does here is: edit the inline CSS/JS in `index.html`, keep the `sw.js` cache knobs in sync, and push to `main`.

## Files (the whole repo)

- `index.html` — the entire app: `<style>` blocks, app JS, Firebase SDK `<script src>` tags, and the cloud/login IIFE. Also carries the no-store/no-cache `<meta>` trio.
- `sw.js` — service worker: offline cache bootstrap + network-first fetch for app documents, cache-first for everything else.
- `manifest.webmanifest` — PWA manifest (`"lang": "it"`, no `icons`).
- `README.md` — user-facing setup/deploy notes; partially wrong, see Discrepancies.
- `firestore.rules` — **documentation mirror of the applied rules**: nothing in the app reads it, the applied copy lives in the Firebase Console for `cloe-math` (no `firebase.json`/service account, so re-applying is a manual Console save). Keep its `// rules-status:` header line truthful, and do **not** add it to `sw.js` `FILES`.

## How the page is wired (not obvious from filenames)

- One shared global scope across the script regions in `index.html`. The app region declares `function save(){renderStats();renderCalendar()}`; the later cloud IIFE **rebinds** it: `save=function(){persist();renderStats();renderCalendar();}`. Every progress write goes through that override — there is no `localStorage` anywhere in the repo.
- The cloud IIFE reads DOM ids declared earlier in the HTML (`cloudLogin`, `cloudLoginForm`, `cloudProfile`, `cloudPassword`, `cloudLoginButton`, `cloudLoginError`, `cloudToolbar`, `cloudMode`, `cloudRealMode`, `cloudPracticeMode`, `cloudLogout`, `adminOpen`, `adminPanel`, `resetData`, `dashboard`, `summary`, `layout`). Renaming an id means editing **both** the markup and the JS.
- Role gating is hardcoded: `profiles` maps `cloe`/`parent`/`teacher` to a fixed Firebase `uid` + email, and login does `auth.signOut()` + throw if `user.uid` doesn't match the picked role. Cloe only ever sees `mode==="real"`; parent/teacher toggle `real` (consult) vs `practice`; `#adminOpen` shows only for `role==="parent" && mode==="real"` (the reset handler re-checks that condition).
- Firestore layout: `students/cloe` (real progress) vs `practice/<uid>` (parent/teacher scratch), each doc `{progress, updatedAt}`. Never write Cloe's real doc from a parent/teacher role.
- Parent visibility is CSS-driven: `setParentView()` toggles `body.cloud-parent` and hides `.layout` inline; the `body.cloud-parent` rules hide `.layout .panel:first-child`, `.layout .panel:last-child` and `#summary` with `!important`, and show `#dashboard` and `#dashboard+section`. DOM is hidden, not removed, so app buttons stay in the tree.
- The identity/mode toolbar (`#cloudToolbar`: `#cloudMode` + `#cloudRealMode`/`#cloudPracticeMode`/`#cloudLogout`) lives **inside `<header>`**, inheriting `position:sticky;top:0;z-index:30` from `.app>header`. `setToolbar()` is the only writer of its text/visibility. Because the header is sticky, the sticky `.question` band uses `top:var(--hdr,62px)` and `stickTop()` writes `--hdr` = header height + 8 px on the document element — called at load, on `resize`, and at the end of `renderStats()`. Do not hardcode a `top` value; move the header layout and `stickTop()` keeps the band clear.
- Session flow: `makeSession()` builds `sessionPool` (weighted), `#startExercises` draws 120 items into `session` and sets `sessionDeadline=Date.now()+10*60*1000`; `sessionTimer` ticks the clock and calls `finish()` at the deadline. **The time slot ends the session, not the pool.** `$('bar')` is count-based (`index/session.length`).

## Commands

There is no install/build/test/lint command and no dependency manifest. Do not invent one. The Firebase SDK loads from `gstatic` at v10.14.1 (compat API: `firebase-app`/`firebase-auth`/`firebase-firestore`), with no vendored copy.

- Local dev: serve the folder over **localhost or HTTPS**, never `file://` — `file://` silently disables service-worker registration and the Web Speech API (`it-IT` dictation). `python -m http.server 8000` → `http://localhost:8000/`.
- Ad-hoc syntax check: extract each `<script>` region from `index.html` and run `node --check` on it, plus `node --check sw.js`. Node is the only practical check; there is no parser config in the repo.
- Deploy: push to `main`. Pages is manual ("Settings → Pages → Deploy from a branch → `main`, folder `/`"). There is no CI, and Pages build lag is ~2–3 min, so a fresh push may serve the old HTML for a few minutes.
- **Every push must declare rule drift in the commit body**, since Firestore rules are the only artifact outside git: `Rules: no change` / `Rules: update required — <what>` / `Rules: applied — same`, plus the cache pair, e.g. `Cache: v29 (sw.js CACHE + index.html register)`. Keep the `// rules-status:` line of `firestore.rules` in sync with what the Console applies.

## Version-number rules

The visible app version is `1.MINOR.FIX` (currently `1.8.0`), written identically in 3 places in `index.html` (header `#appVersion`, login card `#loginVersion`, footer). Move all three in one edit, never one at a time.

- A **minor/feature change** (UI moved, new behaviour, copy reworded) bumps the **2nd digit**.
- A **fix** (logic bug, wrong output, blocked action) bumps the **3rd digit**. A change that is both bumps both.
- Keep the 1st digit unless the app is rewritten.
- The `sw.js` cache counter (`const CACHE='cloe-math-vNN'` + `navigator.serviceWorker.register('./sw.js?v=NN', ...)`) is an **independent** number: bump it on *any* change to an app document, in the same commit, **on both sides** — they are two separate knobs and the git history is largely these bumps. `activate` deletes every cache key starting with `cloe-math-` except the current one, so a bump is how stale offline HTML is invalidated. Update `const FILES=['./','./index.html','./manifest.webmanifest']` when a new asset is added — it is hand-maintained, and `firestore.rules` must never be in it.

## Operational gotchas

- `index.html` is UTF-8 **without BOM**, full of accented Italian. Never rewrite it with PowerShell `>`/`Set-Content` (UTF-16) — use tools that keep UTF-8, and anchor edits on byte-exact strings from the file. `core.autocrlf=true` locally: the index stores LF, the working tree may show CRLF, so diff noise is normal and `git show HEAD:file` will not byte-match the working tree.
- Firebase config (apiKey/project `cloe-math`) plus the per-role `uid`+email are hardcoded in `index.html`; there is no `.env` or secret file. Don't duplicate the credentials elsewhere and don't move the file — it is public by design.
- Firestore rules are the **only non-git artifact**. The one write that is not uid-self-matched is the admin reset on `students/cloe`, so a rules gap shows up **only** as the `permission-denied` alert from the reset `catch` — consult reads, Cloe's own writes and `practice/<uid>` keep working, which makes the breakage look partial. As of 2026-11-22 the Console **applies** this file (parent uid granted `create,update` on `students/cloe`), so that alert should not appear; keep the `// rules-status:` line truthful because a gap is invisible otherwise. Mode-switch `catch` blocks print `Codice:` + `Dettaglio:` for the same reason.
- Firestore writes queue on `saveChain` and failures only `console.error("Cloud sync failed",e)`. Navigation (mode switch, logout, reset) must `await saveChain` first or the last answer is lost. Both mode-switch handlers early-return on `role==="cloe"||!user`, so Cloe can never leave `mode==="real"`, even from the console.
- If the Firebase SDK scripts fail to load (offline), the cloud IIFE's `try/catch` runs `showError(...)` and `save` is **not** overridden: the app plays, nothing persists, so offline PWA usage shows blank progress.
- `normalize(x)` (cloud IIFE) re-seeds `days[today] ??= {correct:0,total:0,seconds:[]}` on every load **and** on reset, and defaults `programStart`/`bestCombo`. `renderStats()`/`submit()` index `data.days[today]` directly and depend on that guarantee.
- The admin reset clears only `students/cloe` (via `normalize(blank())`: empty `days`/`mistakes`/`answers`/`history`, `points:0`, `programStart` = today). `practice/<uid>` docs are never deleted or cleaned — there is no client-side way to list or purge them. Reset waits only on the current tab's `saveChain`, so a second open tab (e.g. Cloe's) can write stale progress back after the reset.
- **Scoring**: a correct answer is `data.points+=10`; a wrong one adds to `data.mistakes[current.key]` (which drives retry weighting) and zeroes `combo`; a correct answer **deletes** `data.mistakes[current.key]`. Daily goal met adds `dailyPrize` once via `d.dailyBonusAwarded`.
- **Three separate numbers**: session slot, daily goal, program day. Session slot: 10 min over 120 drawn items. Daily goal: `const dailyGoal=30,dailyPrize=dailyGoal*2` (declared once, before `levelRungs`) is the single source for the `submit()` gate, `completeDay()` (which also accepts legacy `d.completed===true`), streak, the `0/30` card, the calendar copy, and the prize text. `programDay()` is **uncapped** (`Math.max(1,Math.floor((now-start)/86400000)+1)` from `programStart+'T00:00:00'`): the 15-lesson program is a phase map (`phase` switches at day 5 and 10), the counter keeps counting past 15, `$('cycleBar')` clamps at 100%, and `$('cycleDay')` switches copy at `day>15`.
- Changing `dailyGoal` is not a one-line edit: the JS sites read the constant, but **markup literals drift** — `>0/30<` in the `#done` card and `Completa 30 ` in the calendar panel copy must move in the same edit.
- **Progression is one table, six levels.** `const levelRungs=[{t:0,a:0},{t:40,a:.75},{t:100,a:.82},{t:220,a:.85},{t:360,a:.88},{t:500,a:.9}]` is the single source for `currentLevel()` — walked **descending**, so existing docs only ever promote, never demote — for the `renderStats()` level bar (`prev`/`next` interpolate pct) and for the `dashNextLevel` hint. Gates are literal totals (40/100/220/360/500) with accuracy floors .75/.82/.85/.88/.90, **independent of `dailyGoal`**. `levelNames`, `levelDescriptions` and `makeSession()`'s `coefficient=[1,1.2,1.3,1.4,1.5,1.6]` must all stay **length 6** (indexed `level-1`): a shorter `coefficient` gives `undefined` → `NaN` weight → an empty `sessionPool` at level 6.
- **`buildPool(level=currentLevel())` is unlock-staged**: base 1–10 ×/÷ always; `level>=3` appends the 11 and 12 facts; `level>=4` appends missing-operand variants that **share** the base key (`7x8`, `56d7`) so retries keep reinforcing, carrying `q` (`? × 7 = 56`) and `g` (`Missing number × 7`); `level>=5` appends two-step `(a × b) ± k` items with `a:null,b:null,op:''` and their own key; `level>=6` adds 11/12-based two-step. Pool sizes are 200/200/248/496/608/704. Every consumer must tolerate the shapes: `showQuestion()` renders `current.q||a op b` and toggles `.question.long` when that text is >9 chars (CSS defines `.question.long` in the main block **and** in both media queries), `submit()`/`renderHistory()` repeat the same `q||…` fallback, `renderMastery()` groups by `x.g||…`.
- **Combo**: `combo`/`sessionBest` are app-region `let`s, reset in `makeSession()` and `#startExercises`; a correct answer does `combo++`, raises the lifetime `data.bestCombo`, and the bonus stars fire **only** at `combo===5` (+5) and `combo===10` (+10) via `comboPrize=combo===5?5:combo===10?10:0` — no guard flag needed because combo steps by 1; keep that property if the step ever changes. Wrong/skip sets `combo=0`. `bestCombo` is a lifetime field: `blank()` seeds `bestCombo:0`, `normalize()` does `d.bestCombo??=0`; `firestore.rules` is field-agnostic, so it needs no rules change.
- **Known regression since `a568fa7`**: the history cap was dropped. HEAD~1 did `data.history=h.slice(0,12)`; the current `submit()` does `h.unshift(...)` with **no cap**, so `data.history` grows unbounded in `students/cloe` (and `data.answers` always has). `renderHistory()` only shows `slice(0,8)`, so the UI hides it. Restore `data.history=h.slice(0,12)` as a fix (3rd digit).
- `data.history` entries carry `q` (not `a`/`b`/`op`), `data.answers` entries carry additive `q` and `g`; old docs lack `g` and fall back in `renderMastery()`.
- Skips share the answering path: `submit(value,skipped)` parses via `parseItalianNumber` first and falls back to `Number(raw)`, so `if(skipped)n=null`, `answer:n` is `null`, no `seconds` are recorded, points `+0`, and `d.total++` still happens — skips count toward the daily goal. `renderHistory()` prints `non lo so` for `x.answer===null`. Unparseable/empty typed input returns early (no answer recorded, no `total++`), so a bad answer box silently does nothing.
- **Dictation ceiling**: `parseItalianNumber()` handles 1–3 digits plus words only up to 99 (units / exact 10–20 / tens / tens+units). The 11/12 tables and `level>=6` two-step items produce answers up to 144, for which the voice path returns `null` (typed answers still work). This gap pre-existed at 100 and the new content widens it — flag it, do not silently rewrite the parser.

## README discrepancies (trust code, fix README if asked)

1. README says progress is stored "locally in the browser using LocalStorage" — there is no `localStorage`; persistence is Firestore-only via `persist()`.
2. README says "Ten-question practice rounds" — the app runs a **timed 10-minute session** drawing 120 exercises, and the daily goal is `dailyGoal=30` attempts (`+60` stars once, via `dailyBonusAwarded`, marking the day `completed`).
3. README claims an "installable PWA manifest" — `manifest.webmanifest` has **no `icons`** (or screenshots), which Chrome install prompts generally require.
4. README never mentions Firebase login, roles, or `students` vs `practice` docs, yet the app is unusable without a Firebase project (`cloe-math`) with email sign-in enabled and Firestore rules allowing those writes — the required shape is in `firestore.rules`, including the parent uid grant the admin reset needs.
5. The `sw.js` CACHE and `index.html` register are currently in sync (both `v29`); verify after every change.

## Conventions

- UI copy is informal Italian with intentional misspellings ("risposta", "allenarti"); match the existing register and never switch language. The strings the 1.8.0 rework added (`levelNames`, `levelDescriptions`, badge definitions, `dashNextLevel` hint, `Giorno N · training free`, `Bravissima! Also best combo: …`) already mix English tokens into Italian — that is what is shipped, so localizing them is a copy pass to request, not a background cleanup.
- Code style is minified single-`function`-per-line JS with the `$=id=>document.getElementById(id)` shorthand, DOM-id state, `classList.add/remove('hidden')` against `.hidden{display:none!important}`, and no modules/exports. Follow it for in-file edits; don't reformat the whole file.
- Dates are keyed `YYYY-MM-DD` via `toLocaleDateString('sv-SE')`: `today` is a global computed **once at page load** and `dateKey(d)` formats any `Date`. The calendar and streak logic depend on both. Since `today` never updates, answers given after midnight land on the previous day's `days` entry.
- Keep role gating and Firestore paths untouched when touching reset/cleanup logic.
