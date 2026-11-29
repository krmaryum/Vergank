# Day 03 — Windows Server Administration and Booting Process

## Class details

- Course: Wintel
- Session: Day 03 (two recordings: Part A and Part B)
- Source: class transcripts (772 lines, kept in [Original/](Lecture-notes/Original/)) and my class notes ([Day03.txt](Day03.txt))
- Status: Draft (classroom-style rewrite) · Homework: WS2019 and WS2022 installs done

## Learning objectives

- Install and verify **VMware Tools**, and explore **Server Manager**.
- Check Windows Defender, firewall profiles and rules, and vulnerability scanning.
- Understand change control: shutdown reasons, planned downtime, **RCA**, and **PAM** (privileged access).
- Explain the boot process: **POST → BIOS/UEFI → Boot Manager → BCD → winload → kernel/HAL → SMSS → Winlogon → SAM login**.
- Know the difference between **Legacy BIOS (MBR)** and **UEFI (GPT)**, CMOS/RTC battery, boot order and Secure Boot.

## Study files

| Resource | English | Roman Urdu |
|---|---|---|
| Part A notes (VMware Tools, Server Manager, security, change control) | [Open](Lecture-notes/English/Part_A_Combined.md) | [Open](Lecture-notes/Roman_Urdu/Part_A_Combined.md) |
| Part B notes (BIOS, UEFI and the boot process) | [Open](Lecture-notes/English/Part_B_Combined.md) | [Open](Lecture-notes/Roman_Urdu/Part_B_Combined.md) |
| Notes by section | [English/](Lecture-notes/English/) | [Roman_Urdu/](Lecture-notes/Roman_Urdu/) |
| Summary | [Open](Lecture-notes/Summaries/Wintel_Day03_Summary_English.md) | [Open](Lecture-notes/Summaries/Wintel_Day03_Summary_Roman_Urdu.md) |
| Interview Q&A (34 questions) | [Open](Lecture-notes/Interview_QA/Wintel_Day03_Interview_QA_English.md) | [Open](Lecture-notes/Interview_QA/Wintel_Day03_Interview_QA_Roman_Urdu.md) |
| Windows boot process notes | [Markdown](Boot-process/Windows_Boot_Process_Notes.md) · [PDF](Boot-process/Windows_Boot_Process_Notes.pdf) · [Word](Boot-process/Windows_Boot_Process_Notes.docx) | [Markdown](Boot-process/Urdu/Windows_Boot_Process_Notes_RomanUrdu.md) · [PDF](Boot-process/Urdu/Windows_Boot_Process_Notes_RomanUrdu.pdf) · [Word](Boot-process/Urdu/Windows_Boot_Process_Notes_RomanUrdu.docx) |

Teacher's handouts: [Windows Boot Process.pdf](Windows%20Boot%20Process.pdf) · [Windows File Systems.pdf](Windows%20File%20Systems.pdf)

Other files: [my class notes (Day03.txt)](Day03.txt) · [lecture-notes README](Lecture-notes/README.md) · [source coverage index](Lecture-notes/SOURCE_COVERAGE_INDEX.md)

## Homework — install Windows Server in VMware

Step-by-step guides with screenshots, troubleshooting, interview Q&A and a quiz: **[Homework/wintel-lab/](Homework/wintel-lab/README.md)**

| Version | Guide | Troubleshooting | Interview Q&A | Quiz |
|---|---|---|---|---|
| Windows Server 2019 | [English](Homework/wintel-lab/WS2019/README.md) · [Roman Urdu](Homework/wintel-lab/WS2019/README.roman-urdu.md) | [English](Homework/wintel-lab/WS2019/TROUBLESHOOTING.md) · [Roman Urdu](Homework/wintel-lab/WS2019/TROUBLESHOOTING.roman-urdu.md) | [English](Homework/wintel-lab/WS2019/INTERVIEW-QA.md) · [Roman Urdu](Homework/wintel-lab/WS2019/INTERVIEW-QA.roman-urdu.md) | [quiz.html](Homework/wintel-lab/WS2019/quiz.html) |
| Windows Server 2022 | [English](Homework/wintel-lab/WS2022/README.md) · [Roman Urdu](Homework/wintel-lab/WS2022/README.roman-urdu.md) | [English](Homework/wintel-lab/WS2022/TROUBLESHOOTING.md) · [Roman Urdu](Homework/wintel-lab/WS2022/TROUBLESHOOTING.roman-urdu.md) | [English](Homework/wintel-lab/WS2022/INTERVIEW-QA.md) · [Roman Urdu](Homework/wintel-lab/WS2022/INTERVIEW-QA.roman-urdu.md) | [quiz.html](Homework/wintel-lab/WS2022/quiz.html) |

## Practical labs

Full lab sheets: [Wintel_Day03_Practical_Labs.md](Lecture-notes/Hands_On_Labs/Wintel_Day03_Practical_Labs.md) (VMware Tools, Server Manager, firewall rules, BIOS/UEFI behavior, hardware diagnostics, maintenance-window change plan).

- **Objective:** finish the VM setup and see the boot settings for yourself.
- **Prerequisites:** a Windows Server VM from Day 02.
- **Steps:** VM → Install VMware Tools → Complete setup → restart; open Server Manager; open `wf.msc` and look at the three firewall profiles; in VM Settings → Options → Advanced, see the firmware type (BIOS / UEFI).
- **Verification:** the VM screen resizes with the window, and VMware Tools shows as running.
- **Troubleshooting:** if setup can't find a boot device, switch firmware from UEFI to BIOS (see the WS2019 troubleshooting guide).
- **Cleanup:** take a snapshot named "Fresh server" before the next class.

## Key takeaways

- In production, never restart a server outside an approved change window; record a shutdown reason.
- Firmware startup (POST, BIOS/UEFI) and Windows boot (Boot Manager, BCD, winload) are different stages.
- Secure Boot and a firmware password are different things.
- Out-of-band access (iLO, iDRAC) helps a lot, but it is not perfect.

## Technical verification

Fact checks (firmware password vs Secure Boot, safe reboots, RAM minimums, boot paths) are kept separate: [Technical_Clarifications.md](Lecture-notes/Technical_Notes/Technical_Clarifications.md)

## Screenshots

Only upload sanitized screenshots (no passwords, private account information, or sensitive customer data).

---

[← Day 02](../Day-02-About-Datacenter-and-Windows-Server-Installation/) · [Wintel index](../README.md) · Next: [Day 04 →](../Day-04-Creating%20Users,%20Group,%20Disk%20Partition%20and%20Share%20Folder%20%26%20NTFS%20Permission/)
