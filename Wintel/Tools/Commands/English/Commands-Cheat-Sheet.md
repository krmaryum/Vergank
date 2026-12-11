# My Commands Cheat Sheet

Handy commands I learn in class, with simple explanations.

**How to add a new command:** find the right category below (or make a new `##` heading),
then copy the template and fill it in. Add the same entry to the Roman-Urdu file too.

```
### Short name of the command
- **Command:** `the command here`
- **What it does:** one line
- **Where to run it:** PowerShell / CMD / Git Bash, normal or "Run as administrator"
- **Explanation:** simple words, what each part means
- **Notes:** warnings, tips, alternatives
```

## Contents
- [Licensing](#licensing)
- [Networking](#networking)
- [Disk](#disk)
- [Users and Groups](#users-and-groups)

---

## Licensing

### Show the Windows product key stored in the laptop's BIOS
- **Command:**
  ```powershell
  powershell "(Get-WmiObject -Query 'SELECT * FROM SoftwareLicensingService').OA3xOriginalProductKey"
  ```
- **What it does:** Shows the original Windows product key that the laptop maker saved inside the BIOS/UEFI chip.
- **Where to run it:** CMD or PowerShell. Admin not needed.
- **Explanation:**
  - `SoftwareLicensingService` is the part of Windows that handles activation and licences.
  - `Get-WmiObject -Query 'SELECT * ...'` asks Windows for information about it (like asking a database).
  - `.OA3xOriginalProductKey` picks just one field: the key the manufacturer (OEM) stored in the BIOS.
  - The outer `powershell "..."` lets you run it from CMD too.
- **Notes:**
  - **Prints nothing** on a VM, a custom-built PC, or a PC that never came with Windows. That is normal, not an error.
  - **Keep the key private.** Do not post it in screenshots, GitHub or WhatsApp.
  - Newer alternative (works in PowerShell 7 too, where `Get-WmiObject` no longer exists):
    ```powershell
    (Get-CimInstance SoftwareLicensingService).OA3xOriginalProductKey
    ```

---

## Networking
*(add commands here, e.g. `ipconfig /all`, `ping`)*

## Disk
*(add commands here, e.g. `diskmgmt.msc`, `Get-Disk`)*

## Users and Groups
*(add commands here, e.g. `lusrmgr.msc`, `net user`)*
