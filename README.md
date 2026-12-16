# マサガチャ (original style) v2

## What changed from v1
- Built-in questions: 39 → 90. Added the reviewed questions in can, Do you ~?, Why, Did you～？, favorite and 最上級, plus a new gacha "Are you a〜" (11 questions).
- Japanese translation removed: the hidden `jp` field, the "意味" line on the result card, and the word 意味 from the hint buttons.
- Students' iPads switch to the new questions automatically on next launch (their old data is kept as a backup in the browser), and pull counts carry over for questions that already existed.

Upload everything in this folder (except `source/` if you like) to the root of the GitHub Pages repo.

| File | What it is |
|---|---|
| `index.html` | The app. Tailwind CSS is pre-built inside it, so it no longer downloads and compiles Tailwind on every launch. |
| `apple-touch-icon.png` | Home-screen icon (icon 11, Chalkboard, 180 px). |
| `icon-192.png`, `icon-512.png`, `manifest.webmanifest` | Home-screen name マサガチャ and icons for other browsers. |
| `source/index-editable.html` | The same app, still using the Tailwind CDN. Edit this one if you add new Tailwind classes, then rebuild (below) or just upload it as `index.html` (works the same, only slower to load). |

Rebuild after editing: `cd source && npx tailwindcss@3.4 -c tailwind.config.js -i <(printf '@tailwind base;@tailwind components;@tailwind utilities;') --minify`, then paste the output in place of the `<script src="https://cdn.tailwindcss.com"></script>` line, inside `<style id="tailwind-compiled">…</style>`.

Students: open the site in Safari, Share, Add to Home Screen. The name defaults to マサガチャ. If an iPad already had the old icon, delete it and add it again.
