# Lab 07: Teen servers par DNS (primary, secondary, stub + DNSSEC)

**Zabaan (Language):** [English](../English/Lab-DNS-Primary-Secondary-Stub.md) | Roman Urdu

> **Note:** Button aur menu ke naam English mein hi likhe gaye hain, kyun ke screen par aap ko English mein hi nazar aayenge.

Day 05 ki class mein mere teacher (Vergank Panchal) ne hamare teen servers par DNS banaya. Main yeh karna bhool gaya tha, is liye is lab mein main bilkul usi tarah banata hoon: **2019 = primary**, **2022 = secondary**, **2025 = stub**, sab zone **asnetworkzone.com** ke liye, aur phir zone ko **DNSSEC** se mehfooz karta hoon.

[← Sab labs](../../README.md) · Lab 07 · Class notes: [Day 05 DNS](../../../Day-05-Installation-Configuration-DNS/Class-notes/Wintel-day-05-11-29-26-ur.md) · Aagay: [Lab 06 Step 5 (DHCP scope)](../../Lab-06-Move-DHCP-to-2025/Roman-Urdu/Lab-Move-DHCP-to-2025-ur.md) ko DNS setting ke liye yeh lab chahiye

> 🔄 **Jari hai** (Dec 12, 2026 ko shuru). Mere screenshots aur ghaltiyan har step mein saath saath daali ja rahi hain.

## 🗺 Naqsha (poori lab ek page par)

![Lab 07 roadmap poster](../Lab-07-Roadmap-Poster-ur.png)

## ✅ Meri progress

- [x] Step 0: Shuru se pehle (git pull, snapshots, host names check, 2025 ka naam badalna)
- [x] Step 1: 2019 (.101) par DNS Server role install
- [x] Step 2: Forward lookup zone `asnetworkzone.com`
- [x] Step 3: Reverse lookup zone `192.168.0`
- [x] Step 4: Teeno servers ke A records + PTR records
- [x] Step 5: DNS suffix + `nslookup` se test
- [x] Step 6: .102 aur .103 ko zone transfer ki ijazat
- [x] Step 7: 2022 (.102) par secondary zone
- [x] Step 8: 2025 (.103) par stub zone
- [x] Step 9: DNSSEC: zone sign karna
- [ ] Aakhir: git commit + push, DHCP ko DNS IPs batana

## DNS ek minute mein

**DNS = Domain Name System.** Yeh network ki **phone book** hai. Insaan **naam** yaad rakhte hain (`WinSrvAsNZ02`), computer **IP address** se baat karte hain (`192.168.0.102`). DNS ek ko doosre mein badalta hai. Yeh **port 53** par chalta hai.

| Lafz | Aasaan matlab |
| --- | --- |
| **Zone** | DNS server ke andar ek "phone book", ek domain ke liye. Hamara: `asnetworkzone.com`. |
| **Forward lookup zone** | Naam → IP. ("WinSrvAsNZ02 ka number kya hai?") |
| **Reverse lookup zone** | IP → naam. ("192.168.0.102 kis ka number hai?") |
| **A record** | Forward zone ki ek line: naam → IPv4. |
| **PTR record** | Reverse zone ki ek line: IP → naam. |
| **FQDN** | Poora naam = host name + domain: `WinSrvAsNZ02.asnetworkzone.com`. |
| **Primary zone** | Asal copy. Parhna **aur** likhna. Records sirf yahin bante hain. |
| **Secondary zone** | Poori **read-only** copy, primary se copy hoti hai. Primary band ho to backup. |
| **Stub zone** | Chhota sa zone jo sirf yeh jaanta hai ke zone **kin servers** par hai (SOA, NS, A records). Jawab unse poochta hai. |
| **Zone transfer** | Primary ka zone ki copy doosre DNS server ko bhejna. |
| **DNSSEC** | Har record par **digital signature** lagata hai taake naqli jawab pakra jaye. (Yeh sign karta hai, encrypt **nahi** karta.) |

## Plan (bilkul teacher wala)

| Host name | VM | IP | Preferred DNS | Alternate DNS | DNS role |
| --- | --- | --- | --- | --- | --- |
| **WinSrvAsNZ01** | Windows Server 2019 | `192.168.0.101` | `192.168.0.101` (khud) | – | **Primary** |
| **WinSrvAsNZ02** | Windows Server 2022 | `192.168.0.102` | `192.168.0.102` (khud) | `192.168.0.101` | **Secondary** |
| **WinSrvAsNZ03** | Windows Server 2025 | `192.168.0.103` | `192.168.0.103` (khud) | `192.168.0.101` | **Stub** |

Teeno par mask `255.255.255.0`, gateway `192.168.0.1` (Lab 02 se koi tabdeeli nahi). Zone: **asnetworkzone.com**.

> 💡 **Har DNS server pehle khud ko kyun point karta hai?** Jab server par DNS chal raha ho to woh khud apni sab se achhi phone book hai. **Alternate** primary (.101) hai, agar apna DNS jawab na de sake.

---

> 🖱 + 💻 **Har step mein do tareeqe:** number wale GUI steps teacher ka tareeqa hain. Har step ke neeche **💻 PowerShell way** wahi kaam commands se dikhata hai. Pehle GUI karein, phir commands parhein (ya try karein) taake dono seekh jayen.

## Step 0 — Shuru se pehle

**0a. Git: taaza notes lein.** Laptop par PowerShell kholein:

```powershell
cd D:\Linux\Vergank
git pull
```

**0b. Teeno VMs ka snapshot.** VMware mein har VM ke liye: **VM → Snapshot → Take Snapshot** → naam `before-DNS`. Snapshot ek **save point** hai: kuch ghalat ho jaye to isi lamhe par wapas ja sakte hain.

**0c. Har server ka naam check karein.** Har VM par PowerShell khol kar likhein:

```powershell
hostname
ipconfig /all
```

**Host Name** likh lein aur check karein ke IP upar wale plan jaisa hai.

**0d. 2025 ka naam badlein (sirf agar zaroorat ho).** Mere 2025 ka naam **WINSRVASZ03** hai ("N" nahi). Teacher ka **WinSrvAsNZ03** hai. DNS mein naam record se bilkul milna chahiye, is liye main DNS records banane se **pehle** naam badalta hoon. 2025 par PowerShell (Admin):

```powershell
Rename-Computer -NewName "WinSrvAsNZ03" -Restart
```

VM restart hoga. Wapas aane par dobara `hostname` chalayen: `WINSRVASNZ03` aana chahiye.

> 💡 Windows naam BARE harfon mein dikhata hai (`WINSRVASNZ03`), aur DNS chhote-bare harfon mein farq nahi karta. `WinSrvAsNZ03` aur `WINSRVASNZ03` **ek hi** naam hain.

> 💡 Naam badalne se Lab 06 mein 2025 par lagaya gaya DHCP role kharab nahi hota, aur IP bhi nahi badalta.

### 📸 Maine kya kiya (Dec 12, 2026)

**1. 2019 par `ipconfig /all`.** Host Name **WINSRVASNZ01** ✅, DHCP Enabled: **No** (static), IPv4 `192.168.0.101`, gateway `192.168.0.1`. **DNS Servers: `192.168.0.1`** (gateway). Yeh "pehle" wali tasveer hai: 2019 abhi DNS server nahi. **Primary Dns Suffix** khaali hai: Step 5 mein bharenge.

