# Git Cheat Sheet for Beginners

*For Khalid's Vergank repository: `C:\Linux\Vergank` → github.com/krmaryum/Vergank*

---

## 1. The big idea in 30 seconds

- **Git** is a program on your laptop that saves **snapshots** of your folder. Each snapshot is called a **commit**. You can always go back and see older snapshots.
- **GitHub** is a website that keeps an **online copy** of those snapshots, so they're backed up and you can share them.
- Your folder `C:\Linux\Vergank` is a **repository** (or "repo"), which just means a folder that Git is watching.
- The online copy is called the **remote**. Its usual nickname is **origin**.

Think of it like this:

| Real life | Git |
|---|---|
| Choose which papers go into an envelope | `git add` |
| Seal the envelope and write a label on it | `git commit -m "label"` |
| Post the envelope to the online copy | `git push` |
| Collect new mail from the online copy | `git pull` |

---

## 2. Before you start: open the right folder

Open **PowerShell** (or Git Bash) and go to your repository:

```
cd C:\Linux\Vergank
```

Git commands only work **inside** a repository folder. If you see
`fatal: not a git repository`, you are in the wrong folder, so run the `cd` line above.

---

## 3. The everyday routine (memorize this)

Each time you add or change notes:

```
cd C:\Linux\Vergank
git pull
git status
git add .
git commit -m "Add Wintel Day 07 notes"
git push
```

| Step | Command | What it does |
|---|---|---|
| 1 | `git pull` | Gets any changes from GitHub first, so you start up to date. |
| 2 | `git status` | Shows what changed. Red means not added yet, and green means ready to commit. |
| 3 | `git add .` | Adds **all** changes in this folder. The dot means "everything here". |
| 4 | `git commit -m "..."` | Saves a snapshot on your laptop with a short message. |
| 5 | `git push` | Uploads your new snapshot(s) to GitHub. |

> **Tip:** Write commit messages that describe the change, such as `Add Day 06 DHCP quiz`. Avoid vague ones like `update`.

---

## 4. The main commands, one by one

### `git status`: what has changed?

```
git status
```

- **"Untracked files"** are new files Git has never saved.
- **"Changes not staged for commit"** are files you changed but haven't added yet.
- **"Changes to be committed"** are files that are added and ready for a commit.
- **"nothing to commit, working tree clean"** means everything is already saved.

Run it often. It's always safe because it changes nothing.

### `git add`: choose what goes in the snapshot

```
git add .                       # everything in the current folder
git add Wintel                  # only the Wintel folder
git add Wintel\README.md        # only one file
```

### `git commit`: save the snapshot

```
git commit -m "Add Wintel Day 06 DHCP notes and quiz"
```

This saves **only on your laptop**. GitHub doesn't see it until you push.

### `git push`: send to GitHub

```
git push
```

After a push, refresh github.com/krmaryum/Vergank to see your files.
Quiz pages on GitHub Pages update about **1 minute** later.

### `git pull`: bring GitHub's changes down

```
git pull
```

Use it **before** you start working, especially if you edited something on the GitHub website or on another computer.

### `git log --oneline`: see your history

```
git log --oneline
```

Shows one line per snapshot, newest first, for example:

```
479a078 Add quiz day-05
1c2d3e4 Add Wintel day-05
```

The short code at the start (like `479a078`) is the commit's ID.
If the list is long and you see a `:` at the bottom, press **q** to quit.

### `git diff`: see exactly what changed

```
git diff                 # changes not yet added
git diff --staged        # changes added but not yet committed
```

Press **q** to exit if the output is long.

---

## 5. Getting the repository onto a new computer: `git clone`

You only do this **once per computer**. It downloads the whole repository and its history:

```
cd C:\Linux
git clone https://github.com/krmaryum/Vergank.git
cd Vergank
```

This creates the folder `C:\Linux\Vergank`. After that, use the everyday routine.
(If `C:\Linux\Vergank` already exists, clone somewhere else or rename the old folder first.)

---

## 6. Checking where GitHub is: `git remote`

```
git remote -v
```

You should see:

