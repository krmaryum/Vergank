# Day 04 — Creating Users, Groups, Disk Partition, Shared Folders and NTFS Permissions

## Class details

- Course: Wintel
- Session: Day 04 (Nov 28, 2026)
- Source: class recording — **[watch on YouTube](https://youtu.be/-rVDVVBGieU)**
- Status: Notes complete · lab done in class on Server 2019, 2022 and 2025

## Learning objectives

- Prepare all three servers: time zone, server name, UAC (lab only), Ctrl+Alt+Insert in VMware.
- Protect lab VMs with a copy or with **snapshots** ("Fresh server").
- Explain **workgroup vs domain**.
- Create, disable, reset and delete **local users** in Computer Management (`compmgmt.msc`) and with `net user`.
- Give the three servers static IPs and test with `ping`.
- Create a new disk volume in Disk Management.
- Set **NTFS permissions** (Security tab), use **groups**, and **share** a folder over the network.

## Study files

| Resource | English | Roman Urdu |
|---|---|---|
| Detailed notes | [Read on GitHub](class-notes/English/Wintel-day-04-11-28-26.md) · [PDF](class-notes/English/Wintel-day-04-11-28-26.pdf) · [Word](class-notes/English/Wintel-day-04-11-28-26.docx) | [Read on GitHub](class-notes/Roman-Urdu/Wintel-day-04-11-28-26-ur.md) · [PDF](class-notes/Roman-Urdu/Wintel-day-04-11-28-26-ur.pdf) · [Word](class-notes/Roman-Urdu/Wintel-day-04-11-28-26-ur.docx) |
| Summary | [Summary section](class-notes/English/Wintel-day-04-11-28-26.md#summary) | [Khulasa](class-notes/Roman-Urdu/Wintel-day-04-11-28-26-ur.md#khulasa-summary) |
| Flashcards (CSV, for Anki / Quizlet / Excel) | [Open](class-notes/English/Wintel_Day04_Flashcards_English.csv) | [Open](class-notes/Roman-Urdu/Wintel_Day04_Flashcards_RomanUrdu.csv) |
| Flashcards + Quiz (both languages) | [Wintel_Day04_Flashcards_and_Quiz.html](class-notes/Wintel_Day04_Flashcards_and_Quiz.html) | same file |

> The quiz is an `.html` file. GitHub shows its code but doesn't run it: open it, click **Download raw file**, and open it in your browser (works offline).

## Practical labs

- **Objective:** turn three fresh servers into a small working lab and do daily admin tasks.
- **Prerequisites:** Server 2019, 2022 and 2025 VMs with VMware Tools; a "Fresh server" snapshot.
- **Steps:**
  1. Set time zone, server name and UAC on each server.
  2. Create a local user in `compmgmt.msc` and with `net user khalid1 * /add`.
  3. Set static IPs `192.168.0.101 / .102 / .103`, mask `255.255.255.0`, gateway `192.168.0.1`.
  4. Allow ICMP (or turn the firewall off in the lab only) and `ping` between servers.
  5. Disk Management → New Simple Volume → NTFS, quick format.
  6. Make a folder, set NTFS permissions for a **group**, then Advanced Sharing.
- **Verification:** `ping` works between all three; the user can open `\\192.168.0.101\Data` from another server with the right access.
- **Troubleshooting:** ping fails → check firewall/ICMP and that all VMs use the same network type; share asks for a password in a workgroup → the same user and password must exist on both servers.
- **Cleanup:** revert to the "Fresh server" snapshot, or keep a snapshot of this lab.

## Key takeaways

- Workgroup = each server managed alone with local accounts; domain = central management (needs DNS + AD).
- Give permissions to **groups**, not to single users.
- **Disabled** is not the same as **locked out**.
- Keep user data off the C: drive.
- In real jobs these tasks come as an email or a **ticket**; put the ticket number in your work.

## Technical verification

Points where the class was simplified are listed in the notes, section **"Points to double-check (exam vs class)"**: [English](class-notes/English/Wintel-day-04-11-28-26.md#points-to-double-check-exam-vs-class) · [Roman Urdu](class-notes/Roman-Urdu/Wintel-day-04-11-28-26-ur.md#dobara-check-karne-wali-baatein-exam-vs-class).

## Screenshots

Only upload sanitized screenshots (no passwords, private account information, or sensitive customer data).

---

[← Day 03](../Day-03-Windows-Server-Administration-and-Booting-Process/) · [Wintel index](../README.md) · Next: [Day 05 →](../Day-05-Installation%20and%20Configuration%20of%20DNS/)
