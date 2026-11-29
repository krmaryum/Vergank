# Day 05 — Installation and Configuration of DNS

## Class details

- Course: Wintel
- Session: Day 05 (Nov 29, 2026)
- Source: class recording (video link not added yet), teacher's outline (DNS.txt) and slides (Name Resolver.pdf)
- Status: Notes complete · lab done in class on Server 2019 (primary), 2022 (secondary) and 2025 (stub)

## Learning objectives

- Explain why DNS is the **core server** and how names were resolved before it (hosts file, BIND, WINS).
- Know top-level domains, **FQDN**, and the main records: **A, AAAA, PTR, CNAME, MX, SRV, NS, SOA**.
- Understand **forward** (name → IP) and **reverse** (IP → name) lookup zones.
- Know the zone types: **primary**, **secondary**, **stub**, AD-integrated, and **conditional forwarders**.
- Install the DNS Server role, create zones and records, and test with `nslookup`.
- Set up zone transfers and secure a zone with **DNSSEC**.

## Study files

| Resource | English | Roman Urdu |
|---|---|---|
| Detailed notes | [Read on GitHub](Class-notes/English/Wintel-day-05-11-29-26.md) · [PDF](Class-notes/English/Wintel-day-05-11-29-26.pdf) · [Word](Class-notes/English/Wintel-day-05-11-29-26.docx) | [Read on GitHub](Class-notes/Roman-Urdu/Wintel-day-05-11-29-26-ur.md) · [PDF](Class-notes/Roman-Urdu/Wintel-day-05-11-29-26-ur.pdf) · [Word](Class-notes/Roman-Urdu/Wintel-day-05-11-29-26-ur.docx) |
| Summary | [Summary section](Class-notes/English/Wintel-day-05-11-29-26.md#summary) | [Khulasa](Class-notes/Roman-Urdu/Wintel-day-05-11-29-26-ur.md#summary) |
| Flashcards (CSV, for Anki / Quizlet / Excel) | [Open](Class-notes/English/Wintel_Day05_Flashcards_English.csv) | [Open](Class-notes/Roman-Urdu/Wintel_Day05_Flashcards_RomanUrdu.csv) |
| Flashcards + Quiz (both languages) | [Wintel_Day05_Flashcards_and_Quiz.html](Class-notes/Wintel_Day05_Flashcards_and_Quiz.html) | same file |

> The quiz is an `.html` file. GitHub shows its code but doesn't run it: open it, click **Download raw file**, and open it in your browser (works offline).

## Practical labs

- **Objective:** build a primary DNS server, then a secondary and a stub, and sign the zone.
- **Prerequisites:** the three servers from Day 04 with static IPs (`192.168.0.101 / .102 / .103`) and admin access.
- **Steps:**
  1. On Server 2019: Server Manager → Add Roles and Features → **DNS Server**.
  2. Open `dnsmgmt.msc` → create a primary **forward** zone `asnetworkzone.com` and a **reverse** zone for `192.168.0`.
  3. Add **A** records with "Create associated PTR record" ticked.
  4. Add the DNS suffix on each server, then test with `nslookup`.
  5. Zone properties → **Zone Transfers** → only to `.102` and `.103`, plus **Notify**.
  6. Server 2022 → **secondary** zone; Server 2025 → **stub** zone.
  7. On the primary: DNSSEC → **Sign the Zone** (KSK + ZSK + NSEC3).
- **Verification:** `nslookup <server-name>` and `nslookup 192.168.0.101` return the right answers from every server; the secondary shows all records.
- **Troubleshooting:** secondary says "zone not loaded" → check Zone Transfers allows its IP and that TCP/UDP port **53** is open.
- **Cleanup:** keep the DNS lab; Active Directory (next topics) depends on it.

## Key takeaways

- DNS = the phone book of the network: names → IP addresses (port 53).
- Primary = read/write; secondary = read-only copy; stub = only SOA, NS and glue A records.
- Allow zone transfers only to servers you trust.
- DNSSEC **signs** records so they can't be faked; it does **not** encrypt them.

## Technical verification

Several class statements are corrected in the notes, section **"Points to double-check (exam vs class)"** (for example: DNS dates from 1983, BIND = Berkeley Internet Name Domain, DNSSEC signs rather than encrypts): [English](Class-notes/English/Wintel-day-05-11-29-26.md#points-to-double-check-exam-vs-class) · [Roman Urdu](Class-notes/Roman-Urdu/Wintel-day-05-11-29-26-ur.md#dobara-check-karne-wali-baatein-exam-vs-class).

## Screenshots

Only upload sanitized screenshots (no passwords, private account information, or sensitive customer data).

---

[← Day 04](../Day-04-Creating%20Users,%20Group,%20Disk%20Partition%20and%20Share%20Folder%20%26%20NTFS%20Permission/) · [Wintel index](../README.md)
