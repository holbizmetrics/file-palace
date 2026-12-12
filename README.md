# File Palace

Walk through your files. Folders are hallways, files hang on the walls: pictures as paintings, PDFs as posters, code on old terminals, sounds from speakers you walk past.

Open the page, press **Enter the demo palace**, or open a folder of your own. Everything runs in your browser; nothing is uploaded.

## What's inside

- Dust and cobwebs on old files, a glow on new ones; the floor wears where you walk
- **Find** draws a gold thread to any file, door by door
- The `.git` folder opens into a corridor of time; **Replay history** sends ghosts of the authors to what they changed, and it warns about secret files that are deleted but still in history
- Step inside a landscape photo; mix the music room with your feet; glowing cables between code files that import each other
- A holographic map table of the whole palace; duplicates hang in silver frames; big folders get tall ceilings
- **Rec** films your walk, with private recording that blurs names and contents
- Every hall dresses for what it holds: a gallery for photos, a computer lab for code, a recording studio for music, a library for documents, a vault for archives, an observatory for research
- **Map**: a living miniature of the whole palace; tap a hallway to open its branches or go there, with your position, your recent trail and the gold thread's route
- **Time slider** (Menu): see a hall as it was on an earlier date; in the git corridor, scrub through commits
- Labelled cables: imports, identical files, versions of the same document, and broken imports as sparking stubs
- **Your study**: pin any file there (nothing on disk moves), plus a shelf of what you open most
- A door by the entrance you may not have noticed
- Documents read properly: Markdown tables, maths (KaTeX), footnotes and highlighted code, with a Formatted / Raw switch; links to other files open them, and inside the git time corridor they stay in the same commit
- **Read aloud**: the browser's own speech reads a document to you, paragraph by paragraph, saying formulas in words

## Controls

Phone: left stick to walk (push it all the way to run), drag to look, tap things. Desktop: WASD or arrows, drag to look, Shift to run, click things.

## Running it

It is one `index.html` plus `vendor/` (three.js and pdf.js, bundled so no CDN is needed). Any static host works, including GitHub Pages. Opening a whole folder needs a desktop browser or Chrome on Android; iPhone can pick single files.

Bundled libraries: [three.js](https://threejs.org) (MIT, `vendor/LICENSE-three.txt`) and [pdf.js](https://mozilla.github.io/pdf.js/) (Apache-2.0, `vendor/LICENSE-pdfjs.txt`).

Made by Holger Morlok with Claude.
