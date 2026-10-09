# 🔀 Text / JSON Diff

A side-by-side text and JSON diff viewer that runs entirely in the browser.

- LCS line diff implemented as **pure inline JS — no libraries, no CDN**
- Side-by-side view with line numbers, green additions (`--good`) and red deletions (`--danger`), unchanged lines dimmed
- Word-level intra-line highlighting on changed line pairs
- Summary of additions / deletions
- **JSON normalize mode**: pretty-prints both sides with recursively sorted keys, so semantically-equal JSON (different formatting or key order) diffs as equal; clear parse-error messages for invalid JSON
- Options: ignore leading/trailing whitespace, ignore case
- Swap sides / Clear, live debounced compare
- Large-input guard: falls back to a simple diff and warns above a line threshold so the tab never hangs
- Both texts + all options persisted to localStorage and restored on reload; all text HTML-escaped before rendering

## In the homelab

Served on port 2120 by the shared `statics` process — not as a PM2 app of its
own. Seventeen single-file apps each having their own Node process cost ~33MB apiece, which is what got Termux OOM-killed on the phone; one process now serves them all. Appears as a tile on the landing hub and is reachable behind the
gateway at `/diff/`. Nothing to configure.

`server.js` here is still what runs the app standalone (`npm start`) and on GitHub Pages; it is simply not what serves it on the phone.

## Run locally

```sh
node server.js
```

Then visit http://localhost:2120

## Deploy to GitHub Pages

Pure static, no build step. Put `index.html` at a repo root, push, then
Settings → Pages → Deploy from a branch → `main` / root. Live at
`https://<user>.github.io/<repo>/`.