```
origin  https://github.com/krmaryum/Vergank.git (fetch)
origin  https://github.com/krmaryum/Vergank.git (push)
```

`origin` is just the nickname for the GitHub copy. If you see nothing, this folder isn't connected to GitHub.

To check which **branch** you're on:

```
git branch
```

The one with `*` is current. Your repository uses **main**.

---

## 7. One-time setup: tell Git who you are

Git puts your name and email on each commit. Set them once per computer:

```
git config --global user.name "Your Name"
git config --global user.email "the-email-on-your-GitHub-account"
```

Check them with:

```
git config --global --list
```

---

## 8. Common beginner errors and what to do

### ❌ `fatal: not a git repository`
**Meaning:** you're not inside the repository folder.
**Fix:** `cd C:\Linux\Vergank` and try again.

### ❌ `Author identity unknown` / `Please tell me who you are`
**Meaning:** Git doesn't know your name and email yet.
**Fix:** run the two `git config --global` lines in section 7, then run `git commit` again.

### ❌ `! [rejected] main -> main (fetch first)` / `Updates were rejected`
**Meaning:** GitHub has a snapshot your laptop doesn't have yet. For example, you edited a file on the GitHub website.
**Fix:** pull first, then push:

```
git pull
git push
```

If `git pull` opens a text editor asking for a merge message, just save and close it. In Vim (black screen): type `:wq` and press Enter.

### ❌ `CONFLICT (content): Merge conflict in <file>`
**Meaning:** the same lines changed on GitHub and on your laptop, so Git can't decide which to keep.
**Fix:**
1. Open the file named in the message. You'll see markers like this:
   ```
   <<<<<<< HEAD
   your version
   =======
   GitHub's version
   >>>>>>> ...
   ```
2. Keep the text you want and delete the marker lines (`<<<<<<<`, `=======`, `>>>>>>>`).
3. Save, then:
   ```
   git add <file>
   git commit -m "Fix merge conflict"
   git push
   ```

### ❌ `nothing to commit, working tree clean`
**Meaning:** not an error. Everything is already saved.
If you expected changes, check you saved the files and that they're inside `C:\Linux\Vergank`.

### ❌ `nothing added to commit but untracked files present`
**Meaning:** you forgot `git add`.
**Fix:** `git add .` then commit again.

### ❌ Push asks for a password, or says `Authentication failed`
**Meaning:** GitHub no longer accepts your normal account password from the command line.
**Fix:** let **Git Credential Manager** sign you in through the browser window that pops up. If no window appears, create a **Personal Access Token** on GitHub (Settings → Developer settings → Personal access tokens) and paste it as the password.

### ❌ `warning: LF will be replaced by CRLF`
**Meaning:** just a warning about Windows vs Linux line endings. Safe to ignore.

### ❌ I committed but GitHub doesn't show it
**Meaning:** you didn't push yet.
**Fix:** `git push`.

### ❌ I made a commit with the wrong message (not pushed yet)
**Fix:**

```
git commit --amend -m "Correct message"
```

Only do this **before** pushing.

---

## 9. Undo, safely

| I want to... | Command |
|---|---|
| Un-add a file (keep my changes) | `git restore --staged <file>` |
| Throw away my changes to a file (⚠️ can't be undone) | `git restore <file>` |
| See an old snapshot list | `git log --oneline` |

When unsure, run `git status` first. It usually tells you the exact command to use.

---

## 10. Quick reference card

| Command | Use it to... |
|---|---|
| `cd C:\Linux\Vergank` | go into your repository |
| `git status` | see what changed (always safe) |
| `git add .` | choose all changes for the snapshot |
| `git commit -m "msg"` | save a snapshot on your laptop |
| `git push` | upload snapshots to GitHub |
| `git pull` | download changes from GitHub |
| `git log --oneline` | see history |
| `git diff` | see exact line changes |
| `git clone <url>` | copy a repository to a new computer (once) |
| `git remote -v` | check where GitHub is |
| `git branch` | see which branch you're on |
| `git config --global user.name "..."` | set your name (once) |

**The routine:** `pull → status → add → commit → push`
