# Meri Commands Cheat Sheet

Class mein seekhi hui kaam ki commands, aasaan wazahat ke saath.

**Nayi command kaise add karein:** neeche sahi category dhoondein (ya naya `##` heading banayein),
phir template copy karke bhar dein. Yehi entry English file mein bhi add karein.

```
### Command ka chhota naam
- **Command:** `yahan command`
- **Kya karti hai:** ek line
- **Kahan chalani hai:** PowerShell / CMD / Git Bash, normal ya "Run as administrator"
- **Wazahat:** aasaan alfaaz mein, har hissa kya hai
- **Notes:** warnings, tips, alternatives
```

## Fehrist (Contents)
- [Licensing](#licensing)
- [Networking](#networking)
- [Disk](#disk)
- [Users and Groups](#users-and-groups)

---

## Licensing

### Laptop ke BIOS mein rakhi Windows product key dekhna
- **Command:**
  ```powershell
  powershell "(Get-WmiObject -Query 'SELECT * FROM SoftwareLicensingService').OA3xOriginalProductKey"
  ```
- **Kya karti hai:** Woh asal Windows product key dikhati hai jo laptop banane wali company ne BIOS/UEFI chip mein save ki thi.
- **Kahan chalani hai:** CMD ya PowerShell. Admin ki zaroorat nahi.
- **Wazahat:**
  - `SoftwareLicensingService` Windows ka woh hissa hai jo activation aur licence sambhalta hai.
  - `Get-WmiObject -Query 'SELECT * ...'` Windows se us ki maloomat maangta hai (jaise database se poochna).
  - `.OA3xOriginalProductKey` sirf ek cheez nikalta hai: company (OEM) ki BIOS mein rakhi key.
  - Bahar wala `powershell "..."` is liye hai taake CMD se bhi chal sake.
- **Notes:**
  - VM, khud banaye hue PC, ya baghair Windows aaye PC par **kuch print nahi hota**. Yeh normal hai, error nahi.
  - **Key private rakhein.** Screenshot, GitHub ya WhatsApp par na daalein.
  - Naya alternative (PowerShell 7 mein bhi chalta hai, jahan `Get-WmiObject` ab nahi hai):
    ```powershell
    (Get-CimInstance SoftwareLicensingService).OA3xOriginalProductKey
    ```

---

## Networking
*(yahan commands add karein, maslan `ipconfig /all`, `ping`)*

## Disk
*(yahan commands add karein, maslan `diskmgmt.msc`, `Get-Disk`)*

## Users and Groups
*(yahan commands add karein, maslan `lusrmgr.msc`, `net user`)*