![ipconfig before DNS](../screenshots/01-2019-ipconfig-before-dns-0-1.png)

**2. System window:** Computer name **WINSRVASNZ01**, Workgroup **WORKGROUP** (domain nahi). **Change settings** link par baad mein DNS suffix lagega.

![System: computer name](../screenshots/02-2019-system-name-winsrvasnz01.png)

---

## Step 1 — 2019 (.101) par DNS Server role install

**1a. 2019 ka DNS khud ki taraf.** `Win+R` → `ncpa.cpl` → **Ethernet0** par right-click → **Properties** → **Internet Protocol Version 4 (TCP/IPv4)** → **Properties** → **Preferred DNS server: `192.168.0.101`** → OK → Close.

**1b. Role install karein:**

1. **Server Manager → Manage → Add Roles and Features** → Next.
2. **Role-based or feature-based installation** → Next.
3. **Server Selection:** check karein ke **WINSRVASNZ01** aur **192.168.0.101** nazar aa raha hai → Next.
4. **DNS Server** tick → popup → **Add Features** → Next.
5. **Features:** kuch na badlein → Next → DNS Server page → Next.
6. **Restart the destination server automatically if required** tick → **Install** → intezar → **Close**.

**Aap ko nazar aana chahiye:** Server Manager ke left menu mein **DNS**. `Win+R` → `dnsmgmt.msc` se DNS Manager khulta hai, chaar folders ke saath: **Forward Lookup Zones, Reverse Lookup Zones, Trust Points, Conditional Forwarders**.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.0.101
Install-WindowsFeature DNS -IncludeManagementTools
```
</details>

### 📸 Maine kya kiya (Dec 12, 2026)

**1a. IPv4 properties:** IP, mask aur gateway wahi. **Preferred DNS server: `192.168.0.101`** (2019 khud), Alternate khaali. → OK.

![Preferred DNS 192.168.0.101](../screenshots/03-2019-ipv4-preferred-dns-101.png)

**1b se pehle: ek check.** Maine dobara `ipconfig /all` chalaya: **DNS Servers `192.168.0.1` se `192.168.0.101` ho gaya** ✅. (Upar wala hissa pehle, neeche wala baad mein.)

![ipconfig: DNS ab 192.168.0.101](../screenshots/04-2019-ipconfig-dns-now-101.png)

> 💡 **Snapshot note:** main apne 2019 VM ki **copy** par kaam kar raha hoon, is liye asal VM mehfooz hai. Copy bhi snapshot ki tarah save point hai.

**1b. Install wizard:**

**Installation Type:** **Role-based or feature-based installation**. (Doosra option Remote Desktop Services ke liye hai, baad ka topic.)

![Installation type](../screenshots/05-wizard-installation-type.png)

**Server Selection:** **WINSRVASNZ01, 192.168.0.101, Windows Server 2019 Datacenter**. Naam aur IP dono nazar aa rahe hain, matlab sahi server ✅.

![Server selection](../screenshots/06-wizard-server-selection-101.png)

**Server Roles:** **DNS Server** mil gaya (abhi tick nahi). **DHCP Server** bhi khaali hai, kyun ke Lab 06 mein maine 2019 se DHCP hata diya tha.

![DNS Server tick nahi](../screenshots/07-server-roles-dns-unticked.png)

**Popup:** "Add features that are required for DNS Server?" → **DNS Server Tools**, **Include management tools** tick. Yeh console (`dnsmgmt.msc`) hai. → **Add Features**.

![Add features popup](../screenshots/08-add-features-dns-tools-popup.png)

**DNS Server tick ho gaya** ✅. Left par naya page **DNS Server** aa gaya.

![DNS Server tick](../screenshots/09-server-roles-dns-ticked.png)

**Features:** kuch nahi badla → Next.

![Features](../screenshots/10-features-no-change.png)

**DNS Server info page:** kehta hai DNS **Active Directory** aur **DHCP** ke saath mil kar kaam karta hai. Abhi AD nahi, bas parh kar → Next.

![DNS Server info](../screenshots/11-dns-server-info-page.png)

**Confirmation:** **Restart automatically if required** tick. List: DNS Server + DNS Server Tools → **Install**.

![Confirm](../screenshots/12-confirm-auto-restart.png)

**Install ho raha hai…**

![Installation progress](../screenshots/13-installation-progress.png)

**Installation succeeded on WINSRVASNZ01** ✅ → Close. (Restart ki zaroorat nahi padi.)

![Installation succeeded](../screenshots/14-installation-succeeded.png)

**`dnsmgmt.msc`:** DNS Manager khul gaya. **WINSRVASNZ01** ke neeche 4 folders: **Forward Lookup Zones, Reverse Lookup Zones, Trust Points, Conditional Forwarders**. Right par 2 aur cheezen: **Root Hints** (internet ke sab se ooper wale DNS servers ke pate) aur **Forwarders** (jo sawal yeh server khud na jaane, woh kahan bheje). Is lab mein inhen nahi chhoote.

![DNS Manager](../screenshots/15-dns-manager-four-folders.png)

**PowerShell check:** `Get-WindowsFeature DNS` → **[X] DNS Server … Installed** ✅. `[X]` = installed, `[ ]` = install nahi.

![Get-WindowsFeature DNS](../screenshots/16-get-windowsfeature-dns-installed.png)

---

## Step 2 — Forward lookup zone (naam → IP)

2019 par `dnsmgmt.msc` mein:

1. **Forward Lookup Zones** par right-click → **New Zone…** → Next.
2. **Zone Type: Primary zone.** **Store the zone in Active Directory** wala box **grey** hai. Yeh theek hai: abhi Active Directory nahi hai. → Next.
3. **Zone name:** `asnetworkzone.com` → Next.
4. **Zone File:** **Create a new file with this file name** → `asnetworkzone.com.dns` (yeh `C:\Windows\System32\dns` mein save hoti hai) → Next.
5. **Dynamic Update:** **Allow both nonsecure and secure dynamic updates** (teacher ka choice; warning aayegi, lab ke liye theek hai) → Next → **Finish**.

**Aap ko nazar aana chahiye:** Forward Lookup Zones ke neeche `asnetworkzone.com`, andar pehle se do records: **SOA** aur **NS**.

> 💡 **Dynamic update** ka matlab: computers apna A record **khud** bana sakte hain. "Allow only secure" grey hai kyun ke us ke liye Active Directory chahiye.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Add-DnsServerPrimaryZone -Name "asnetworkzone.com" -ZoneFile "asnetworkzone.com.dns" -DynamicUpdate NonsecureAndSecure
```
</details>

### 📸 Maine kya kiya (Dec 12, 2026)

**1. New Zone Wizard: Welcome** → Next. (Phir **Zone Type: Primary zone**; AD wala box grey hai kyun ke Active Directory nahi.)

![New Zone Wizard](../screenshots/17-new-zone-welcome.png)

**2. Zone name:** `asnetworkzone.com`. Yaad rahe: zone ka naam **domain** hai, server ka naam nahi.

![Zone name](../screenshots/18-zone-name-asnetworkzone.png)

**3. Zone File:** **Create a new file** → `asnetworkzone.com.dns`. "Use this existing file" ke neeche folder likha hai: `%SystemRoot%\system32\dns` = **`C:\Windows\System32\dns`**.

![Zone file](../screenshots/19-zone-file-new.png)

