# Windows Boot Process Flashcards

Study cards for Wintel Day 03, Part B: 16 questions on POST, BIOS/UEFI, Boot Manager, BCD, winload, the kernel, and sign-in.

Everything is in one file, `index.html`. You don't need to install or build anything.

## Use it

- **On any computer:** double-click `index.html` to open it in a browser. It works offline, but it falls back to system fonts.
- **Online:** https://YOUR-USERNAME.github.io/REPO-NAME/ (once GitHub Pages is on, see below)

**Flashcards mode:** tap a card to flip it, then mark it **Got it** or **Missed it**. **Study missed** goes through only the cards you got wrong.
**Quiz mode:** multiple choice with a score at the end.

Keyboard: Space or Enter flips · ← → move · K = got it · M = missed.

Progress is saved in each browser separately, so it doesn't sync between machines.

## Put it on GitHub Pages

1. Create a new repo on GitHub, for example `windows-boot-flashcards`.
2. Upload `index.html` and this `README.md` (**Add file → Upload files → Commit**).
3. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, **Branch: main**, **Folder: / (root)**, then click **Save**.
4. After a minute or two, the site is live at `https://YOUR-USERNAME.github.io/windows-boot-flashcards/`.

Or use the command line:

```bash
git init
git add index.html README.md
git commit -m "Add Windows boot flashcards"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/windows-boot-flashcards.git
git push -u origin main
```

Then turn on Pages as in step 3.

## Add or edit cards

Open `index.html` and find the `CARDS` list near the top of the `<script>`. Each card looks like this:

```js
{q:"Question?", a:"Short answer", ex:"Why it's right", wrong:["Wrong 1","Wrong 2","Wrong 3"]},
```

Wrap file names in backticks, like `` `winload.exe` ``, to show them in monospace. In a file path, write each backslash twice: `C:\\Windows`.

To make a deck for another topic, copy the file (for example to `day04.html`) and replace the cards.
