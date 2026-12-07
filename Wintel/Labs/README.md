# Wintel Labs (hands-on practice)

**Language:** English · Roman Urdu (each lab has both)

These are my own hands-on labs for the Wintel course, done on my VMware Workstation lab (Windows Server 2019, 2022 and 2025). Each lab has a step-by-step guide in **English** and **Roman Urdu**, real screenshots, a verification checklist, troubleshooting, and quick-check questions.

> Roman Urdu: Yeh Wintel course ki meri apni practical labs hain, mere VMware lab (Windows Server 2019, 2022, 2025) par ki gayin. Har lab mein **English** aur **Roman Urdu** guide, asal screenshots, verification checklist, troubleshooting aur quick-check sawal hain.

## Labs

| # | Lab | Servers used | Status | English | Roman Urdu | Bundle |
| --- | --- | --- | --- | --- | --- | --- |
| 01 | [Create users and groups](Lab-01-Create-Users-Groups/) | WS2019 | ✅ Done (Dec 6, 2026) | [Guide](Lab-01-Create-Users-Groups/English/Lab-Create-Users-Groups.md) · [PDF](Lab-01-Create-Users-Groups/English/Lab-Create-Users-Groups.pdf) · [Word](Lab-01-Create-Users-Groups/English/Lab-Create-Users-Groups.docx) | [Guide](Lab-01-Create-Users-Groups/Roman-Urdu/Lab-Create-Users-Groups-ur.md) · [PDF](Lab-01-Create-Users-Groups/Roman-Urdu/Lab-Create-Users-Groups-ur.pdf) · [Word](Lab-01-Create-Users-Groups/Roman-Urdu/Lab-Create-Users-Groups-ur.docx) | [zip](Lab-01-Create-Users-Groups/Lab-01-bundle.zip) |
| 02 | [Static IP on three servers + ping test](Lab-02-Static-IP-Three-Servers/) | WS2019, WS2022, WS2025 | ✅ Done (Dec 6, 2026) | [Guide](Lab-02-Static-IP-Three-Servers/English/Lab-Static-IP-Three-Servers.md) · [PDF](Lab-02-Static-IP-Three-Servers/English/Lab-Static-IP-Three-Servers.pdf) · [Word](Lab-02-Static-IP-Three-Servers/English/Lab-Static-IP-Three-Servers.docx) | [Guide](Lab-02-Static-IP-Three-Servers/Roman-Urdu/Lab-Static-IP-Three-Servers-ur.md) · [PDF](Lab-02-Static-IP-Three-Servers/Roman-Urdu/Lab-Static-IP-Three-Servers-ur.pdf) · [Word](Lab-02-Static-IP-Three-Servers/Roman-Urdu/Lab-Static-IP-Three-Servers-ur.docx) | [zip](Lab-02-Static-IP-Three-Servers/Lab-02-bundle.zip) |
| 03 | [Disk Management](Lab-03-Disk-Management/) | WS2019 + laptop | ✅ Done (Dec 6, 2026) | [Guide](Lab-03-Disk-Management/English/Lab-Disk-Management.md) · [PDF](Lab-03-Disk-Management/English/Lab-Disk-Management.pdf) · [Word](Lab-03-Disk-Management/English/Lab-Disk-Management.docx) | [Guide](Lab-03-Disk-Management/Roman-Urdu/Lab-Disk-Management-ur.md) · [PDF](Lab-03-Disk-Management/Roman-Urdu/Lab-Disk-Management-ur.pdf) · [Word](Lab-03-Disk-Management/Roman-Urdu/Lab-Disk-Management-ur.docx) | [zip](Lab-03-Disk-Management/Lab-03-bundle.zip) |
| 04 | [NTFS permissions and folder sharing](Lab-04-NTFS-Permissions-and-Sharing/) | WS2019 + WS2022 | 🔄 In progress (Parts 1–2 ✅) | [Guide](Lab-04-NTFS-Permissions-and-Sharing/English/Lab-NTFS-Permissions-and-Sharing.md) · [PDF](Lab-04-NTFS-Permissions-and-Sharing/English/Lab-NTFS-Permissions-and-Sharing.pdf) · [Word](Lab-04-NTFS-Permissions-and-Sharing/English/Lab-NTFS-Permissions-and-Sharing.docx) | [Guide](Lab-04-NTFS-Permissions-and-Sharing/Roman-Urdu/Lab-NTFS-Permissions-and-Sharing-ur.md) · [PDF](Lab-04-NTFS-Permissions-and-Sharing/Roman-Urdu/Lab-NTFS-Permissions-and-Sharing-ur.pdf) · [Word](Lab-04-NTFS-Permissions-and-Sharing/Roman-Urdu/Lab-NTFS-Permissions-and-Sharing-ur.docx) | [zip](Lab-04-NTFS-Permissions-and-Sharing/Lab-04-bundle.zip) |

**Status key:** ✅ Done · 🔄 In progress · 🔁 To redo

## Lab network (used by all labs)

| Server | IP | Mask | Gateway / DNS | VMware network |
| --- | --- | --- | --- | --- |
| Windows Server 2019 | 192.168.0.101 | 255.255.255.0 | 192.168.0.1 | Host-only |
| Windows Server 2022 | 192.168.0.102 | 255.255.255.0 | 192.168.0.1 | Host-only |
| Windows Server 2025 | 192.168.0.103 | 255.255.255.0 | 192.168.0.1 | Host-only |

How this was set up: [Lab 02](Lab-02-Static-IP-Three-Servers/).

## Each lab folder looks like this

```
Lab-NN-Name/
├── README.md          ← short summary and links
├── English/           ← guide: .md, .pdf, .docx
├── Roman-Urdu/        ← guide: -ur.md, -ur.pdf, -ur.docx
├── screenshots/       ← real screenshots, numbered in step order
└── Lab-NN-bundle.zip  ← everything above in one file
```

## Related class labs

- Day 06 class lab: [DHCP on our VMware servers (80/20 split scope)](../Day-06-DHCP-Installation-and-Configuration/Class-notes/English/Lab-DHCP-Split-Scope.md) · [Roman Urdu](../Day-06-DHCP-Installation-and-Configuration/Class-notes/Roman-Urdu/Lab-DHCP-Split-Scope-ur.md) (needs Lab 02 first)

[← Back to Wintel](../README.md)
