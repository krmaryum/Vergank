# Day 06 — Installation and Configuration of DHCP

## Class details

- Course: Wintel
- Session: Day 06 (Dec 5, 2026)
- Source: [class recording on YouTube](https://youtu.be/PW9Vl5sCQ-8), class outline ([DHCP-class-outline.txt](DHCP-class-outline.txt)), the instructor's 80/20 slide, and the [class transcript](Wintel-day-06.txt)
- Status: Notes complete · lab done in class on Server 2025 (same steps on 2019/2022) · two-server homework lab written for our VMs

## Learning objectives

- Explain the four **types of communication**: unicast, multicast, broadcast, anycast (and why IPv6 has no broadcast).
- Explain what **DHCP** does, the **client** vs **server**, ports **UDP 67/68**, and the **DORA** process.
- Understand a **scope**, network ID vs host ID, **CIDR** (/24, /23), and why companies create **many scopes** (departments, VLANs, less broadcast).
- Plan redundancy with two DHCP servers using the **80/20 rule** (split scope), and know about **DHCP Failover**.
- Know the **requirements** before building DHCP, and the **lease period** limits (1 minute / 8 days / 999 days 23 h 59 m).
- Install the DHCP role and configure scopes, exclusions, options, **reservations**, **filters**, **backup/restore** and **superscopes**.

## Study files

| Resource | English | Roman Urdu |
|---|---|---|
| Detailed notes | [Read on GitHub](Class-notes/English/Wintel-day-06-12-05-26.md) · [PDF](Class-notes/English/Wintel-day-06-12-05-26.pdf) · [Word](Class-notes/English/Wintel-day-06-12-05-26.docx) | [Read on GitHub](Class-notes/Roman-Urdu/Wintel-day-06-12-05-26-ur.md) · [PDF](Class-notes/Roman-Urdu/Wintel-day-06-12-05-26-ur.pdf) · [Word](Class-notes/Roman-Urdu/Wintel-day-06-12-05-26-ur.docx) |
| Summary | [Summary section](Class-notes/English/Wintel-day-06-12-05-26.md#summary) | [Summary](Class-notes/Roman-Urdu/Wintel-day-06-12-05-26-ur.md#summary) |
| Flashcards (CSV, for Anki / Quizlet / Excel) | [Open](Class-notes/English/Wintel_Day06_Flashcards_English.csv) | [Open](Class-notes/Roman-Urdu/Wintel_Day06_Flashcards_RomanUrdu.csv) |
| Flashcards + Quiz (both languages) | [▶ Open quiz online](https://krmaryum.github.io/Vergank/Wintel/Quizzes/Wintel-Day06-Flashcards-and-Quiz.html) · [file](Class-notes/Wintel_Day06_Flashcards_and_Quiz.html) | same quiz · [all quizzes](../Quizzes/) |
| Lab: static IPs on the three servers (.101 / .102 / .103) + ping test (do this first) — moved to [Labs](../Labs/) | [Read on GitHub](../Labs/Lab-02-Static-IP-Three-Servers/English/Lab-Static-IP-Three-Servers.md) · [PDF](../Labs/Lab-02-Static-IP-Three-Servers/English/Lab-Static-IP-Three-Servers.pdf) | [Read on GitHub](../Labs/Lab-02-Static-IP-Three-Servers/Roman-Urdu/Lab-Static-IP-Three-Servers-ur.md) · [PDF](../Labs/Lab-02-Static-IP-Three-Servers/Roman-Urdu/Lab-Static-IP-Three-Servers-ur.pdf) |
| Lab: DHCP on our VMware servers (one server, then 80/20 with two) | [Read on GitHub](Class-notes/English/Lab-DHCP-Split-Scope.md) · [PDF](Class-notes/English/Lab-DHCP-Split-Scope.pdf) | [Read on GitHub](Class-notes/Roman-Urdu/Lab-DHCP-Split-Scope-ur.md) · [PDF](Class-notes/Roman-Urdu/Lab-DHCP-Split-Scope-ur.pdf) |

Teacher's handouts and source: [DHCP-class-outline.txt (class outline)](DHCP-class-outline.txt) · [80/20 slide](Class-notes/DHCP-80-20-split-scope-slide.png) · [class transcript](Wintel-day-06.txt) · [video](https://youtu.be/PW9Vl5sCQ-8)

> **▶ [Open the Day 06 quiz online](https://krmaryum.github.io/Vergank/Wintel/Quizzes/Wintel-Day06-Flashcards-and-Quiz.html)** (runs in your browser through GitHub Pages). All Wintel quizzes: [Quizzes/](../Quizzes/).

## Practical labs

- **Objective:** build a DHCP server, test it from a client, then add a second DHCP server with an 80/20 split and prove it takes over when the first one is down.
- **Prerequisites:** the servers from Day 04–05 with static IPs (`192.168.0.101 / .102 / .103`), all on **Host-only**, admin access, a snapshot of each VM.
- **Steps:**
  1. VMware → Edit → **Virtual Network Editor** → VMnet1 → untick **Use local DHCP service**.
  2. Server 2019: Add Roles and Features → **DHCP Server** → Complete DHCP configuration.
  3. `dhcpmgmt.msc` → **New Scope** `192.168.0.1–.254 /24`, exclusions `.1–.120` and `.201–.254`, lease 9 hours, router `192.168.0.1`, DNS `192.168.0.101`, activate.
  4. Client → obtain IP automatically → `ipconfig /release`, `/renew`, `/all`.
  5. Practice a **reservation**, a **Deny filter**, and **backup → delete → restore**.
  6. Server 2022: same scope, exclusions `.1–.200` and `.221–.254` (the 20%).
  7. Stop DHCP on Server 2019 → renew on the client → it gets `.201–.220` from `192.168.0.102`.
- **Verification:** `ipconfig /all` shows the right **DHCP Server** and an IP from that server's part; both servers list the client under **Address Leases**.
- **Troubleshooting:** `192.168.126.x` = VMware's DHCP is still on; `169.254.x.x` = no DHCP server answered (scope not activated, service stopped, Deny filter, or wrong network).
- **Cleanup:** put the client's static IP back, or revert to the `before-DHCP` snapshot.

## Key takeaways

- DHCP = the network's front desk: it **leases** IP, mask, gateway, DNS and domain name to devices (server UDP **67**, client UDP **68**; DORA).
- Use **several scopes** (per department/VLAN) to cut broadcasts and keep servers separate from users.
- Two DHCP servers with **non-overlapping** parts of one range (80/20, 70/30 …) keep new devices working if one server fails. Windows Server 2012+ also has **DHCP Failover**.
- Default lease **8 days**; min 1 minute; max 999 days 23 hours 59 minutes. Match it to the shift plus a buffer.
- Reservations need the **MAC address**; Allow/Deny filters also work by MAC.

## Technical verification

Several class statements and raw-note items are corrected in the notes, section **"Points to double-check (exam vs class)"** (for example: there's no "DHCP 6.0" version, Server 2008+ supports DHCPv4 and DHCPv6; the lease table; the slide's /23 ranges must be one scope with exclusions and must exclude the gateway and server IPs; DHCP Failover doesn't need a cluster): [English](Class-notes/English/Wintel-day-06-12-05-26.md#points-to-double-check-exam-vs-class) · [Roman Urdu](Class-notes/Roman-Urdu/Wintel-day-06-12-05-26-ur.md#dobara-check-karne-wali-baatein-exam-vs-class).

## Screenshots

Only upload sanitized screenshots (no passwords, private account information, or sensitive customer data).

---

[← Day 05](../Day-05-Installation-Configuration-DNS/) · [Wintel index](../README.md)