**4. Dynamic Update:** **beech wala** option, teacher ki tarah: **Allow both nonsecure and secure dynamic updates**. Peela ⚠️ khabardar karta hai ke koi bhi computer records badal sakta hai. Lab ke liye theek, company ke liye nahi. Pehla option grey hai (Active Directory chahiye).

![Dynamic update](../screenshots/20-dynamic-update-middle.png)

**5. Summary:** Name asnetworkzone.com · Type **Standard Primary** · Lookup type **Forward** · File asnetworkzone.com.dns → **Finish**.

![Completing](../screenshots/21-completing-forward-zone.png)

**6. Zone ban gaya:** Type **Standard Primary**, Status **Running**, DNSSEC Status **Not Signed** (Step 9 mein sign karenge).

![Zone ban gaya](../screenshots/22-forward-zone-standard-primary.png)

**7. Zone ke andar:** Windows ke banaye 2 records: **SOA** (Start of Authority: zone ki settings, serial number `[1]`, primary server `winsrvasnz01.`) aur **NS** (Name Server: yeh zone kaun serve karta hai). Server abhi `winsrvasnz01.` dikh raha hai, domain ke baghair: Step 5 ke DNS suffix ke baad poora naam ban jayega.

![SOA aur NS](../screenshots/23-forward-zone-soa-ns.png)

**Zone file kahan hai?** `C:\Windows\System32\dns\asnetworkzone.com.dns`. Yeh saada text file hai: zone ka database. Is ki copy bana kar **backup** rakh sakte hain. PowerShell mein dekhne ke liye:

```powershell
Get-ChildItem C:\Windows\System32\dns
Get-Content C:\Windows\System32\dns\asnetworkzone.com.dns
```

**Maine kya dekha:** `dns` folder mein `asnetworkzone.com.dns` (mera zone), `CACHE.DNS` (Root Hints ki list), `TrustAnchors.dns` (DNSSEC ke liye) aur `backup` folder. Zone file ke andar: **SOA** line, **serial number 1**, **refresh 900** second (15 min: secondary kitni dair baad tabdeeli check kare), **retry 600** (10 min: check fail ho to dobara), **expire 86400** (1 din: itni dair primary na mile to secondary jawab dena band kar de), **default TTL 3600** (1 ghanta: doosre jawab kitni dair yaad rakhen). Phir **NS** line, aur "Zone records" abhi khaali: A records Step 4 mein.

![Zone file contents](../screenshots/24-zone-file-contents-powershell.png)

---

## Step 3 — Reverse lookup zone (IP → naam)

1. **Reverse Lookup Zones** par right-click → **New Zone…** → Next → **Primary zone** → Next.
2. **IPv4 Reverse Lookup Zone** → Next.
3. **Network ID:** `192.168.0` → Next. Windows zone ka naam **`0.168.192.in-addr.arpa`** rakhta hai (IP ulta likha hua; reverse zones aise hi kaam karte hain).
4. Diya gaya file name rehne dein → Next.
5. **Allow both nonsecure and secure dynamic updates** → Next → **Finish**.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Add-DnsServerPrimaryZone -NetworkId "192.168.0.0/24" -ZoneFile "0.168.192.in-addr.arpa.dns" -DynamicUpdate NonsecureAndSecure
```
</details>

### 📸 Maine kya kiya (Dec 13, 2026)

**1. Reverse Lookup Zones par right-click → New Zone…**

![New Zone menu](../screenshots/25-reverse-new-zone-menu.png)

**2. Welcome** → Next.

![Welcome](../screenshots/26-reverse-wizard-welcome.png)

**3. Zone Type: Primary zone.** Yeh page baaqi do types bhi samjhata hai: **Secondary** = doosre server se copy (load balance + fault tolerance), **Stub** = sirf NS, SOA aur glue A records. AD box grey hai (domain controller nahi).

![Zone type](../screenshots/27-reverse-zone-type-primary.png)

**4. IPv4 Reverse Lookup Zone** → Next.

![IPv4](../screenshots/28-reverse-ipv4.png)

**5. ❌ Meri ghalti: Network ID `198.168.0`**, `192.168.0` ki bajaye. Wahi typo jo Lab 02 mein kiya tha (198 vs 192)! Neeche zone ka naam bhi yehi dikhata hai: `0.168.198.in-addr.arpa`. Maine dhyan nahi diya aur Next daba diya.

![Ghalti: 198](../screenshots/29-mistake-network-id-198.png)

**6. Zone file:** `0.168.198.in-addr.arpa.dns`: phir ghalat number.

![Zone file 198](../screenshots/30-mistake-zone-file-198.png)

**7. Dynamic update:** beech wala option (sahi).

![Dynamic update](../screenshots/31-reverse-dynamic-update-middle.png)

**8. Summary:** Name `0.168.198.in-addr.arpa`, Standard Primary, Reverse. → Finish.

![Summary 198](../screenshots/32-mistake-completing-198.png)

**9. Ghalat zone ban gaya:** `0.168.198.in-addr.arpa`. Chalta hai, magar yeh network `198.168.0.x` ke liye hai, aur hamare servers `192.168.0.x` par hain. Is liye .101/.102/.103 ke PTR records is mein nahi ja sakte, aur `nslookup 192.168.0.103` fail hoga.

![Ghalat zone](../screenshots/33-mistake-zone-0-168-198-created.png)

> 💡 **Sabaq:** Next dabane se pehle neeche wizard ka banaya **zone name** parhein. Ulta parhein: `0.168.198` → `198.168.0`. Kya yeh mera network hai?

**Hal:** ghalat zone delete karein aur `192.168.0` ke saath dobara banayen.

1. `0.168.198.in-addr.arpa` par right-click → **Delete** → **Yes**.
2. Step 3 dobara, Network ID **`192.168.0`**. Zone **`0.168.192.in-addr.arpa`** hona chahiye.

```powershell
Remove-DnsServerZone -Name "0.168.198.in-addr.arpa" -Force
Add-DnsServerPrimaryZone -NetworkId "192.168.0.0/24" -ZoneFile "0.168.192.in-addr.arpa.dns" -DynamicUpdate NonsecureAndSecure
```

**10. Theek ho gaya ✅** Ghalat zone delete kiya aur wizard dobara chalaya. Network ID **`192.168.0`**, neeche zone ka naam **`0.168.192.in-addr.arpa`**: ulta = 192.168.0 ✅.

![Theek: 192](../screenshots/34-fixed-network-id-192.png)

**11. Sahi zone:** Reverse Lookup Zones mein sirf `0.168.192.in-addr.arpa`, andar SOA aur NS. 198 wala zone chala gaya.

![Sahi zone](../screenshots/35-fixed-zone-0-168-192.png)

---

## Step 4 — A records + PTR records

1. **asnetworkzone.com** (forward zone) par right-click → **New Host (A or AAAA)…**
2. **Name:** `WinSrvAsNZ01` · **IP address:** `192.168.0.101` · **Create associated pointer (PTR) record** tick → **Add Host** → OK.
3. Usi window mein `WinSrvAsNZ02` → `192.168.0.102` (PTR tick) → Add Host.
4. `WinSrvAsNZ03` → `192.168.0.103` (PTR tick) → Add Host → **Done**.
5. **Reverse zone** par click karke **F5** (refresh) dabayen.

**Aap ko nazar aana chahiye:** forward zone mein teen **Host (A)** records, aur reverse zone mein teen **Pointer (PTR)** records (pehle IP, phir naam).

> 💡 Agar 2019 ka apna A record pehle se mojood ho (dynamic update khud bana sakta hai), Windows kahega record mojood hai. Koi baat nahi: use chhor dein.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Add-DnsServerResourceRecordA -ZoneName "asnetworkzone.com" -Name "WinSrvAsNZ01" -IPv4Address 192.168.0.101 -CreatePtr
Add-DnsServerResourceRecordA -ZoneName "asnetworkzone.com" -Name "WinSrvAsNZ02" -IPv4Address 192.168.0.102 -CreatePtr
Add-DnsServerResourceRecordA -ZoneName "asnetworkzone.com" -Name "WinSrvAsNZ03" -IPv4Address 192.168.0.103 -CreatePtr
Get-DnsServerResourceRecord -ZoneName "asnetworkzone.com"
Get-DnsServerResourceRecord -ZoneName "0.168.192.in-addr.arpa"
```
</details>

