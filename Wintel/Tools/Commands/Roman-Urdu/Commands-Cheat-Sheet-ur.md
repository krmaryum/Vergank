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
- [Jaldi index (saari commands)](#-jaldi-index-saari-commands)
- [Licensing](#licensing)
- [Networking](#networking)
- [Disk](#disk)
- [Users and Groups](#users-and-groups)
- [System Info](#system-info)
- [Services](#services)
- [DNS Server](#dns-server)
- [DHCP Server](#dhcp-server)
- [Firewall](#firewall)
- [Quick Shortcuts (.msc aur mazeed)](#quick-shortcuts-msc-aur-mazeed)

---

## 🔎 Jaldi index (saari commands)

Kaam dhoondein, naam par click kar ke poori wazahat par jayen.

| Category | Kaam | Command | Kya karti hai |
| --- | --- | --- | --- |
| Licensing | [Laptop ke BIOS mein rakhi Windows product key dekhna](#laptop-ke-bios-mein-rakhi-windows-product-key-dekhna) | `OA3xOriginalProductKey` | Woh asal Windows product key dikhati hai jo laptop banane wali company ne BIOS/UEFI… |
| Networking | [Apna IP address dekhna (jaldi)](#apna-ip-address-dekhna-jaldi) | `ipconfig` | Har network card ka IPv4 address, subnet mask aur default gateway dikhata hai. |
| Networking | [Network ki poori details](#network-ki-poori-details) | `ipconfig /all` | `ipconfig` wali sab cheezein plus MAC address (Physical Address), DNS servers, DHCP… |
| Networking | [DHCP se naya IP lena](#dhcp-se-naya-ip-lena) | `ipconfig /release` | `/release` IP wapas DHCP server ko deta hai, `/renew` naya IP maangta hai. |
| Networking | [DNS cache saaf karna](#dns-cache-saaf-karna) | `ipconfig /flushdns` | Windows ne jo naam pehle dhoonde the woh bhool jata hai, taake agli dafa DNS server se… |
| Networking | [Check karna ke doosra computer jawab deta hai](#check-karna-ke-doosra-computer-jawab-deta-hai) | `ping 192.168.0.102` | 4 chhote test messages bhejta hai. "Reply from..." ka matlab doosra computer pohanch… |
| Networking | [Doosre computer tak ka raasta dekhna](#doosre-computer-tak-ka-raasta-dekhna) | `tracert 8.8.8.8` | Raaste mein har router (hop) ki list dikhata hai jis se traffic guzarta hai. |
| Networking | [DNS se naam poochna](#dns-se-naam-poochna) | `nslookup google.com` | DNS server se poochta hai "is naam ka IP kya hai?" aur batata hai kis DNS server ne… |
| Networking | [Khule connections aur ports dekhna](#khule-connections-aur-ports-dekhna) | `netstat -ano` | Connections aur listening ports dikhata hai. `-a` sab, `-n` naam ki jagah numbers,… |
| Networking | [Doosre server ka port test karna](#doosre-server-ka-port-test-karna) | `Test-NetConnection` | Ping jaisa, magar yeh bhi check karta hai ke koi khaas port khula hai.… |
| Networking | [IP addresses ki list (PowerShell)](#ip-addresses-ki-list-powershell) | `Get-NetIPAddress` | `ipconfig` ka PowerShell tareeqa. `Get-NetIPConfiguration` gateway aur DNS bhi dikhata… |
| Networking | [Network Connections window kholna](#network-connections-window-kholna) | `ncpa.cpl` | Seedha adapters ki list kholta hai, jahan right-click > Properties > IPv4 se static IP… |
| Disk | [Disk Management kholna](#disk-management-kholna) | `diskmgmt.msc` | Disk Management window kholta hai (Lab 03): naye disks, partitions, drive letters. |
| Disk | [Disks ki list](#disks-ki-list) | `Get-Disk` | Har physical/virtual disk ka number, size aur partition style (GPT/MBR) dikhata hai. |
| Disk | [Volumes aur free space ki list](#volumes-aur-free-space-ki-list) | `Get-Volume` | Har drive letter, label, file system (NTFS) aur free space dikhata hai. |
| Disk | [Drive mein errors check karna](#drive-mein-errors-check-karna) | `chkdsk D:` | `chkdsk D:` sirf check karta hai. `/f` errors theek bhi karta hai. |
| Disk | [Command line wala disk tool](#command-line-wala-disk-tool) | `diskpart` | DiskPart kholta hai, text wala Disk Management. `list disk` aur `list volume` safe… |
| Users and Groups | [Local Users and Groups kholna](#local-users-and-groups-kholna) | `lusrmgr.msc` | Lab 01 wali window kholta hai jahan users aur groups banate hain. |
| Users and Groups | [Main kis naam se login hoon?](#main-kis-naam-se-login-hoon) | `whoami` | `COMPUTER\username` dikhata hai. `/groups` batata hai aap kin groups mein hain. |
| Users and Groups | [Users ki list / ek user dekhna](#users-ki-list--ek-user-dekhna) | `net user` | `net user` local users ki list deta hai. Naam ke saath details: active hai ya nahi,… |
| Users and Groups | [Groups aur member add karna](#groups-aur-member-add-karna) | `net localgroup` | Groups ki list, ek group ke members, aur user ko group mein add karna. |
| Users and Groups | [PowerShell mein users aur groups](#powershell-mein-users-aur-groups) | `Get-LocalUser` | Upar wali commands ke PowerShell version, saaf columns ke saath (Name, Enabled,… |
| System Info | [Computer ka naam](#computer-ka-naam) | `hostname` | Computer ka naam print karta hai (maslan WINSRVASNZ01). |
| System Info | [System ki poori details](#system-ki-poori-details) | `systeminfo` | Windows version, install date, last boot time, RAM, domain, hotfixes. |
| System Info | [Windows version (jaldi)](#windows-version-jaldi) | `winver` | Chhoti window jis mein Windows edition aur build number hota hai. |
| System Info | [Restart / band karna](#restart--band-karna) | `shutdown /r /t 0` | `/r` restart, `/s` band, `/t 0` matlab 0 seconds intezaar. |
| System Info | [Time zone check karna aur theek karna](#time-zone-check-karna-aur-theek-karna) | `Get-TimeZone` | `Get-TimeZone` zone dikhati hai, `Get-Date` tareekh aur waqt, `Set-TimeZone` zone… |
| System Info | [Chalte hue programs](#chalte-hue-programs) | `tasklist` | `tasklist` chalte programs ki list PID ke saath. `taskkill` PID se program zabardasti… |
| Services | [Services window kholna](#services-window-kholna) | `services.msc` | Sab background services ki list (DNS Server, DHCP Server...) Start/Stop buttons ke saath. |
| Services | [Service check, start, restart karna](#service-check-start-restart-karna) | `Get-Service` | Batata hai service Running hai ya Stopped, aur restart karta hai. Aakhri line sirf… |
| DNS Server | [Server ka DNS kisi IP par set karna](#server-ka-dns-kisi-ip-par-set-karna) | `Set-DnsClientServerAddress` | Wahi jo `ncpa.cpl` > IPv4 > Preferred DNS server. |
| DNS Server | [DNS Server role install karna / check karna](#dns-server-role-install-karna--check-karna) | `Install-WindowsFeature` | DNS install karti hai (Add Roles and Features > DNS Server jaisa).… |
| DNS Server | [Primary zone banana (forward aur reverse)](#primary-zone-banana-forward-aur-reverse) | `Add-DnsServerPrimaryZone` | Pehli line = forward lookup zone (naam → IP). Doosri line = reverse lookup zone (IP →… |
| DNS Server | [Zone file dekhna (asal phone book)](#zone-file-dekhna-asal-phone-book) | `Get-ChildItem` | DNS folder ki list, phir zone file text mein (SOA, NS aur records). |
| DNS Server | [A record (PTR ke saath) banana / records ki list](#a-record-ptr-ke-saath-banana--records-ki-list) | `Add-DnsServerResourceRecordA` | Naam → IP record banati hai, aur `-CreatePtr` reverse zone mein IP → naam record bhi… |
| DNS Server | [DNS test karna](#dns-test-karna) | `nslookup WinSrvAsNZ02` | Naam → IP aur IP → naam. `nslookup` ki pehli lines batati hain **kis DNS server** ne… |
| DHCP Server | [DHCP Server role install / remove karna](#dhcp-server-role-install--remove-karna) | `Install-WindowsFeature` | DHCP install karti hai (Add Roles and Features jaisa), check karti hai (`[X]` =… |
| DHCP Server | [Setup mukammal karna (peela flag)](#setup-mukammal-karna-peela-flag) | `Add-DhcpServerSecurityGroup` | **DHCP Administrators** aur **DHCP Users** groups banati hai, service restart karti… |
| DHCP Server | [Exclusions aur options ke saath scope banana](#exclusions-aur-options-ke-saath-scope-banana) | `Add-DhcpServerv4Scope` | New Scope wizard jaisa: range, exclusions, lease, gateway (003), DNS (006), domain (015). |
| DHCP Server | [Scope, exclusions, options aur leases check karna](#scope-exclusions-options-aur-leases-check-karna) | `Get-DhcpServerv4Scope` | Scope (State Active?), excluded ranges, options (3, 6, 15, 51) aur kis PC ne kaunsa IP… |
| Firewall | [Firewall settings kholna](#firewall-settings-kholna) | `wf.msc` | `wf.msc` Advanced Security wali firewall kholta hai (inbound/outbound rules).… |
| Firewall | [Firewall band kiye baghair ping allow karna](#firewall-band-kiye-baghair-ping-allow-karna) | `New-NetFirewallRule` | Wohi "allow ping" rule banata hai jo Lab 02 mein haath se banaya tha. |

---

## Shuru karne se pehle: CMD, PowerShell aur "admin"

- **CMD**: Win + R dabayein, `cmd` likhein, Enter. Purana magar aasaan.
- **PowerShell**: Win + X > Terminal / Windows PowerShell. Is mein taqreeban sab CMD commands bhi chalti hain, plus `Get-...` wali.
- **Run as administrator**: CMD/PowerShell par right-click > *Run as administrator*. Jab command server par kuch *badalti* hai tab zaroori. Window ke title mein "Administrator:" likha aata hai.
- **Win + R**: Run box. `.msc`/`.cpl` naam likhein to woh tool seedha khulta hai.
- Examples mein IPs aur naam (jaise `192.168.0.102`, `khalid`) apne wale se badal lein.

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

### Apna IP address dekhna (jaldi)
- **Command:**
  ```
  ipconfig
  ```
- **Kya karti hai:** Har network card ka IPv4 address, subnet mask aur default gateway dikhata hai.
- **Kahan chalani hai:** CMD ya PowerShell. Admin ki zaroorat nahi.
- **Notes:** Jab "network nahi chal raha" ho to sab se pehle yehi chalayein.

### Network ki poori details
- **Command:**
  ```
  ipconfig /all
  ```
- **Kya karti hai:** `ipconfig` wali sab cheezein plus MAC address (Physical Address), DNS servers, DHCP on/off aur lease time.
- **Kahan chalani hai:** CMD ya PowerShell. Admin ki zaroorat nahi.
- **Notes:** DHCP aur DNS labs mein check karne ke liye ke PC ko kaunsa DNS aur DHCP server mila.

### DHCP se naya IP lena
- **Command:**
  ```
  ipconfig /release
  ipconfig /renew
  ```
- **Kya karti hai:** `/release` IP wapas DHCP server ko deta hai, `/renew` naya IP maangta hai.
- **Kahan chalani hai:** CMD ya PowerShell. Run as administrator behtar hai.
- **Notes:** Sirf DHCP (automatic) adapter par kaam karta hai, static IP par nahi. Remote Desktop par `/release` se connection toot jayega!

### DNS cache saaf karna
- **Command:**
  ```
  ipconfig /flushdns
  ```
- **Kya karti hai:** Windows ne jo naam pehle dhoonde the woh bhool jata hai, taake agli dafa DNS server se dobara poochhe.
- **Kahan chalani hai:** CMD ya PowerShell. Admin ki zaroorat nahi.
- **Notes:** DNS lab mein record badalne ke baad bhi purana jawab aaye to yeh chalayein.

### Check karna ke doosra computer jawab deta hai
- **Command:**
  ```
  ping 192.168.0.102
  ```
- **Kya karti hai:** 4 chhote test messages bhejta hai. "Reply from..." ka matlab doosra computer pohanch mein hai.
- **Kahan chalani hai:** CMD ya PowerShell. Admin ki zaroorat nahi.
- **Notes:** "Request timed out" aksar is liye hota hai ke doosre server ki firewall ping block kar rahi hai (Lab 02 yaad karein). `ping -t` lagatar ping karta hai, Ctrl + C se rokein.

### Doosre computer tak ka raasta dekhna
- **Command:**
  ```
  tracert 8.8.8.8
  ```
- **Kya karti hai:** Raaste mein har router (hop) ki list dikhata hai jis se traffic guzarta hai.
- **Kahan chalani hai:** CMD ya PowerShell. Admin ki zaroorat nahi.
- **Notes:** Pata chalta hai connection *kahan* toot raha hai.

### DNS se naam poochna
- **Command:**
  ```
  nslookup google.com
  nslookup server2022.wintel.local
  ```
- **Kya karti hai:** DNS server se poochta hai "is naam ka IP kya hai?" aur batata hai kis DNS server ne jawab diya.
- **Kahan chalani hai:** CMD ya PowerShell. Admin ki zaroorat nahi.
- **Notes:** DNS lab ka asal test. PowerShell version: `Resolve-DnsName google.com`

### Khule connections aur ports dekhna
- **Command:**
  ```
  netstat -ano
  ```
- **Kya karti hai:** Connections aur listening ports dikhata hai. `-a` sab, `-n` naam ki jagah numbers, `-o` process ID (PID).
- **Kahan chalani hai:** CMD ya PowerShell. Admin ki zaroorat nahi.
- **Notes:** Koi port dhoondna: `netstat -ano | findstr :3389` (3389 = Remote Desktop).

### Doosre server ka port test karna
- **Command:**
  ```
  Test-NetConnection 192.168.0.102 -Port 3389
  ```
- **Kya karti hai:** Ping jaisa, magar yeh bhi check karta hai ke koi khaas port khula hai. `TcpTestSucceeded : True` dekhein.
- **Kahan chalani hai:** PowerShell. Admin ki zaroorat nahi.
- **Notes:** Chhota naam: `tnc 192.168.0.102 -Port 3389`. Aam ports: 53 DNS, 80 HTTP, 443 HTTPS, 445 file share, 3389 RDP.

### IP addresses ki list (PowerShell)
- **Command:**
  ```
  Get-NetIPAddress -AddressFamily IPv4
  Get-NetIPConfiguration
  ```
- **Kya karti hai:** `ipconfig` ka PowerShell tareeqa. `Get-NetIPConfiguration` gateway aur DNS bhi dikhata hai.
- **Kahan chalani hai:** PowerShell. Admin ki zaroorat nahi.
- **Notes:** Network adapters ki list: `Get-NetAdapter`

### Network Connections window kholna
- **Command:**
  ```
  ncpa.cpl
  ```
- **Kya karti hai:** Seedha adapters ki list kholta hai, jahan right-click > Properties > IPv4 se static IP lagate hain.
- **Kahan chalani hai:** Win + R, CMD ya PowerShell.
- **Notes:** Lab 02 wali screen tak pohanchne ka sab se tez tareeqa.

---

## Disk

### Disk Management kholna
- **Command:**
  ```
  diskmgmt.msc
  ```
- **Kya karti hai:** Disk Management window kholta hai (Lab 03): naye disks, partitions, drive letters.
- **Kahan chalani hai:** Win + R, CMD ya PowerShell. Admin chahiye (khud poochta hai).
- **Notes:** Shortcut: Win + X > Disk Management.

### Disks ki list
- **Command:**
  ```
  Get-Disk
  ```
- **Kya karti hai:** Har physical/virtual disk ka number, size aur partition style (GPT/MBR) dikhata hai.
- **Kahan chalani hai:** PowerShell as administrator.
- **Notes:** Naya disk initialize hone tak `RAW` aur `Offline` dikhata hai.

### Volumes aur free space ki list
- **Command:**
  ```
  Get-Volume
  ```
- **Kya karti hai:** Har drive letter, label, file system (NTFS) aur free space dikhata hai.
- **Kahan chalani hai:** PowerShell. Admin ki zaroorat nahi.
- **Notes:** Disk 1 ke partitions: `Get-Partition -DiskNumber 1`

### Drive mein errors check karna
- **Command:**
  ```
  chkdsk D:
  chkdsk D: /f
  ```
- **Kya karti hai:** `chkdsk D:` sirf check karta hai. `/f` errors theek bhi karta hai.
- **Kahan chalani hai:** CMD ya PowerShell as administrator.
- **Notes:** C: par `/f` Windows chalte waqt nahi chal sakta, is liye agle restart par chalane ka poochta hai. Bade disk par der lagti hai.

### Command line wala disk tool
- **Command:**
  ```
  diskpart
  list disk
  list volume
  exit
  ```
- **Kya karti hai:** DiskPart kholta hai, text wala Disk Management. `list disk` aur `list volume` safe hain (sirf dikhate hain).
- **Kahan chalani hai:** CMD as administrator.
- **Notes:** **Ehtiyaat:** `clean` ya `delete` jaisi commands data mita deti hain, wapas nahi aata. Class mein sirf `list` commands chalayein jab tak lab na kahe.

---

## Users and Groups

### Local Users and Groups kholna
- **Command:**
  ```
  lusrmgr.msc
  ```
- **Kya karti hai:** Lab 01 wali window kholta hai jahan users aur groups banate hain.
- **Kahan chalani hai:** Win + R. Admin chahiye.
- **Notes:** Domain Controller par yeh nahi chalta; wahan `dsa.msc` (Active Directory Users and Computers) use hota hai.

### Main kis naam se login hoon?
- **Command:**
  ```
  whoami
  whoami /groups
  ```
- **Kya karti hai:** `COMPUTER\username` dikhata hai. `/groups` batata hai aap kin groups mein hain.
- **Kahan chalani hai:** CMD ya PowerShell. Admin ki zaroorat nahi.
- **Notes:** Check karne ka tez tareeqa ke aap waqai Administrator hain.

### Users ki list / ek user dekhna
- **Command:**
  ```
  net user
  net user khalid
  ```
- **Kya karti hai:** `net user` local users ki list deta hai. Naam ke saath details: active hai ya nahi, last logon, groups.
- **Kahan chalani hai:** CMD ya PowerShell. Parhne ke liye admin nahi chahiye.
- **Notes:** User banana (admin): `net user ali /add *` (`*` password poochta hai taake screen par na dikhe).

### Groups aur member add karna
- **Command:**
  ```
  net localgroup
  net localgroup Administrators
  net localgroup "Network Team" ali /add
  ```
- **Kya karti hai:** Groups ki list, ek group ke members, aur user ko group mein add karna.
- **Kahan chalani hai:** CMD ya PowerShell. Add karne ke liye admin chahiye.
- **Notes:** Space wale group naam ko quotes mein likhein.

### PowerShell mein users aur groups
- **Command:**
  ```
  Get-LocalUser
  Get-LocalGroup
  Get-LocalGroupMember Administrators
  ```
- **Kya karti hai:** Upar wali commands ke PowerShell version, saaf columns ke saath (Name, Enabled, Description).
- **Kahan chalani hai:** PowerShell. Parhne ke liye admin nahi chahiye.

---

## System Info

### Computer ka naam
- **Command:**
  ```
  hostname
  ```
- **Kya karti hai:** Computer ka naam print karta hai (maslan WINSRVASNZ01).
- **Kahan chalani hai:** CMD ya PowerShell. Admin ki zaroorat nahi.
- **Notes:** Naam badalna (admin, phir restart): `Rename-Computer -NewName SRV2022 -Restart`

### System ki poori details
- **Command:**
  ```
  systeminfo
  ```
- **Kya karti hai:** Windows version, install date, last boot time, RAM, domain, hotfixes.
- **Kahan chalani hai:** CMD ya PowerShell. Admin ki zaroorat nahi.
- **Notes:** Sirf OS wali lines: `systeminfo | findstr /B /C:"OS"`

### Windows version (jaldi)
- **Command:**
  ```
  winver
  ```
- **Kya karti hai:** Chhoti window jis mein Windows edition aur build number hota hai.
- **Kahan chalani hai:** Win + R.

### Restart / band karna
- **Command:**
  ```
  shutdown /r /t 0
  shutdown /s /t 0
  ```
- **Kya karti hai:** `/r` restart, `/s` band, `/t 0` matlab 0 seconds intezaar.
- **Kahan chalani hai:** CMD ya PowerShell.
- **Notes:** PowerShell: `Restart-Computer` / `Stop-Computer`. Agar koi aur abhi login hai to `-Force` lagayen (`Stop-Computer -Force`). Yeh **VM ke andar** chalayen: yeh Windows ka saaf shutdown hai, VMware ke *Power Off* se behtar (woh plug kheenchne jaisa hai).

### Time zone check karna aur theek karna
- **Command:**
  ```
  Get-TimeZone
  Get-Date
  Set-TimeZone -Id "Central Standard Time"
  ```
- **Kya karti hai:** `Get-TimeZone` zone dikhati hai, `Get-Date` tareekh aur waqt, `Set-TimeZone` zone badalti hai.
- **Kahan chalani hai:** PowerShell. `Set-TimeZone` ke liye **admin** chahiye.
- **Wazahat:** `-Id` zone ka Windows wala naam hai. Central = `(UTC-06:00) Central Time (US & Canada)`. Saare naam: `Get-TimeZone -ListAvailable`.
- **Notes:** GUI: `timedate.cpl` → Change time zone. Saare servers ka waqt ek jaisa hona chahiye: leases, logs aur baad mein **Active Directory** is par chalte hain (AD mein clocks 5 minute se zyada mukhtalif hon to login fail). Mujhe pata chala 2025 do ghante peeche tha kyun ke uske lease times 2022 se match nahi kar rahe the (Lab 06).

### Chalte hue programs
- **Command:**
  ```
  tasklist
  taskkill /PID 1234 /F
  ```
- **Kya karti hai:** `tasklist` chalte programs ki list PID ke saath. `taskkill` PID se program zabardasti band karta hai.
- **Kahan chalani hai:** CMD ya PowerShell. Band karne ke liye admin chahiye ho sakta hai.
- **Notes:** PowerShell: `Get-Process`. `netstat -ano` wale PID se milayein to pata chalta hai kaunsa program port use kar raha hai.

---

## Services

### Services window kholna
- **Command:**
  ```
  services.msc
  ```
- **Kya karti hai:** Sab background services ki list (DNS Server, DHCP Server...) Start/Stop buttons ke saath.
- **Kahan chalani hai:** Win + R.

### Service check, start, restart karna
- **Command:**
  ```
  Get-Service DNS
  Restart-Service DNS
  Get-Service | Where-Object Status -eq Running
  ```
- **Kya karti hai:** Batata hai service Running hai ya Stopped, aur restart karta hai. Aakhri line sirf chalti services dikhati hai.
- **Kahan chalani hai:** PowerShell as administrator (start/stop ke liye).
- **Notes:** Service naam: `DNS` (DNS Server), `DHCPServer` (DHCP Server). CMD version: `sc query DNS`, `net stop DNS`, `net start DNS`.

---

## DNS Server

Lab 07 (DNS) ki commands. DNS server par **PowerShell (administrator)** mein chalayen.

### Server ka DNS kisi IP par set karna
- **Command:**
  ```
  Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.0.101
  ```
- **Kya karti hai:** Wahi jo `ncpa.cpl` > IPv4 > Preferred DNS server.
- **Kahan chalani hai:** PowerShell (admin).
- **Wazahat:** `-InterfaceAlias` = network card ka naam (`Get-NetAdapter` se dekhein). Preferred + alternate ke liye do IPs: `-ServerAddresses 192.168.0.102,192.168.0.101`.
- **Notes:** `ipconfig /all` se check karein (*DNS Servers* dekhein).

### DNS Server role install karna / check karna
- **Command:**
  ```
  Install-WindowsFeature DNS -IncludeManagementTools
  Get-WindowsFeature DNS
  ```
- **Kya karti hai:** DNS install karti hai (Add Roles and Features > DNS Server jaisa). `Get-WindowsFeature` batati hai install hai ya nahi.
- **Kahan chalani hai:** PowerShell (admin).
- **Wazahat:** `-IncludeManagementTools` DNS Manager console (`dnsmgmt.msc`) bhi daalta hai. Result mein `[X]` = installed, `[ ]` = install nahi.
- **Notes:** Hatane ke liye: `Uninstall-WindowsFeature DNS -IncludeManagementTools`.

### Primary zone banana (forward aur reverse)
- **Command:**
  ```
  Add-DnsServerPrimaryZone -Name "asnetworkzone.com" -ZoneFile "asnetworkzone.com.dns" -DynamicUpdate NonsecureAndSecure
  Add-DnsServerPrimaryZone -NetworkId "192.168.0.0/24" -ZoneFile "0.168.192.in-addr.arpa.dns" -DynamicUpdate NonsecureAndSecure
  ```
- **Kya karti hai:** Pehli line = forward lookup zone (naam → IP). Doosri line = reverse lookup zone (IP → naam).
- **Kahan chalani hai:** PowerShell (admin), primary DNS server par.
- **Wazahat:** `-DynamicUpdate NonsecureAndSecure` = wizard ka beech wala option (teacher ka choice).
- **Notes:** Saare zones ki list: `Get-DnsServerZone`.

### Zone file dekhna (asal phone book)
- **Command:**
  ```
  Get-ChildItem C:\Windows\System32\dns
  Get-Content C:\Windows\System32\dns\asnetworkzone.com.dns
  ```
- **Kya karti hai:** DNS folder ki list, phir zone file text mein (SOA, NS aur records).
- **Kahan chalani hai:** PowerShell (admin).
- **Notes:** `.dns` file ki copy kahin rakh lein = zone ka backup.

### A record (PTR ke saath) banana / records ki list
- **Command:**
  ```
  Add-DnsServerResourceRecordA -ZoneName "asnetworkzone.com" -Name "WinSrvAsNZ02" -IPv4Address 192.168.0.102 -CreatePtr
  Get-DnsServerResourceRecord -ZoneName "asnetworkzone.com"
  ```
- **Kya karti hai:** Naam → IP record banati hai, aur `-CreatePtr` reverse zone mein IP → naam record bhi bana deta hai.
- **Kahan chalani hai:** PowerShell (admin), primary par.
- **Notes:** Reverse zone pehle se hona chahiye, warna PTR wala hissa fail hoga.

### DNS test karna
- **Command:**
  ```
  nslookup WinSrvAsNZ02
  nslookup 192.168.0.103
  Resolve-DnsName WinSrvAsNZ02
  ```
- **Kya karti hai:** Naam → IP aur IP → naam. `nslookup` ki pehli lines batati hain **kis DNS server** ne jawab diya.
- **Kahan chalani hai:** CMD ya PowerShell.
- **Notes:** Seedha ek server se poochna: `nslookup WinSrvAsNZ01 192.168.0.102`. Poora study note: Lab 07, Step 5.

---


## DHCP Server

Lab 06 (2025 par DHCP) ki commands. DHCP server par **PowerShell (administrator)** mein chalayen.

### DHCP Server role install / remove karna
- **Command:**
  ```
  Install-WindowsFeature DHCP -IncludeManagementTools
  Get-WindowsFeature DHCP*
  Uninstall-WindowsFeature DHCP -IncludeManagementTools -Restart
  ```
- **Kya karti hai:** DHCP install karti hai (Add Roles and Features jaisa), check karti hai (`[X]` = installed), hatati hai.
- **Kahan chalani hai:** PowerShell (admin).
- **Notes:** `-IncludeManagementTools` DHCP console (`dhcpmgmt.msc`) bhi deta hai.

### Setup mukammal karna (peela flag)
- **Command:**
  ```
  Add-DhcpServerSecurityGroup
  Restart-Service DHCPServer
  Get-Service DHCPServer
  ```
- **Kya karti hai:** **DHCP Administrators** aur **DHCP Users** groups banati hai, service restart karti hai, check karti hai ke **Running** hai.
- **Kahan chalani hai:** PowerShell (admin).
- **Notes:** Server Manager flag → Complete DHCP configuration → Commit jaisa. Domain mein server ko AD mein **authorize** bhi karte hain; workgroup mein zaroorat nahi.

### Exclusions aur options ke saath scope banana
- **Command:**
  ```
  Add-DhcpServerv4Scope -Name "ASNetworkZone Lab" -StartRange 192.168.0.1 -EndRange 192.168.0.254 -SubnetMask 255.255.255.0 -LeaseDuration 0.09:00:00 -State Active
  Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.1 -EndRange 192.168.0.20
  Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.101 -EndRange 192.168.0.103
  Set-DhcpServerv4OptionValue -ScopeId 192.168.0.0 -Router 192.168.0.1 -DnsServer 192.168.0.101,192.168.0.102 -DnsDomain asnetworkzone.com
  ```
- **Kya karti hai:** New Scope wizard jaisa: range, exclusions, lease, gateway (003), DNS (006), domain (015).
- **Kahan chalani hai:** PowerShell (admin), DHCP server par.
- **Wazahat:** `0.09:00:00` = 0 din, 9 ghante. `-ScopeId` = network address (`192.168.0.0`).
- **Notes:** Agar scope pehle se hai to na chalayen (error). Scope delete: `Remove-DhcpServerv4Scope -ScopeId 192.168.0.0 -Force`.

### Scope, exclusions, options aur leases check karna
- **Command:**
  ```
  Get-DhcpServerv4Scope
  Get-DhcpServerv4ExclusionRange
  Get-DhcpServerv4OptionValue -ScopeId 192.168.0.0
  Get-DhcpServerv4Lease -ScopeId 192.168.0.0
  ```
- **Kya karti hai:** Scope (State Active?), excluded ranges, options (3, 6, 15, 51) aur kis PC ne kaunsa IP liya, dikhati hai.
- **Kahan chalani hai:** PowerShell (admin).
- **Notes:** Option **51** = lease seconds mein (9 ghante = 32400). Client par `ipconfig /all` **DHCP Server** aur **Lease Obtained / Expires** dikhata hai.

---

## Firewall

### Firewall settings kholna
- **Command:**
  ```
  wf.msc
  firewall.cpl
  ```
- **Kya karti hai:** `wf.msc` Advanced Security wali firewall kholta hai (inbound/outbound rules). `firewall.cpl` simple on/off page kholta hai.
- **Kahan chalani hai:** Win + R. Badlav ke liye admin chahiye.

### Firewall band kiye baghair ping allow karna
- **Command:**
  ```
  New-NetFirewallRule -DisplayName "Allow ICMPv4 Ping" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
  ```
- **Kya karti hai:** Wohi "allow ping" rule banata hai jo Lab 02 mein haath se banaya tha.
- **Kahan chalani hai:** PowerShell as administrator.
- **Notes:** Server par firewall poori band kabhi na karein (Lab 02 ka sabaq). Status check: `Get-NetFirewallProfile | Select Name, Enabled`

---

## Quick Shortcuts (.msc aur mazeed)

Yeh **Win + R** (ya CMD/PowerShell) mein likhein to tool seedha khulta hai.

| Yeh likhein | Kya khulta hai |
|---|---|
| `servermanager` | Server Manager |
| `compmgmt.msc` | Computer Management (disks, users, services ek jagah) |
| `diskmgmt.msc` | Disk Management |
| `lusrmgr.msc` | Local Users and Groups |
| `services.msc` | Services |
| `eventvwr.msc` | Event Viewer (errors ke logs) |
| `dnsmgmt.msc` | DNS Manager (DNS role install hone ke baad) |
| `dhcpmgmt.msc` | DHCP Manager (DHCP role install hone ke baad) |
| `dsa.msc` | Active Directory Users and Computers (DC par) |
| `ncpa.cpl` | Network Connections |
| `wf.msc` | Firewall with Advanced Security |
| `sysdm.cpl` | System Properties (computer naam, domain, Remote Desktop) |
| `taskmgr` | Task Manager |
| `control` | Control Panel |
| `mstsc` | Remote Desktop Connection |
| `sconfig` | Server Configuration menu (Windows Server, CMD/PowerShell mein) |
