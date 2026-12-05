# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

The full, maintained agent notes live in `AGENTS.md` and are imported below — keep facts there, not here, so the two files never drift. This file only adds a quick-start checklist.

@AGENTS.md

## Quick start (verified commands)

There is no build, lint, or test suite. The whole app is `index.html` (inline CSS/JS, two inline `<script>` regions: app + cloud/login IIFE) plus `sw.js` and `manifest.webmanifest`, served raw by GitHub Pages from `main`.

Run locally (never `file://` — it disables the service worker and Italian dictation):

```bash
python -m http.server 8000
```

Syntax-check every inline script and the service worker (the only automated check available):

```bash
mkdir -p /tmp/cloe-check && node -e 'const fs=require("fs"),h=fs.readFileSync("index.html","utf8");let i=0;for(const m of h.matchAll(/<script(?![^>]*\bsrc=)[^>]*>([\s\S]*?)<\/script>/g))fs.writeFileSync(process.argv[1]+"/s"+(i++)+".js",m[1])' /tmp/cloe-check && for f in /tmp/cloe-check/s*.js sw.js; do node --check "$f" && echo "ok $f"; done
```

## Checklist for any change to `index.html` / `sw.js` / `manifest.webmanifest`

1. Bump the cache pair together: `const CACHE='cloe-math-vNN'` in `sw.js` **and** `register('./sw.js?v=NN')` in `index.html`.
2. Bump the visible version `1.MINOR.FIX` in all three places in `index.html` (`#appVersion`, `#loginVersion`, footer): minor for features/copy, fix for bugs.
3. New UI copy is informal Italian; keep the minified one-function-per-line style and the `$=id=>…` shorthand.
4. Keep UTF-8 without BOM.
5. Commit body declares `Rules: …` and `Cache: vNN (…)` lines; update the `// rules-status:` header in `firestore.rules` if the Console rules change.