### 📸 Maine kya kiya (Dec 13, 2026)

**1. asnetworkzone.com par right-click → New Host (A or AAAA)…** Menu mein baaqi record types bhi hain: **New Alias (CNAME)**, **New Mail Exchanger (MX)**, aur **DNSSEC** (Step 9).

![New Host menu](../screenshots/36-new-host-menu.png)

**2. WINSRVASNZ01**, PTR tick. FQDN box khud bhar jata hai: `WINSRVASNZ01.asnetworkzone.com.` ⚠️ Is screenshot mein IP box `192.168.0.1` dikha raha hai (gateway!). **Add Host** se pehle aakhri number hamesha check karein. Aakhri list mein `192.168.0.101` hai ✅.

![Host 01](../screenshots/37-new-host-01-ip-typing.png)

**3. "The host record WINSRVASNZ01.asnetworkzone.com was successfully created."** Window agle record ke liye khuli rehti hai.

![Host 01 ban gaya](../screenshots/38-host-01-created.png)

**4. WINSRVASZ02 → 192.168.0.102**, PTR tick.

![Host 02](../screenshots/39-new-host-02.png)

![Host 02 ban gaya](../screenshots/40-host-02-created.png)

**5. WINSRVASZ03 → 192.168.0.103**, PTR tick.

![Host 03](../screenshots/41-new-host-03.png)

![Host 03 ban gaya](../screenshots/42-host-03-created.png)

**6. Forward zone:** 3 **Host (A)** records: WINSRVASNZ01 → .101, WINSRVASZ02 → .102, WINSRVASZ03 → .103 ✅.

![3 A records](../screenshots/43-forward-zone-three-a-records.png)

**7. Reverse zone:** tick se bane 3 **Pointer (PTR)** records: 192.168.0.101 → WINSRVASNZ01.asnetworkzone.com, .102 → WINSRVASZ02…, .103 → WINSRVASZ03… ✅. SOA serial **[6]** ho gaya: har tabdeeli par barhta hai.

![3 PTR records](../screenshots/44-reverse-zone-three-ptr-records.png)

> 💡 **Naam:** maine **WINSRVASZ02** aur **WINSRVASZ03** ("N" ke baghair) use kiye, kyun ke yehi mere computers ke asal naam hain. Teacher ke WinSrvAsNZ02/03 hain. Usool: A record computer ke asal host name (`hostname`) se milna chahiye.

**8. Check:** 2022 par `hostname` = **WINSRVASZ02**, 2025 par = **WINSRVASZ03**. Dono mere A records se milte hain ✅. Is liye main apne naam **rakhta** hoon aur 2025 ka naam nahi badalta (Step 0d chhor diya).

![2022 hostname](../screenshots/45-2022-hostname-winsrvasz02.png)

![2025 hostname](../screenshots/46-2025-hostname-winsrvasz03.png)

---

## Step 5 — DNS suffix + nslookup se test

Hamare servers **workgroup** mein hain (domain nahi), is liye Windows ko pata nahi ke woh `asnetworkzone.com` ka hissa hain. **DNS suffix** yeh batata hai.

**5a. 2019 par suffix:** `Win+R` → `sysdm.cpl` → **Computer Name** tab → **Change…** → **More…** → **Primary DNS suffix of this computer:** `asnetworkzone.com` → OK → OK → OK → **restart**.

**5b. Test.** Restart ke baad 2019 par PowerShell:

```powershell
nslookup WinSrvAsNZ02
nslookup 192.168.0.103
```

**Kaise parhein:** pehli do lines (**Server / Address**) batati hain **kis DNS server ne jawab diya** (192.168.0.101 hona chahiye). Agli lines (**Name / Address**) jawab hain: FQDN aur IP.

**Aap ko nazar aana chahiye:** `WinSrvAsNZ02.asnetworkzone.com` → `192.168.0.102`, aur `192.168.0.103` → `WinSrvAsNZ03.asnetworkzone.com`.

> 💡 **Interview sawal:** "Kya aap ne kabhi DNS suffix lagaya? Kyun?" Jawab: taake workgroup mein rehne wale servers ko bhi poore domain naam (FQDN) milen.

> 💡 2022 aur 2025 par bhi yehi suffix lagana achha hai (Steps 7 aur 8 mein).

### 📸 Maine kya kiya (Dec 13, 2026)

**1. `sysdm.cpl` → Computer Name tab.** Full computer name **WINSRVASNZ01**, Workgroup **WORKGROUP**. → **Change…**

![System Properties](../screenshots/47-sysdm-computer-name-tab.png)

**2. More… → Primary DNS suffix of this computer: `asnetworkzone.com`** → OK.

![DNS suffix](../screenshots/48-dns-suffix-asnetworkzone.png)

**3. Maine 2019 ka naam bhi WINSRVASZ01 kar diya** ("N" ke baghair), taake teeno naam milen: ASZ01, ASZ02, ASZ03. Full computer name: `WINSRVASZ01.asnetworkzone.com`. Windows: "You must restart". → Restart.

![Naam ASZ01](../screenshots/49-mistake-name-changed-asz01-restart.png)

> 💡 **Sabaq:** server ka naam DNS records banane se **pehle** badlein. Maine Step 4 ke baad badla, is liye DNS mein purana naam WINSRVASNZ01 reh gaya. DNS record phone contact jaisa hai: dost naam badle to contact khud nahi badalta.

**4. Restart ke baad `ipconfig /all`:** Host Name **WINSRVASZ01**, **Primary Dns Suffix: asnetworkzone.com**, **DNS Suffix Search List: asnetworkzone.com** ✅ (ab chhote naamon ke saath `.asnetworkzone.com` khud lag jata hai).

![Rename ke baad ipconfig](../screenshots/50-ipconfig-winsrvasz01-suffix.png)

**5. 🎉 Dynamic update live!** DNS Manager (F5) mein naya record **winsrvasz01 → 192.168.0.101** khud aa gaya (chhote harf = Windows ne khud likha). **SOA** aur **NS** bhi **winsrvasz01.asnetworkzone.com** ho gaye (suffix ki wajah se poora naam). Purana **WINSRVASNZ01** abhi bhi tha.

![Dynamic update](../screenshots/51-dynamic-update-winsrvasz01-added.png)

**6. Safai:** **WINSRVASNZ01** par right-click → Delete (PTR ke saath). Ab: SOA, NS, winsrvasz01, WINSRVASZ02, WINSRVASZ03 ✅.

![Purana record delete](../screenshots/52-old-asnz01-deleted.png)

