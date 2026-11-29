# Wintel Lab

**Language:** English | [Roman Urdu](README.roman-urdu.md)

Beginner-friendly, step-by-step study notes from my **Wintel (Windows on Intel) class lab**: installing Windows Server as virtual machines in **VMware Workstation Pro**, then learning everyday server administration (users, disks, permissions, DNS and more).

Everything is written in **English and Roman Urdu**.

## What's inside

### 1. Install guides (one folder per Windows Server version)

Each install bundle has a full guide with a screenshot for every step, a troubleshooting log of real problems I hit, 25 interview questions, and a practice quiz.

| Version | Status | Install guide | Troubleshooting | Interview Q&A | Quiz |
|---------|--------|---------------|-----------------|---------------|------|
| **Windows Server 2019** | ✅ Done | [English](WS2019/README.md) · [Roman Urdu](WS2019/README.roman-urdu.md) | [English](WS2019/TROUBLESHOOTING.md) · [Roman Urdu](WS2019/TROUBLESHOOTING.roman-urdu.md) | [English](WS2019/INTERVIEW-QA.md) · [Roman Urdu](WS2019/INTERVIEW-QA.roman-urdu.md) | [quiz.html](WS2019/quiz.html) |
| **Windows Server 2022** | ✅ Done | [English](WS2022/README.md) · [Roman Urdu](WS2022/README.roman-urdu.md) | [English](WS2022/TROUBLESHOOTING.md) · [Roman Urdu](WS2022/TROUBLESHOOTING.roman-urdu.md) | [English](WS2022/INTERVIEW-QA.md) · [Roman Urdu](WS2022/INTERVIEW-QA.roman-urdu.md) | [quiz.html](WS2022/quiz.html) |
| **Windows Server 2025** | 🚧 In progress | [Issues log](WS2025/issues-log.md) | | | |

Extra notes for 2025: **Microsoft file systems (FAT, NTFS, ReFS)** — [English PDF](WS2025/docs/microsoft-file-system-notes.pdf) · [Roman Urdu PDF](WS2025/docs/microsoft-file-system-notes.roman-urdu.pdf)

### 2. Daily class notes

Full notes for each class day, with flashcards and a quiz. Each day folder has its own README with all the links.

| Day | Date | Topic | Notes | Flashcards + Quiz | Video |
|-----|------|-------|-------|-------------------|-------|
| [Day 4](day-04/) | Nov 28, 2026 | Basic server admin: snapshots, workgroup vs domain, local users, networking the 3 servers, new disk volume, NTFS permissions, groups, shared folders | [English](day-04/English/Wintel-day-04-11-28-26.md) · [Roman Urdu](day-04/Roman-Urdu/Wintel-day-04-11-28-26-ur.md) | [Quiz](day-04/Wintel_Day04_Flashcards_and_Quiz.html) | [YouTube](https://youtu.be/-rVDVVBGieU) |
| [Day 5](day-05/) | Nov 29, 2026 | DNS: history, zones, records, primary / secondary / stub servers, nslookup, DNSSEC | [English](day-05/English/Wintel-day-05-11-29-26.md) · [Roman Urdu](day-05/Roman-Urdu/Wintel-day-05-11-29-26-ur.md) | [Quiz](day-05/Wintel_Day05_Flashcards_and_Quiz.html) | — |

## How to use this repo

1. **New to virtual machines?** Start with **[Windows Server 2019](WS2019/README.md)**. It explains every term from the beginning. Then do **[Windows Server 2022](WS2022/README.md)**, which shows what changes.
2. **Then follow the class days in order** (Day 4, Day 5, ...). Each day builds on the servers you installed.
3. **Read on GitHub:** click any `.md` file and GitHub shows it as a formatted page with pictures.
4. **Prefer Word or PDF?** Every guide also has a `.docx` and `.pdf` copy in the same folder. Click the file, then the **Download** button.
5. **Flashcards (`.csv`)** can be imported into Anki or Quizlet, or opened in Excel.

### About the quizzes (`.html` files)

GitHub only shows the *code* of an `.html` file; it does not run it. Two ways to use a quiz:

- **Download it:** open the `.html` file on GitHub, click **Download raw file**, then double-click it on your computer. It opens in your browser and works offline.
- **Turn on GitHub Pages (optional):** in the repo go to **Settings → Pages**, set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, and click **Save**. After a minute the quizzes open directly at
  `https://<your-username>.github.io/<repo-name>/day-04/Wintel_Day04_Flashcards_and_Quiz.html`

## Lab environment

- Host: Windows 10 Pro, Intel i5-4430 (4 cores), 16 GB RAM
- Hypervisor: VMware Workstation Pro 25H2
- VMs stored on `D:\VMs`

## Repository layout

```
wintel-lab/
├── README.md                 (this page)
├── README.roman-urdu.md
├── WS2019/                   install guide, troubleshooting, interview Q&A, quiz, images/
├── WS2022/                   same files as WS2019
├── WS2025/                   in progress: issues-log.md, docs/ (file system notes)
├── day-04/
│   ├── README.md
│   ├── English/              notes (.md .docx .pdf) + flashcards (.csv)
│   ├── Roman-Urdu/           same, in Roman Urdu
│   └── Wintel_Day04_Flashcards_and_Quiz.html
└── day-05/                   same layout as day-04
```

**Note:** No passwords or product keys are stored in this repository. Never commit your own.
