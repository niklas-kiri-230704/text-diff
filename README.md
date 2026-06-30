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

Runs as the `diff` PM2 app on port 2120 and appears as a tile on the landing
hub. Reachable behind the gateway at `/diff/`. `server.js` simply serves
`index.html` — there is nothing to configure.

## Run locally

```sh
node server.js
```

Then visit http://localhost:2120

## Deploy to GitHub Pages

Pure static, no build step. Put `index.html` at a repo root, push, then
Settings → Pages → Deploy from a branch → `main` / root. Live at
`https://<user>.github.io/<repo>/`.