**7. Reverse zone:** **.101** ka PTR bhi chala gaya (purane naam ke saath delete hua). Sirf .102 aur .103 bache. Is liye .101 ko naya PTR chahiye jo **winsrvasz01.asnetworkzone.com** ki taraf ho.

![PTR .101 nahi](../screenshots/53-reverse-ptr-101-missing.png)

**8. `ipconfig /registerdns`** = "DNS server ko mera naam aur IP dobara batao". F5 ke baad PTR wapas aa gaya: **192.168.0.101 → WINSRVASZ01.asnetworkzone.com** ✅. SOA serial ab **[9]**.

![registerdns](../screenshots/54-registerdns-ptr-101-back.png)

**9. 🎉 nslookup tests:** har jawab **Server: WINSRVASZ01.asnetworkzone.com / 192.168.0.101** (mera DNS server) se aaya.
- `nslookup WINSRVASZ02` → **WINSRVASZ02.asnetworkzone.com, 192.168.0.102** (forward zone: naam → IP) ✅
- `nslookup 192.168.0.103` → **WINSRVASZ03.asnetworkzone.com** (reverse zone: IP → naam) ✅
- `nslookup winsrrvasz01` (typo: do r) → **Non-existent domain** ❌. DNS ne kaha "aisa naam nahi". Typo tha, DNS kharab nahi!
- `nslookup winsrvasz01` → **winsrvasz01.asnetworkzone.com, 192.168.0.101** ✅

Maine sirf chhote naam likhe, aur jawab `.asnetworkzone.com` ke saath aaya: yeh **DNS suffix** ka kaam hai. Aur Server line mein naam aaya (*UnKnown* nahi) kyun ke .101 ka PTR hai.

![nslookup tests](../screenshots/55-nslookup-tests.png)

### 📘 Study note: `nslookup` command

**nslookup = "name server lookup".** Yeh DNS server se ek sawal poochta hai aur jawab dikhata hai. "Kya DNS chal raha hai?" check karne ka #1 tool. Command Prompt aur PowerShell dono mein chalta hai.

**1. Naam → IP (forward zone use hota hai):**

```
C:\> nslookup WinSrvAsNZ02
Server:  WinSrvAsNZ01.asnetworkzone.com     ← KIS ne jawab diya (DNS server)
Address:  192.168.0.101

Name:    WinSrvAsNZ02.asnetworkzone.com     ← JAWAB
Address:  192.168.0.102
```

**2. IP → naam (reverse zone use hota hai):** `nslookup 192.168.0.103` → `Name: WinSrvAsNZ03.asnetworkzone.com`

**3. Kisi khaas DNS server se poochna** (us ka IP doosre number par): `nslookup WinSrvAsNZ01 192.168.0.102` → default ki bajaye 2022 se poochta hai. Secondary test karne ke liye behtareen.

**4. Record type poochna:** `nslookup -type=SOA asnetworkzone.com` · `nslookup -type=NS asnetworkzone.com`

**5. Interactive mode:** sirf `nslookup` likhein → `>` prompt aata hai → ek ke baad ek naam likhein → `server 192.168.0.102` server badalta hai → `set type=PTR` type badalta hai → `exit` se bahar.

| Nazar aaye | Matlab |
| --- | --- |
| `Server: UnKnown` | DNS server ke apne IP ka PTR nahi. Neeche wala jawab phir bhi sahi ho sakta hai. Hal: .101 ka PTR (Step 4). |
| `Non-existent domain` | DNS ne kaha "aisa naam nahi". Typo, ya A/PTR record nahi. |
| `DNS request timed out` | Kisi ne jawab nahi diya. DNS service band, ghalat DNS IP, ya port 53 block. |
| `Non-authoritative answer` | Jawab us server se aaya jo zone ka maalik nahi (copy ya cache). 2025 (stub) par aam baat. |

**PowerShell wala tareeqa: `Resolve-DnsName`**

```powershell
Resolve-DnsName WinSrvAsNZ02                         # naam → IP
Resolve-DnsName 192.168.0.103                        # IP → naam
Resolve-DnsName WinSrvAsNZ01 -Server 192.168.0.102   # 2022 se poochna
Resolve-DnsName asnetworkzone.com -Type SOA          # ek record type
```

> 💡 `ping WinSrvAsNZ02` bhi DNS use karta hai, magar ek saath do cheezen test karta hai (DNS **aur** network). `nslookup` **sirf DNS** test karta hai, is liye masla theek kahan hai bata deta hai.

> 💡 Interview: "DNS kaise check karte hain?" → `nslookup` (naam aur IP), `ipconfig /all` (main kaun sa DNS server use kar raha hoon), `ipconfig /flushdns` (local cache saaf), `ipconfig /displaydns` (cache dekhna).

---

## Step 6 — .102 aur .103 ko zone transfer ki ijazat (2019 par)

2022 aur 2025 hamara zone copy karen, is se pehle primary ko ijazat deni hogi. Is se ajnabi log hamari poori phone book download nahi kar sakte.

1. **asnetworkzone.com** par right-click → **Properties → Zone Transfers** tab.
2. **Allow zone transfers** tick → **Only to the following servers** → **Edit…** → `192.168.0.102` aur `192.168.0.103` add → OK. (IP ke saath laal ❌ abhi theek hai: un servers par abhi DNS nahi.)
3. **Notify…** → **The following servers** → `192.168.0.102` aur `192.168.0.103` add → OK.
4. **Apply → OK.**
5. Reverse zone `0.168.192.in-addr.arpa` par bhi **yehi** karein.

