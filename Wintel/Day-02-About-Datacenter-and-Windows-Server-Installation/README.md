# Day 02 — About Datacenter and Windows Server Installation

## Class details

- Course: Wintel
- Session: Day 02
- Source: class recording transcript (866 lines, kept in [Original_Source/](Wintel_Day02_Rebuilt_Wintel_Sample_Style/Original_Source/)) and my class notes ([Day2.txt](Day2.txt))
- Status: Draft (classroom-style rewrite, not word-for-word)

## Learning objectives

- Explain why a device is called a server, and the business impact of an outage (SLA).
- Compare **tower**, **rack** and **blade** servers; understand rack units (U), redundant power supplies and **RAID**.
- Know why out-of-band remote management (iLO / iDRAC) matters.
- Plan a home lab: host CPU / RAM / disk, VMware Workstation, Windows Server ISO.
- Know the ways to deploy Windows: USB (Rufus, UEFI), bulk with **WDS**, or cloud with **Intune**.
- Create a VMware Workstation VM and choose **Server Core** vs **Desktop Experience**.

## Study files

| Resource | English | Roman Urdu |
|---|---|---|
| Detailed notes (12 parts in one file) | [Open](Wintel_Day02_Rebuilt_Wintel_Sample_Style/English/Wintel_Day02_Combined_English.md) | [Open](Wintel_Day02_Rebuilt_Wintel_Sample_Style/Roman_Urdu/Wintel_Day02_Combined_Roman_Urdu.md) |
| Notes by part | [English/](Wintel_Day02_Rebuilt_Wintel_Sample_Style/English/) | [Roman_Urdu/](Wintel_Day02_Rebuilt_Wintel_Sample_Style/Roman_Urdu/) |
| Summary | [Open](Wintel_Day02_Rebuilt_Wintel_Sample_Style/Summary_Reports/Wintel_Day02_Summary_English.md) | [Open](Wintel_Day02_Rebuilt_Wintel_Sample_Style/Summary_Reports/Wintel_Day02_Summary_Roman_Urdu.md) |
| Interview Q&A (35 questions) | [Open](Wintel_Day02_Rebuilt_Wintel_Sample_Style/Interview_QA/Wintel_Day02_Interview_QA_English.md) | [Open](Wintel_Day02_Rebuilt_Wintel_Sample_Style/Interview_QA/Wintel_Day02_Interview_QA_Roman_Urdu.md) |

Other files: [my class notes (Day2.txt)](Day2.txt) · [Virtual Server diagram](Virtual%20Server.png) · [package README](Wintel_Day02_Rebuilt_Wintel_Sample_Style/README.md) · [source coverage index](Wintel_Day02_Rebuilt_Wintel_Sample_Style/SOURCE_COVERAGE_INDEX.md)

## Practical labs

- **Objective:** create a Windows Server VM in VMware Workstation.
- **Prerequisites:** host with a 4-core CPU, 16 GB RAM, about 250 GB free disk (SSD best); VMware Workstation Pro; Windows Server ISO.
- **Steps:** New Virtual Machine → Typical → "I will install the OS later" → choose Windows Server → name and location → disk size → Customize Hardware (memory, CPU, ISO in CD/DVD, network) → power on → install → choose **Desktop Experience**.
- **Verification:** the VM boots to the Windows Server login screen and Server Manager opens.
- **Troubleshooting:** see my full step-by-step install guides in the Day 03 homework: [Windows Server 2019](../Day-03-Windows-Server-Administration-and-Booting-Process/Homework/wintel-lab/WS2019/README.md) and [Windows Server 2022](../Day-03-Windows-Server-Administration-and-Booting-Process/Homework/wintel-lab/WS2022/README.md).
- **Cleanup:** keep the VM; it is used in the next classes.

## Key takeaways

- Enterprise servers are built for uptime: redundant power, RAID and remote management.
- Rack height (e.g. 42U) is space, not a count of servers.
- Server Core has no desktop and is lighter; Desktop Experience has the full GUI (better for learning).
- For many machines, use network deployment (WDS needs DNS + DHCP + AD DS) instead of USB sticks.

## Technical verification

Corrections and best-practice notes are kept separate from the lecture: [Lecture_vs_Best_Practices.md](Wintel_Day02_Rebuilt_Wintel_Sample_Style/Technical_Verification/Lecture_vs_Best_Practices.md)

## Screenshots

Only upload sanitized screenshots (no passwords, private account information, or sensitive customer data).

---

[← Day 01](../Day-01-Wintel-Enterprise-Administration-Introduction-and-Microsoft-Fundamentals/) · [Wintel index](../README.md) · Next: [Day 03 →](../Day-03-Windows-Server-Administration-and-Booting-Process/)
