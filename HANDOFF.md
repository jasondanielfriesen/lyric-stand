# Lyric Stand (formerly Setlist) PWA: handoff for a new chat

Paste or upload this together with the four project files (`index.html`, `sw.js`, `manifest.json`, `CHANGELOG.md`) taken from the GitHub repo. Current build: **v18**.

## What it is
- Offline-first lyrics / chord-chart reader for **iPad (iPad mini 6)**, installed to the home screen as a PWA. Built for Jason, who plays and leads music and wanted features that other lyrics apps put behind subscriptions.
- Hosted on **GitHub Pages** (public repo `setlist`, files in the repo root). Jason edits the repo through GitHub's web upload (**Add file → Upload files**); he is not a command-line user, so give click-by-click steps.
- Songs, setlists, tags and annotations live only on the device (IndexedDB). Original PDFs stay in Files / Drive / Nextcloud.

## Delivery workflow (how Jason likes updates)
- Deliver changed files as `index.html`, `sw.js` and `CHANGELOG.md` (plus `manifest.json` only if it changes). Always syntax-check the JS before presenting.
- **Every release:** bump the cache name in `sw.js` (`setlist-vNN`), the "Version NN" label in the settings menu in `index.html`, and add a section at the top of `CHANGELOG.md`. If Jason says the previous version was not uploaded yet, keep the same number and fold the changes into that version's changelog entry.
- When he says "tell me first and wait for confirmation", only describe the plan and do not change files.
- Updates reach the iPad via the service worker (cache fresh on install, stale-while-revalidate afterwards). After uploading he may need to open the app twice.

## Architecture (single file: `index.html`, plus `sw.js`, `manifest.json`)
- **Storage:** IndexedDB database `setlist` (v2) with stores `songs` (`{id,title,artist,tags[],data:ArrayBuffer}` for PDFs or `{…,text,mono?}` for typed songs), `pls` (setlists: `{id,name,songs:[ids]}`), `ann` (annotations per song: `{id,s:[strokes],n:[notes]}`). `localStorage` holds settings: `theme`, `th`, `font`, `fs`, `ui`, `inv`, and `xtags` (user-created tags).
- **PDF rendering:** pdf.js 3.11.174 from cdnjs; every page drawn to a canvas stacked in one scrolling sheet. `build()` renders a song into a detached element; `pre` caches the current song plus its neighbours (songs over 4 pages are not pre-rendered).
- **Song view:** `#reader` overlay; finger-tracking swipe between songs (`dragStart/dragMove/dragEnd`); tap shows the back and ⋯ buttons; annotation overlay is an SVG with pen, highlighter, text, eraser, undo and a Scroll mode; Convert to editable text uses pdf.js text extraction (`pdfText`).
- **Menus:** one popover system (`pop`, `menu`, `askPop`, `tagMenu`, `plMenu`) used for all dropdowns, including inline name entry. The bottom sheet `#sheet` is used only for the "Add songs" picker. Native `prompt` remains only for annotation text notes; `confirm` is used for deletes.
- **Lists:** Songs list has a pinned top block (`.top`), search, a Sort menu (name with natural number ordering, or date added, ascending or descending; saved in `localStorage.sort`), multi-select tag filter (all selected tags must match), Select mode with bottom action bar, and swipe-left row actions (+ Setlist, + Tags, Delete). Setlist view has drag-to-reorder (≡ handle), Add songs pop-up, Share (titles only, JSON) and Import.
- **Theming:** CSS variables `--bg --fg --mut --card --acc --btn --btnfg --on --onfg` plus skin variables `--grp --line --tint --glass`, selected by `data-t` (light/dark) and `data-skin` (paper / graphite / forest) on `<html>`. Skins give grouped rounded rows, frosted header, menus and buttons, quiet text buttons, and `#hashtag` tags. Fonts: System, Inter, Atkinson Hyperlegible, Literata, Lexend. Interface size uses CSS `zoom` on `#main`.

## Naming
User-facing text says **Setlists** (not Playlists). The share/import file marker is `setlist:1`.

## Open items and decisions waiting
- Tags are now automatic: a tag exists only while a song uses it, and there is no "+ New tag…" in the top Tags dropdown (it remains in the Add tags menus and the Edit song tag field). A "Manage tags" screen (rename / merge) is a possible later addition.
- Jason's message "Side-swiping a song in song view (not in setlist view)…" was cut off; ask what he wanted there.
- ChordPro added in v18 (`choHtml`, `choInfo`; songs store `cho`, `tr`, `capo`). Repo and database names remain `setlist`.
- **Shelved:** full-library Export / Import backup file; saved zoom level per song (needs in-app pinch handling); sync PDFs from Google Drive / Nextcloud; home-screen icon; sharing annotations.

## Known limitations
- Annotations on typed songs shift if text size or font changes.
- Songs over 4 pages are not pre-rendered, so swiping toward them can show a blank page briefly.
- A new font downloads the first time it is selected.

See `CHANGELOG.md` for the full v1 to v17 history.