> 💡 **Notify** = kuch badle to 2019 baaqi servers ko "ghanti" deta hai, taake woh jaldi update copy kar len.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
foreach ($z in "asnetworkzone.com","0.168.192.in-addr.arpa") {
  Set-DnsServerPrimaryZone -Name $z -SecureSecondaries TransferToSecureServers -SecondaryServers 192.168.0.102,192.168.0.103 -Notify NotifyServers -NotifyServers 192.168.0.102,192.168.0.103
}
```
</details>

### 📸 Maine kya kiya (Dec 13, 2026)

**1. Pehle Properties grey tha.** Maine zone par right-click kiya jab **Forward Lookup Zones** select tha. Hal: pehle zone par **left-click**, phir right-click → **Properties**.

![Properties menu](../screenshots/56-zone-properties-menu.png)

**2. General tab:** Status **Running**, Type **Primary**, file `asnetworkzone.com.dns`, Dynamic updates **Nonsecure and secure** (warning ke saath). Replication: *Not an Active Directory-integrated zone*.

![General tab](../screenshots/57-zone-properties-general.png)

**3. Zone Transfers → Only to the following servers → Edit:** `192.168.0.102` add kiya. Laal ❌ aur *"A timeout occurred…"*: theek hai, kyun ke 2022 par abhi DNS nahi. **Server FQDN** column phir bhi **WINSRVASZ02.asnetworkzone.com** dikhata hai: mere reverse zone (PTR) se mila ✅.

![Allow transfers .102](../screenshots/58-allow-transfers-102-timeout.png)

![Forward: sirf .102](../screenshots/59-forward-transfers-102-only.png)

**4. Reverse zone par bhi yehi** (right-click → Properties → Zone Transfers). Reverse zone mein WINS ki jagah **WINS-R** tab hai.

![Reverse properties](../screenshots/60-reverse-properties-menu.png)

![.102 likhna](../screenshots/61-reverse-allow-typing-102.png)

![Reverse .102 timeout](../screenshots/62-reverse-allow-102-timeout.png)

![Reverse sirf .102](../screenshots/63-reverse-transfers-102-only.png)

**5. Phir dono zones mein `192.168.0.103` add kiya:** forward aur reverse ab sirf **.102 (WINSRVASZ02)** aur **.103 (WINSRVASZ03)** ko transfer allow karte hain ✅.

![Forward .102 + .103](../screenshots/64-forward-transfers-102-103.png)

![Reverse .102 + .103](../screenshots/65-reverse-allow-102-103.png)

**6. Notify… → Automatically notify → The following servers: .102 aur .103** (phir laal ❌ timeout: abhi theek hai). Dono zones par kiya. → OK → Apply.

![Notify](../screenshots/66-notify-102-103.png)

![Notify validating](../screenshots/67-notify-validating.png)

---

## Step 7 — 2022 (.102) par secondary zone

1. **2022 ki DNS settings:** `ncpa.cpl` → IPv4 → **Preferred `192.168.0.102`**, **Alternate `192.168.0.101`** → OK.
2. Step 1 ki tarah **DNS Server install** karein (check karein server **WINSRVASNZ02 / 192.168.0.102** hai).
3. `dnsmgmt.msc` → **Forward Lookup Zones** par right-click → **New Zone… → Secondary zone** → Next.
4. **Zone name:** `asnetworkzone.com` → Next.
5. **Master DNS Servers:** `192.168.0.101` likh kar Enter. **Hara ✅** matlab 2022 ko 2019 mil raha hai. → Next → **Finish**.
6. Reverse zone ke liye bhi: **Reverse Lookup Zones → New Zone → Secondary → IPv4 → Network ID `192.168.0` → master `192.168.0.101` → Finish**.
7. Zones par click karein. **Records khud aa jate hain.** Agar na aayen to ek minute rukein, ya zone par right-click → **Transfer from Master**.
8. DNS suffix `asnetworkzone.com` lagayen (Step 5a) aur test: `nslookup WinSrvAsNZ01`.

**Kaise pata chale ke yeh secondary hai:** zone par right-click: **"New Host" nahi hai**. Aur **Properties → General → Type: Secondary**.

> 💡 Master ke saath laal ❌ ka matlab 2022 ko port 53 par 2019 nahi mil raha. Pehle `ping 192.168.0.101` check karein. Firewall **on** reh sakta hai: DNS install karne se port 53 khud khul jata hai.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.0.102,192.168.0.101
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerSecondaryZone -Name "asnetworkzone.com" -ZoneFile "asnetworkzone.com.dns" -MasterServers 192.168.0.101
Add-DnsServerSecondaryZone -NetworkId "192.168.0.0/24" -ZoneFile "0.168.192.in-addr.arpa.dns" -MasterServers 192.168.0.101
```
</details>

### 📸 Maine kya kiya (Dec 13, 2026)

**7a. 2022 ki DNS settings:** `ncpa.cpl` → Ethernet0 → Properties → IPv4. IP `192.168.0.102`, mask /24, gateway .1 (wahi). **Preferred DNS `192.168.0.102`** (khud), **Alternate `192.168.0.101`** (primary) ✅.

![ncpa Ethernet0](../screenshots/68-2022-ncpa-ethernet0.png)

![IPv4](../screenshots/69-2022-ethernet-properties-ipv4.png)

![DNS .102 / .101](../screenshots/70-2022-dns-102-alt-101.png)

**7b. Is baar DNS PowerShell se install kiya** (wizard ke baghair): `Install-WindowsFeature DNS -IncludeManagementTools` → **Success: True, Restart Needed: No**. Check: `Get-WindowsFeature DNS` → **[X] DNS Server Installed** ✅. Wizard ke 8 pages ki jagah ek line!

![Install ho raha hai](../screenshots/71-2022-install-dns-progress.png)

![Installed](../screenshots/72-2022-install-dns-success.png)

**7c. Secondary zone (forward):** New Zone → **Secondary zone** → naam `asnetworkzone.com` → Master **192.168.0.101**: hara ✅ **WINSRVASZ01…, Validated OK** (2022 port 53 par 2019 tak pahunchta hai, firewall on) → Finish (Type: **Secondary**, Lookup: Forward).

![Secondary](../screenshots/73-2022-zone-type-secondary.png)

![Zone name](../screenshots/74-2022-zone-name.png)

![Master .101 OK](../screenshots/75-2022-master-101-green-ok.png)

![Completing](../screenshots/76-2022-completing-secondary.png)

**🎉 Records khud copy ho gaye:** SOA (serial **[7]**, 2019 jaisa), NS, winsrvasz01, WINSRVASZ02, WINSRVASZ03. 2022 par maine **ek bhi** record nahi likha. Yehi **zone transfer** hai.

![Records copy](../screenshots/77-2022-secondary-records-copied.png)

**7d. Secondary zone (reverse):** Network ID **192.168.0** → `0.168.192.in-addr.arpa` ✅ (is baar typo nahi!) → master .101 hara **OK** → Finish (Secondary, Reverse). F5 ke baad: 3 PTR records copy, SOA serial **[9]** 2019 jaisa ✅.

![Network ID 192](../screenshots/78-2022-reverse-network-id-192.png)

![Master OK](../screenshots/79-2022-reverse-master-101-ok.png)

![Completing](../screenshots/80-2022-reverse-completing-secondary.png)

![PTR copy](../screenshots/81-2022-reverse-ptr-copied.png)

**7e. 2022 par DNS suffix `asnetworkzone.com`** → restart. Phir `nslookup winsrvasz01` aur `nslookup 192.168.0.101`: **Server: WINSRVASZ02.asnetworkzone.com / 192.168.0.102**. 2022 apni read-only copy se **khud** jawab deta hai ✅ (2019 se poochne ki zaroorat nahi).

![2022 suffix](../screenshots/82-2022-dns-suffix.png)

![2022 nslookup](../screenshots/83-2022-nslookup-answers-from-102.png)

> 💡 **DNS suffix ek line mein:** yeh server ka **surname (khandani naam)** hai. Host name `WINSRVASZ02` + suffix `asnetworkzone.com` = poora naam (FQDN) `WINSRVASZ02.asnetworkzone.com`. Workgroup servers par haath se lagta hai; domain join karne wale servers ko khud mil jata hai.

---

## Step 8 — 2025 (.103) par stub zone

1. **2025 ki DNS settings:** Preferred `192.168.0.103`, Alternate `192.168.0.101`.
2. **DNS Server install** karein (check: **WINSRVASNZ03 / 192.168.0.103**). VMware Workstation mein 2025 dheema ho sakta hai. Sabr karein.
3. `dnsmgmt.msc` → **Forward Lookup Zones → New Zone… → Stub zone** → zone name `asnetworkzone.com` → file name rehne dein → master `192.168.0.101` → **Finish**.
4. Zone par click karein. **Sirf** SOA, NS aur DNS server(s) ka A record nazar aayega. Teeno host records **nahi**. Stub ke liye yehi sahi hai.
5. DNS suffix lagayen aur test: `nslookup WinSrvAsNZ02`. Phir bhi chalta hai: stub jawab 2019 se poochta hai.

> 💡 **Stub kyun?** Use hamesha pata hota hai ke `asnetworkzone.com` ke liye **kis se** poochna hai, chahe baad mein woh DNS servers badal jayen. Poori phone book nahi rakhta.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.0.103,192.168.0.101
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerStubZone -Name "asnetworkzone.com" -ZoneFile "asnetworkzone.com.dns" -MasterServers 192.168.0.101
```
</details>

### 📸 Maine kya kiya (Dec 13, 2026)

**8a. 2025 ka DNS:** pehle `192.168.0.1` (gateway) tha. Ab **Preferred `192.168.0.103`**, **Alternate `192.168.0.101`** ✅.

![2025 DNS](../screenshots/84-2025-dns-103-alt-101.png)

**8b. PowerShell install:** **Success True, Restart No** → **[X] DNS Server Installed** ✅. (Lab 06 wala DHCP waise hi hai.)

![2025 install](../screenshots/85-2025-install-dns-success.png)

**8c. Stub zone:** New Zone → **Stub zone** ("sirf NS, SOA, aur shayad glue Host (A) records… authoritative nahi") → `asnetworkzone.com` → file `asnetworkzone.com.dns` → master **192.168.0.101 OK** ✅ → Finish (Type **Stub**).

![Stub](../screenshots/86-2025-zone-type-stub.png)

![Zone name](../screenshots/87-2025-zone-name.png)

![Zone file](../screenshots/88-2025-zone-file.png)

![Master OK](../screenshots/89-2025-master-101-ok.png)

![Completing](../screenshots/90-2025-completing-stub.png)

**Stub mein sirf 3 records:** **SOA**, **NS** (winsrvasz01.asnetworkzone.com) aur **glue A** record **winsrvasz01 → 192.168.0.101**. WINSRVASZ02 ya 03 nahi: stub sirf jaanta hai ke phone book **kis ke paas** hai, poori book nahi ✅. 2022 (secondary) se muqabla karein, jis mein har record hai.

![Stub records](../screenshots/91-2025-stub-soa-ns-a-only.png)

**8d. 2025 par DNS suffix → restart → `nslookup winsrvasz02`:**

![2025 suffix](../screenshots/92-2025-dns-suffix.png)

![2025 nslookup](../screenshots/93-2025-nslookup-unknown-non-authoritative.png)

Is jawab ko line ba line kaise parhein:

| Line | Matlab |
| --- | --- |
| `DNS request timed out` + `Server: UnKnown` | nslookup pehle poochta hai "mere DNS server 192.168.0.103 ka **naam** kya hai?" (IP → naam sawal). 2025 par **reverse zone nahi**, is liye waqt par koi jawab nahi deta → *UnKnown*. Sirf dikhawe ka masla. |
| `Address: 192.168.0.103` | 2025 ne khud jawab diya ✅ |
| `Non-authoritative answer:` | 2025 is zone ka **maalik nahi** (sirf stub hai). Us ne peeche 2019 se poocha aur jawab aage de diya. |
| `winsrvasz02.asnetworkzone.com → 192.168.0.102` | Sahi jawab ✅, halanke WINSRVASZ02 stub mein **nahi** hai. |

***UnKnown* ka hal (extra, teacher ki class mein nahi):** 2025 ko reverse zone bhi stub ke taur par dein: New Zone → **Stub** → Reverse → IPv4 → `192.168.0` → master `192.168.0.101`. (2019 ke reverse zone par .103 ko transfer ki ijazat pehle se hai.)

**8e (extra). 2025 par reverse stub:** New Zone → **Stub** → IPv4 reverse → `192.168.0` (`0.168.192.in-addr.arpa`) → master .101 OK → Finish (Stub, Reverse). Andar: sirf **SOA** (serial [11]) aur **NS**. Yahan glue A nahi: name server ka naam (`winsrvasz01.asnetworkzone.com`) *forward* zone mein hai, is liye reverse zone ko use "chipkane" ki zaroorat nahi.

![Stub](../screenshots/94-2025-rev-stub-type.png)

![192.168.0](../screenshots/95-2025-rev-network-id-192.png)

![File](../screenshots/96-2025-rev-zone-file.png)

![Master OK](../screenshots/97-2025-rev-master-ok.png)

![Completing](../screenshots/98-2025-rev-completing-stub.png)

![SOA + NS](../screenshots/99-2025-rev-stub-soa-ns.png)

**Natija:** pehli koshish (zone abhi load ho raha tha) mein *UnKnown* tha. Thodi dair baad: **Server: WINSRVASZ03.asnetworkzone.com** ✅, timeout nahi. `nslookup 192.168.0.102` → **WINSRVASZ02.asnetworkzone.com** (reverse stub se IP → naam) ✅.

![Theek](../screenshots/100-2025-nslookup-fixed-winsrvasz03.png)

### 📘 Study note: SOA, NS aur glue A records

Yeh woh 3 records hain jo **stub zone** rakhta hai. Har zone (primary aur secondary bhi) mein yeh hote hain.

| Record | Poora naam | Aasaan matlab | Meri lab mein |
| --- | --- | --- | --- |
| **SOA** | Start of Authority | Zone ka **shanakhti card / settings**: primary (boss) kaun hai, admin ka email (`hostmaster`), **serial number** (version; har tabdeeli par +1), aur timers: **refresh** (copies kitni dair baad tabdeeli check karen, 900 s), **retry** (600 s), **expire** (primary 1 din na mile to copy jawab dena band), **TTL** (doosre jawab kitni dair yaad rakhen, 1 ghanta). Har zone mein **sirf ek** SOA. | `[serial], winsrvasz01.asnetworkzone.com., hostmaster.…` |
| **NS** | Name Server | Yeh zone **kaun** serve karta hai: DNS servers ki list. **Naam** se likha hota hai, IP se nahi. | `winsrvasz01.asnetworkzone.com.` |
| **A (glue)** | "Glue" wala Host record | NS mein likhe server ka **IP**. Is ke baghair server ka *naam* pata hota magar *kahan* hai yeh nahi: DNS server dhoondne ke liye DNS chahiye, murghi-anda wala masla. Glue A naam ko IP se "chipka" deta hai. | `winsrvasz01 → 192.168.0.101` |

**Stub inhen kaise use karta hai:** koi 2025 se `winsrvasz02` poochta hai. 2025 apna stub dekhta hai: **NS** kehta hai "winsrvasz01 yeh zone serve karta hai", **glue A** kehta hai "winsrvasz01 192.168.0.101 par hai". To 2025 192.168.0.101 se poochta hai, jawab leta hai aur aage deta hai (**non-authoritative**). **SOA** batata hai ke yeh chhoti list kitni dair baad refresh karni hai.

> 💡 Phone book ki misaal: **SOA** = cover page (publisher, edition number, nayi copy kab leni hai). **NS** = "poori book WINSRVASZ01 office mein hai". **Glue A** = us office ka pata.


---

## Step 9 — DNSSEC: zone sign karna (2019 par)

1. **asnetworkzone.com** par right-click → **DNSSEC → Sign the Zone…** → Next.
2. **Customize zone signing parameters** → Next.
3. **Key Master:** 2019 rehne dein → Next → Next.
4. **Key Signing Key (KSK):** mojood key par click → **Edit…** (ya **Add…**) → algorithm **RSA/SHA-256**, default length → OK → Next.
5. **Zone Signing Key (ZSK):** defaults rehne dein → Next.
6. **Next Secure (NSEC):** **NSEC3** rehne dein → Next.
7. **Trust Anchors:** untick rehne dein → Next → **Signing and Polling:** defaults → Next → Next → **Finish**.
8. **F5** dabayen. Purane records ke saath naye aate hain: **DNSKEY**, **RRSIG** (signatures) aur **NSEC3**.

| Key | Kaam |
| --- | --- |
| **KSK** (Key Signing Key) | Zone ki apni keys (DNSKEY) sign karti hai. |
| **ZSK** (Zone Signing Key) | Har aam record (A, PTR…) sign karti hai. |
| **NSEC3** (Next Secure) | Saabit karta hai ke koi naam mojood **nahi**, taake koi "aisa naam nahi" ka jhoota jawab na de sake. |

> 💡 Baad mein settings badalni hon: **DNSSEC → Unsign the Zone**, phir dobara sign karein.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Invoke-DnsServerZoneSign -ZoneName "asnetworkzone.com" -SignWithDefault -Force
Get-DnsServerResourceRecord -ZoneName "asnetworkzone.com" -RRType RRSIG | Select-Object -First 5
```
</details>

### 📸 Maine kya kiya (Dec 13, 2026)

**9a. Wizard shuru kiya:** pehle zone par left-click, phir right-click **asnetworkzone.com → DNSSEC → Sign the Zone**. (Sign se pehle: SOA serial **[9]**, 3 A records.) Welcome page → Next.

![DNSSEC menu](../screenshots/101-dnssec-sign-the-zone-menu.png)

![Wizard welcome](../screenshots/102-dnssec-wizard-welcome.png)

**9b. Customize zone signing parameters** → Next. Key Master = **WINSRVASZ01**.

![Customize](../screenshots/103-dnssec-customize-parameters.png)

**9c. KSK (Key Signing Key):** RSA/SHA-256, **2048 bits**, signature validity **168 ghante** (7 din), automatic rollover har **755 din** ✅.

![KSK intro](../screenshots/104-dnssec-ksk-intro.png)

![New KSK](../screenshots/105-dnssec-new-ksk-rsa-sha256-2048.png)

**9d. ZSK (Zone Signing Key):** RSA/SHA-256, **1024 bits** (chhoti, kyun ke yeh har record sign karti hai aur zyada jaldi badalti hai), record validity **240 ghante**, rollover har **90 din** ✅.

![New ZSK](../screenshots/106-dnssec-new-zsk-1024.png)

**9e. NSEC3** (50 iterations, 8 ka random salt) → Trust Anchors: distribution **untick** (hamare paas domain controller nahi) → Signing and Polling: defaults (DS algorithm SHA-1 aur SHA-256, TTL 3600).

![NSEC3](../screenshots/107-dnssec-nsec3.png)

![Trust anchors](../screenshots/108-dnssec-trust-anchors.png)

![Signing and polling](../screenshots/109-dnssec-signing-polling.png)

**9f. Summary → Next → "The zone has been successfully signed"** → Finish ✅.

![Summary](../screenshots/110-dnssec-summary.png)

![Signed](../screenshots/111-dnssec-signed-successfully.png)

**9g. F5: signed zone.** Zone ke icon par ab 🔒 taala hai. SOA serial **[9] → [10]**. Naye records: **4 DNSKEY** (do `256` = ZSK, do `257` = KSK; har ek ki active + standby key), NS, SOA, DNSKEY aur NSEC3PARAM ke **RRSIG** signatures, **NSEC3PARAM** aur **NSEC3** records jin ke naam ajeeb hain (asal naamon ke hash, taake koi naamon ki list na parh sake) ✅.

![Signed zone records](../screenshots/112-dnssec-records-dnskey-rrsig-nsec3.png)

**9h. Phir maine unsign kar diya:** **DNSSEC → Unsign the Zone**. Saare DNSSEC records chale gaye aur zone wapas normal: SOA serial **[11]**, NS, 3 A records ✅. (Har change, unsign bhi, serial barhata hai, is liye 2022 naya version copy kar leta hai.)

![Unsign menu](../screenshots/113-dnssec-unsign-the-zone.png)

![Wapas normal](../screenshots/114-dnssec-unsigned-back-to-normal.png)

> 🧠 **Sabaq:** Sign → records ko signatures (RRSIG) aur keys (DNSKEY) milti hain. Unsign → yeh hat jaate hain, normal records rehte hain. DNSSEC **sign** karta hai, **encrypt nahi**: A records koi bhi parh sakta hai, lekin koi unhein fake nahi kar sakta.

---

## Aakhir mein

**GitHub par save** (laptop):

```powershell
cd D:\Linux\Vergank
git add Wintel/Labs/Lab-07-DNS-Primary-Secondary-Stub Wintel/Labs/README.md
git commit -m "Lab 07: DNS primary, secondary, stub and DNSSEC"
git push
```

**DHCP ko batayen:** 2025 par DHCP scope (Lab 06 Step 5) clients ko hamare DNS servers de, taake woh naam use kar saken.

## Verification checklist

- [ ] 2025 par `hostname` `WINSRVASNZ03` dikhata hai
- [ ] 2019: forward zone `asnetworkzone.com` (Primary) aur reverse zone `0.168.192.in-addr.arpa` (Primary)
- [ ] 3 A records aur 3 PTR records
- [ ] `nslookup WinSrvAsNZ02` aur `nslookup 192.168.0.103` ka jawab 192.168.0.101 se
- [ ] Zone Transfers: sirf .102 aur .103, Notify set (dono zones)
- [ ] 2022: dono zones **Secondary** hain aur records dikhate hain
- [ ] 2025: zone **Stub** hai, sirf SOA, NS aur A
- [x] 2019: zone signed, DNSKEY aur RRSIG records nazar aa rahe hain
- [ ] `before-DNS` snapshots mojood; git push ho gaya

## Troubleshooting

| Masla | Mumkin wajah | Hal |
| --- | --- | --- |
| `nslookup` kehta hai *DNS request timed out* / *Server: UnKnown* | DNS server ke apne IP ka PTR nahi, ya server ka DNS kahin aur point kar raha hai | .101 ka PTR check karein; `ncpa.cpl` mein Preferred DNS check karein |
| `Non-existent domain` | Naam mein typo, ya A record nahi | Forward zone mein record check karein; spelling check karein |
| 2022/2025 par master ke saath laal ❌ | Port 53 par 2019 nahi mil raha | `ping 192.168.0.101`; 2019 par DNS service chal rahi hai? |
| Secondary zone khaali / "Zone not loaded" | Is IP ko transfer ki ijazat nahi | **Dono** zones par Step 6 dobara; phir **Transfer from Master** |
| Naam sirf poore FQDN se chalte hain | DNS suffix nahi | Step 5a |

## Jaldi check karne wale sawal

1. Forward lookup zone ____ → ____ resolve karta hai. *(naam → IP)*
2. Naye records kahan bana sakte hain: primary, secondary ya stub? *(sirf primary)*
3. Stub zone kaun se teen record types rakhta hai? *(SOA, NS, A)*
4. "Create associated pointer (PTR) record" tick kya karta hai? *(reverse entry khud bana deta hai)*
5. "Allow only secure dynamic updates" grey kyun hai? *(Active Directory chahiye)*
6. Kya DNSSEC records encrypt karta hai? *(Nahi, sign karta hai)*
7. DNS kaun sa port use karta hai, aur zone transfer kis protocol par hota hai? *(53; TCP)*

[← Sab labs](../../README.md)
