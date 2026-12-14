# Lab 07: DNS on three servers (primary, secondary, stub + DNSSEC)

**Language:** English | [Roman Urdu](../Roman-Urdu/Lab-DNS-Primary-Secondary-Stub-ur.md)

In the Day 05 class my teacher (Vergank Panchal) built DNS on our three servers. I missed doing it, so in this lab I build it the same way: **2019 = primary**, **2022 = secondary**, **2025 = stub**, all for the zone **asnetworkzone.com**, and then I secure the zone with **DNSSEC**.

[← All labs](../../README.md) · Lab 07 · Class notes: [Day 05 DNS](../../../Day-05-Installation-Configuration-DNS/Class-notes/Wintel-day-05-11-29-26.md) · Next: [Lab 06 Step 5 (DHCP scope)](../../Lab-06-Move-DHCP-to-2025/English/Lab-Move-DHCP-to-2025.md) needs this lab for its DNS setting

> 🔄 **In progress** (started Dec 12, 2026). My screenshots and mistakes are added to each step as I go.

## 🗺 Roadmap (the whole lab on one page)

![Lab 07 roadmap poster](../Lab-07-Roadmap-Poster-en.png)

## ✅ My progress

- [x] Step 0: Before you start (git pull, snapshots, check host names, rename 2025)
- [x] Step 1: Install the DNS Server role on 2019 (.101)
- [x] Step 2: Forward lookup zone `asnetworkzone.com`
- [x] Step 3: Reverse lookup zone `192.168.0`
- [x] Step 4: A records + PTR records for the three servers
- [x] Step 5: DNS suffix + test with `nslookup`
- [x] Step 6: Allow zone transfers to .102 and .103
- [x] Step 7: Secondary zone on 2022 (.102)
- [x] Step 8: Stub zone on 2025 (.103)
- [x] Step 9: DNSSEC: sign the zone
- [ ] Finish: git commit + push, give DHCP its DNS IPs

## DNS in one minute

**DNS = Domain Name System.** It is the **phone book** of the network. People remember **names** (`WinSrvAsNZ02`), computers talk with **IP addresses** (`192.168.0.102`). DNS turns one into the other. It works on **port 53**.

| Word | Simple meaning |
| --- | --- |
| **Zone** | One "phone book" inside the DNS server, for one domain. Ours: `asnetworkzone.com`. |
| **Forward lookup zone** | Name → IP. ("What is WinSrvAsNZ02's number?") |
| **Reverse lookup zone** | IP → name. ("Whose number is 192.168.0.102?") |
| **A record** | One line in the forward zone: name → IPv4. |
| **PTR record** | One line in the reverse zone: IP → name. |
| **FQDN** | Full name = host name + domain: `WinSrvAsNZ02.asnetworkzone.com`. |
| **Primary zone** | The master copy. Read **and** write. Only here you create records. |
| **Secondary zone** | A full **read-only** copy, copied from the primary. Backup if the primary is down. |
| **Stub zone** | A tiny zone that only knows **which servers** hold the zone (SOA, NS, A records). It asks them for answers. |
| **Zone transfer** | The primary sending a copy of the zone to another DNS server. |
| **DNSSEC** | Puts a **digital signature** on every record, so a fake answer can be caught. (It signs, it does **not** encrypt.) |

## The plan (same as the teacher's)

| Host name | VM | IP | Preferred DNS | Alternate DNS | DNS role |
| --- | --- | --- | --- | --- | --- |
| **WinSrvAsNZ01** | Windows Server 2019 | `192.168.0.101` | `192.168.0.101` (itself) | – | **Primary** |
| **WinSrvAsNZ02** | Windows Server 2022 | `192.168.0.102` | `192.168.0.102` (itself) | `192.168.0.101` | **Secondary** |
| **WinSrvAsNZ03** | Windows Server 2025 | `192.168.0.103` | `192.168.0.103` (itself) | `192.168.0.101` | **Stub** |

Mask `255.255.255.0`, gateway `192.168.0.1` on all three (no change from Lab 02). Zone: **asnetworkzone.com**.

> 💡 **Why does each DNS server point to itself first?** Once a server runs DNS, it is its own best phone book. The **alternate** is the primary (.101), in case its own DNS can't answer.

---

> 🖱 + 💻 **Two ways in every step:** the numbered GUI steps are the teacher's way. Under each step, **💻 PowerShell way** shows the same thing with commands. Do the GUI first, then read (or try) the commands so you learn both.

## Step 0 — Before you start

**0a. Git: get the latest notes.** On the laptop, open PowerShell:

```powershell
cd D:\Linux\Vergank
git pull
```

**0b. Snapshot all three VMs.** In VMware, for each VM: **VM → Snapshot → Take Snapshot** → name `before-DNS`. A snapshot is a **save point**: if something goes wrong, you can go back to this exact moment.

**0c. Check each server's name.** On each VM open PowerShell and type:

```powershell
hostname
ipconfig /all
```

Write down the **Host Name** and check the IP is the one in the plan above.

**0d. Rename 2025 (only if needed).** My 2025 is named **WINSRVASZ03** (no "N"). The teacher's is **WinSrvAsNZ03**. DNS names must match the record exactly, so I rename it now, **before** I make the DNS records. On 2025, PowerShell (Admin):

```powershell
Rename-Computer -NewName "WinSrvAsNZ03" -Restart
```

The VM restarts. After it comes back, run `hostname` again: it should say `WINSRVASNZ03`.

> 💡 Windows shows names in CAPITALS (`WINSRVASNZ03`), and DNS doesn't care about capital or small letters. `WinSrvAsNZ03` and `WINSRVASNZ03` are the **same** name.

> 💡 Renaming does not touch the DHCP role I installed on 2025 in Lab 06, and it does not change the IP.

### 📸 What I did (Dec 12, 2026)

**1. `ipconfig /all` on 2019.** Host Name **WINSRVASNZ01** ✅, DHCP Enabled: **No** (static), IPv4 `192.168.0.101`, gateway `192.168.0.1`. **DNS Servers: `192.168.0.1`** (the gateway). That is the "before" picture: 2019 is not a DNS server yet. **Primary Dns Suffix** is empty: we fill it in Step 5.

![ipconfig before DNS](../screenshots/01-2019-ipconfig-before-dns-0-1.png)

**2. System window:** Computer name **WINSRVASNZ01**, Workgroup **WORKGROUP** (no domain). The **Change settings** link is where the DNS suffix goes later.

![System: computer name](../screenshots/02-2019-system-name-winsrvasnz01.png)

---

## Step 1 — Install the DNS Server role on 2019 (.101)

**1a. Point 2019's DNS to itself.** `Win+R` → `ncpa.cpl` → right-click **Ethernet0** → **Properties** → **Internet Protocol Version 4 (TCP/IPv4)** → **Properties** → **Preferred DNS server: `192.168.0.101`** → OK → Close.

**1b. Install the role:**

1. **Server Manager → Manage → Add Roles and Features** → Next.
2. **Role-based or feature-based installation** → Next.
3. **Server Selection:** check it shows **WINSRVASNZ01** and **192.168.0.101** → Next.
4. Tick **DNS Server** → popup → **Add Features** → Next.
5. **Features:** change nothing → Next → DNS Server page → Next.
6. Tick **Restart the destination server automatically if required** → **Install** → wait → **Close**.

**You should see:** **DNS** in the left menu of Server Manager. `Win+R` → `dnsmgmt.msc` opens the DNS Manager, with four folders: **Forward Lookup Zones, Reverse Lookup Zones, Trust Points, Conditional Forwarders**.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.0.101
Install-WindowsFeature DNS -IncludeManagementTools
```
</details>

### 📸 What I did (Dec 12, 2026)

**1a. IPv4 properties:** IP, mask and gateway unchanged. **Preferred DNS server: `192.168.0.101`** (2019 itself), Alternate empty. → OK.

![Preferred DNS 192.168.0.101](../screenshots/03-2019-ipv4-preferred-dns-101.png)

**Before 1b: a check.** I ran `ipconfig /all` again: **DNS Servers changed from `192.168.0.1` to `192.168.0.101`** ✅. (The top half is before, the bottom half is after.)

![ipconfig: DNS now 192.168.0.101](../screenshots/04-2019-ipconfig-dns-now-101.png)

> 💡 **Snapshot note:** I'm working on a **copy** of my 2019 VM, so the original stays safe. A copy works like a snapshot: a save point.

**1b. The install wizard:**

**Installation Type:** **Role-based or feature-based installation**. (The other option is for Remote Desktop Services, a later topic.)

![Installation type](../screenshots/05-wizard-installation-type.png)

**Server Selection:** **WINSRVASNZ01, 192.168.0.101, Windows Server 2019 Datacenter**. Name and IP show, so we're on the right server ✅.

![Server selection](../screenshots/06-wizard-server-selection-101.png)

**Server Roles:** found **DNS Server** (not ticked yet). The **DHCP Server** box is empty too, because I removed DHCP from 2019 in Lab 06.

![DNS Server not ticked](../screenshots/07-server-roles-dns-unticked.png)

**Popup:** "Add features that are required for DNS Server?" → **DNS Server Tools**, with **Include management tools** ticked. These are the console (`dnsmgmt.msc`). → **Add Features**.

![Add features popup](../screenshots/08-add-features-dns-tools-popup.png)

**DNS Server is ticked** ✅. A new page **DNS Server** appears on the left.

![DNS Server ticked](../screenshots/09-server-roles-dns-ticked.png)

**Features:** I changed nothing → Next.

![Features](../screenshots/10-features-no-change.png)

**DNS Server info page:** it says DNS works together with **Active Directory** and **DHCP**. We have no AD yet, so we just read it → Next.

![DNS Server info](../screenshots/11-dns-server-info-page.png)

**Confirmation:** **Restart automatically if required** is ticked. The list: DNS Server + DNS Server Tools → **Install**.

![Confirm](../screenshots/12-confirm-auto-restart.png)

**Installing…**

![Installation progress](../screenshots/13-installation-progress.png)

**Installation succeeded on WINSRVASNZ01** ✅ → Close. (No restart was needed.)

![Installation succeeded](../screenshots/14-installation-succeeded.png)

**`dnsmgmt.msc`:** DNS Manager opened. Under **WINSRVASNZ01** are the 4 folders: **Forward Lookup Zones, Reverse Lookup Zones, Trust Points, Conditional Forwarders**. On the right there are 2 more items: **Root Hints** (the addresses of the internet's top DNS servers) and **Forwarders** (where to send questions this server can't answer). We don't touch them in this lab.

![DNS Manager](../screenshots/15-dns-manager-four-folders.png)

**PowerShell check:** `Get-WindowsFeature DNS` → **[X] DNS Server … Installed** ✅. `[X]` = installed, `[ ]` = not installed.

![Get-WindowsFeature DNS](../screenshots/16-get-windowsfeature-dns-installed.png)

---

## Step 2 — Forward lookup zone (name → IP)

In `dnsmgmt.msc` on 2019:

1. Right-click **Forward Lookup Zones → New Zone…** → Next.
2. **Zone Type: Primary zone.** The box **Store the zone in Active Directory** is **grey**. That's normal: we have no Active Directory yet. → Next.
3. **Zone name:** `asnetworkzone.com` → Next.
4. **Zone File:** **Create a new file with this file name** → `asnetworkzone.com.dns` (it is saved in `C:\Windows\System32\dns`) → Next.
5. **Dynamic Update:** choose **Allow both nonsecure and secure dynamic updates** (the teacher's choice; a warning appears, it's fine for a lab) → Next → **Finish**.

**You should see:** `asnetworkzone.com` under Forward Lookup Zones, with two records already inside: **SOA** and **NS**.

> 💡 **Dynamic update** means computers may add their **own** A record automatically. "Allow only secure" is grey because it needs Active Directory.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Add-DnsServerPrimaryZone -Name "asnetworkzone.com" -ZoneFile "asnetworkzone.com.dns" -DynamicUpdate NonsecureAndSecure
```
</details>

### 📸 What I did (Dec 12, 2026)

**1. New Zone Wizard: Welcome** → Next. (Then **Zone Type: Primary zone**; the AD box is grey because there is no Active Directory.)

![New Zone Wizard](../screenshots/17-new-zone-welcome.png)

**2. Zone name:** `asnetworkzone.com`. Note: the zone name is the **domain**, not the server's name.

![Zone name](../screenshots/18-zone-name-asnetworkzone.png)

**3. Zone File:** **Create a new file** → `asnetworkzone.com.dns`. The text under "Use this existing file" shows the folder: `%SystemRoot%\system32\dns` = **`C:\Windows\System32\dns`**.

![Zone file](../screenshots/19-zone-file-new.png)

**4. Dynamic Update:** the **middle** option, like the teacher: **Allow both nonsecure and secure dynamic updates**. The yellow ⚠️ warns that any computer could change records. OK for a lab, not for a company. The first option is grey (it needs Active Directory).

![Dynamic update](../screenshots/20-dynamic-update-middle.png)

**5. Summary:** Name asnetworkzone.com · Type **Standard Primary** · Lookup type **Forward** · File asnetworkzone.com.dns → **Finish**.

![Completing](../screenshots/21-completing-forward-zone.png)

**6. The zone is there:** Type **Standard Primary**, Status **Running**, DNSSEC Status **Not Signed** (we sign it in Step 9).

![Zone created](../screenshots/22-forward-zone-standard-primary.png)

**7. Inside the zone:** 2 records made by Windows: **SOA** (Start of Authority: the zone's settings, serial number `[1]`, primary server `winsrvasnz01.`) and **NS** (Name Server: who serves this zone). The server shows as `winsrvasnz01.` with no domain yet: after the DNS suffix in Step 5 it becomes the full name.

![SOA and NS](../screenshots/23-forward-zone-soa-ns.png)

**Where is the zone file?** `C:\Windows\System32\dns\asnetworkzone.com.dns`. It's a plain text file: the zone's database. Copy it to keep a **backup**. To see it in PowerShell:

```powershell
Get-ChildItem C:\Windows\System32\dns
Get-Content C:\Windows\System32\dns\asnetworkzone.com.dns
```

**What I saw:** the `dns` folder holds `asnetworkzone.com.dns` (my zone), `CACHE.DNS` (the Root Hints list), `TrustAnchors.dns` (for DNSSEC) and a `backup` folder. Inside my zone file: the **SOA** line with **serial number 1**, **refresh 900** seconds (15 min: how often a secondary checks for changes), **retry 600** (10 min: try again if that check failed), **expire 86400** (1 day: a secondary stops answering if it can't reach the primary that long), **default TTL 3600** (1 hour: how long others may remember an answer). Then the **NS** line, and "Zone records" is still empty: we add A records in Step 4.

![Zone file contents](../screenshots/24-zone-file-contents-powershell.png)

---

## Step 3 — Reverse lookup zone (IP → name)

1. Right-click **Reverse Lookup Zones → New Zone…** → Next → **Primary zone** → Next.
2. **IPv4 Reverse Lookup Zone** → Next.
3. **Network ID:** `192.168.0` → Next. Windows names the zone **`0.168.192.in-addr.arpa`** (the IP written backwards; that's how reverse zones work).
4. Keep the suggested file name → Next.
5. **Allow both nonsecure and secure dynamic updates** → Next → **Finish**.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Add-DnsServerPrimaryZone -NetworkId "192.168.0.0/24" -ZoneFile "0.168.192.in-addr.arpa.dns" -DynamicUpdate NonsecureAndSecure
```
</details>

### 📸 What I did (Dec 13, 2026)

**1. Right-click Reverse Lookup Zones → New Zone…**

![New Zone menu](../screenshots/25-reverse-new-zone-menu.png)

**2. Welcome** → Next.

![Welcome](../screenshots/26-reverse-wizard-welcome.png)

**3. Zone Type: Primary zone.** This page also explains the other two types: **Secondary** = a copy from another server (load balance + fault tolerance), **Stub** = only NS, SOA and glue A records. The AD box is grey (no domain controller).

![Zone type](../screenshots/27-reverse-zone-type-primary.png)

**4. IPv4 Reverse Lookup Zone** → Next.

![IPv4](../screenshots/28-reverse-ipv4.png)

**5. ❌ My mistake: Network ID `198.168.0`** instead of `192.168.0`. The same typo I made in Lab 02 (198 vs 192)! The zone name below shows it too: `0.168.198.in-addr.arpa`. I didn't notice and clicked Next.

![Mistake: 198](../screenshots/29-mistake-network-id-198.png)

**6. Zone file:** `0.168.198.in-addr.arpa.dns`: the wrong number again.

![Zone file with 198](../screenshots/30-mistake-zone-file-198.png)

**7. Dynamic update:** the middle option (correct).

![Dynamic update](../screenshots/31-reverse-dynamic-update-middle.png)

**8. Summary:** Name `0.168.198.in-addr.arpa`, Standard Primary, Reverse. → Finish.

![Summary with 198](../screenshots/32-mistake-completing-198.png)

**9. The wrong zone was created:** `0.168.198.in-addr.arpa`. It works, but it is for the network `198.168.0.x`, and our servers are on `192.168.0.x`. So PTR records for .101/.102/.103 can't go in it, and `nslookup 192.168.0.103` would fail.

![Wrong zone created](../screenshots/33-mistake-zone-0-168-198-created.png)

> 💡 **Lesson:** before clicking Next, read the **zone name** the wizard builds at the bottom. Read it backwards: `0.168.198` → `198.168.0`. Is that my network?

**The fix:** delete the wrong zone and create it again with `192.168.0`.

1. Right-click `0.168.198.in-addr.arpa` → **Delete** → **Yes**.
2. Do Step 3 again with Network ID **`192.168.0`**. The zone must be **`0.168.192.in-addr.arpa`**.

```powershell
Remove-DnsServerZone -Name "0.168.198.in-addr.arpa" -Force
Add-DnsServerPrimaryZone -NetworkId "192.168.0.0/24" -ZoneFile "0.168.192.in-addr.arpa.dns" -DynamicUpdate NonsecureAndSecure
```

**10. Fixed ✅** I deleted the wrong zone and ran the wizard again. Network ID **`192.168.0`**, and the zone name at the bottom reads **`0.168.192.in-addr.arpa`**: backwards = 192.168.0 ✅.

![Fixed: 192](../screenshots/34-fixed-network-id-192.png)

**11. The right zone:** only `0.168.192.in-addr.arpa` under Reverse Lookup Zones, with SOA and NS inside. The 198 zone is gone.

![Right zone](../screenshots/35-fixed-zone-0-168-192.png)

---

## Step 4 — A records + PTR records

1. Right-click **asnetworkzone.com** (forward zone) → **New Host (A or AAAA)…**
2. **Name:** `WinSrvAsNZ01` · **IP address:** `192.168.0.101` · tick **Create associated pointer (PTR) record** → **Add Host** → OK.
3. Same window, add `WinSrvAsNZ02` → `192.168.0.102` (tick PTR) → Add Host.
4. Add `WinSrvAsNZ03` → `192.168.0.103` (tick PTR) → Add Host → **Done**.
5. Click the **reverse zone** and press **F5** (refresh).

**You should see:** three **Host (A)** records in the forward zone, and three **Pointer (PTR)** records in the reverse zone (IP first, then name).

> 💡 If 2019's own A record is already there (dynamic update may add it), Windows says the record exists. That's fine: skip it.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Add-DnsServerResourceRecordA -ZoneName "asnetworkzone.com" -Name "WinSrvAsNZ01" -IPv4Address 192.168.0.101 -CreatePtr
Add-DnsServerResourceRecordA -ZoneName "asnetworkzone.com" -Name "WinSrvAsNZ02" -IPv4Address 192.168.0.102 -CreatePtr
Add-DnsServerResourceRecordA -ZoneName "asnetworkzone.com" -Name "WinSrvAsNZ03" -IPv4Address 192.168.0.103 -CreatePtr
Get-DnsServerResourceRecord -ZoneName "asnetworkzone.com"
Get-DnsServerResourceRecord -ZoneName "0.168.192.in-addr.arpa"
```
</details>

### 📸 What I did (Dec 13, 2026)

**1. Right-click asnetworkzone.com → New Host (A or AAAA)…** The menu also shows other record types: **New Alias (CNAME)**, **New Mail Exchanger (MX)**, and **DNSSEC** (Step 9).

![New Host menu](../screenshots/36-new-host-menu.png)

**2. WINSRVASNZ01**, PTR ticked. The FQDN box fills itself: `WINSRVASNZ01.asnetworkzone.com.` ⚠️ In this screenshot the IP box shows `192.168.0.1` (the gateway!). Always check the last number before **Add Host**. In the final list it is `192.168.0.101` ✅.

![Host 01](../screenshots/37-new-host-01-ip-typing.png)

**3. "The host record WINSRVASNZ01.asnetworkzone.com was successfully created."** The window stays open for the next one.

![Host 01 created](../screenshots/38-host-01-created.png)

**4. WINSRVASZ02 → 192.168.0.102**, PTR ticked.

![Host 02](../screenshots/39-new-host-02.png)

![Host 02 created](../screenshots/40-host-02-created.png)

**5. WINSRVASZ03 → 192.168.0.103**, PTR ticked.

![Host 03](../screenshots/41-new-host-03.png)

![Host 03 created](../screenshots/42-host-03-created.png)

**6. Forward zone:** 3 **Host (A)** records: WINSRVASNZ01 → .101, WINSRVASZ02 → .102, WINSRVASZ03 → .103 ✅.

![3 A records](../screenshots/43-forward-zone-three-a-records.png)

**7. Reverse zone:** 3 **Pointer (PTR)** records made by the tick: 192.168.0.101 → WINSRVASNZ01.asnetworkzone.com, .102 → WINSRVASZ02…, .103 → WINSRVASZ03… ✅. The SOA serial went up to **[6]**: every change raises it.

![3 PTR records](../screenshots/44-reverse-zone-three-ptr-records.png)

> 💡 **Names:** I used **WINSRVASZ02** and **WINSRVASZ03** (no "N"), because those are my real computer names. The teacher's are WinSrvAsNZ02/03. Rule: the A record must match the computer's real host name (`hostname`).

**8. Check:** `hostname` on 2022 = **WINSRVASZ02**, on 2025 = **WINSRVASZ03**. Both match my A records ✅. So I **keep** my own names and don't rename 2025 (Step 0d is skipped).

![2022 hostname](../screenshots/45-2022-hostname-winsrvasz02.png)

![2025 hostname](../screenshots/46-2025-hostname-winsrvasz03.png)

---

## Step 5 — DNS suffix + test with nslookup

Our servers are in a **workgroup** (no domain), so Windows doesn't know they belong to `asnetworkzone.com`. A **DNS suffix** tells it.

**5a. Add the suffix on 2019:** `Win+R` → `sysdm.cpl` → **Computer Name** tab → **Change…** → **More…** → **Primary DNS suffix of this computer:** `asnetworkzone.com` → OK → OK → OK → **restart**.

**5b. Test.** After the restart, PowerShell on 2019:

```powershell
nslookup WinSrvAsNZ02
nslookup 192.168.0.103
```

**How to read it:** the first two lines (**Server / Address**) say **which DNS server answered** (it should be 192.168.0.101). The next lines (**Name / Address**) are the answer: the FQDN and the IP.

**You should see:** `WinSrvAsNZ02.asnetworkzone.com` → `192.168.0.102`, and `192.168.0.103` → `WinSrvAsNZ03.asnetworkzone.com`.

> 💡 **Interview question:** "Have you ever set a DNS suffix? Why?" Answer: so servers that stay in a workgroup still get full domain names (FQDNs).

> 💡 Doing the same suffix on 2022 and 2025 is good too (we do it in Steps 7 and 8).

### 📸 What I did (Dec 13, 2026)

**1. `sysdm.cpl` → Computer Name tab.** Full computer name **WINSRVASNZ01**, Workgroup **WORKGROUP**. → **Change…**

![System Properties](../screenshots/47-sysdm-computer-name-tab.png)

**2. More… → Primary DNS suffix of this computer: `asnetworkzone.com`** → OK.

![DNS suffix](../screenshots/48-dns-suffix-asnetworkzone.png)

**3. I also renamed 2019 to WINSRVASZ01** (no "N"), so all three names match: ASZ01, ASZ02, ASZ03. Full computer name: `WINSRVASZ01.asnetworkzone.com`. Windows: "You must restart". → Restart.

![Rename to ASZ01](../screenshots/49-mistake-name-changed-asz01-restart.png)

> 💡 **Lesson:** rename a server **before** you make its DNS records. I renamed after Step 4, so DNS still had the old name WINSRVASNZ01. A DNS record is like a phone contact: if your friend changes their name, the contact does not update by itself.

**4. After the restart, `ipconfig /all`:** Host Name **WINSRVASZ01**, **Primary Dns Suffix: asnetworkzone.com**, **DNS Suffix Search List: asnetworkzone.com** ✅ (now short names get `.asnetworkzone.com` added automatically).

![ipconfig after rename](../screenshots/50-ipconfig-winsrvasz01-suffix.png)

**5. 🎉 Dynamic update live!** In DNS Manager (F5) a new record **winsrvasz01 → 192.168.0.101** appeared by itself (small letters = Windows wrote it). The **SOA** and **NS** also changed to **winsrvasz01.asnetworkzone.com** (the full name, thanks to the suffix). The old **WINSRVASNZ01** was still there.

![Dynamic update added winsrvasz01](../screenshots/51-dynamic-update-winsrvasz01-added.png)

**6. Cleanup:** right-click **WINSRVASNZ01** → Delete (with its PTR). Now: SOA, NS, winsrvasz01, WINSRVASZ02, WINSRVASZ03 ✅.

![Old record deleted](../screenshots/52-old-asnz01-deleted.png)

**7. Reverse zone:** the PTR for **.101** is gone too (it was deleted together with the old name). Only .102 and .103 are left. So .101 needs a new PTR pointing to **winsrvasz01.asnetworkzone.com**.

![PTR .101 missing](../screenshots/53-reverse-ptr-101-missing.png)

**8. `ipconfig /registerdns`** = "tell the DNS server my name and IP again". After F5 the PTR came back: **192.168.0.101 → WINSRVASZ01.asnetworkzone.com** ✅. SOA serial now **[9]**.

![registerdns](../screenshots/54-registerdns-ptr-101-back.png)

**9. 🎉 nslookup tests:** every answer came from **Server: WINSRVASZ01.asnetworkzone.com / 192.168.0.101** (my DNS server).
- `nslookup WINSRVASZ02` → **WINSRVASZ02.asnetworkzone.com, 192.168.0.102** (forward zone: name → IP) ✅
- `nslookup 192.168.0.103` → **WINSRVASZ03.asnetworkzone.com** (reverse zone: IP → name) ✅
- `nslookup winsrrvasz01` (typo: double r) → **Non-existent domain** ❌. DNS answered "no such name". A typo, not a broken DNS!
- `nslookup winsrvasz01` → **winsrvasz01.asnetworkzone.com, 192.168.0.101** ✅

I typed only short names, and the answer came back with `.asnetworkzone.com`: that's the **DNS suffix** working. And the Server line shows a name (not *UnKnown*) because .101 has a PTR.

![nslookup tests](../screenshots/55-nslookup-tests.png)

### 📘 Study note: the `nslookup` command

**nslookup = "name server lookup".** It asks a DNS server a question and shows you the answer. It's the #1 tool to check "is DNS working?". It works in both Command Prompt and PowerShell.

**1. Name → IP (uses the forward zone):**

```
C:\> nslookup WinSrvAsNZ02
Server:  WinSrvAsNZ01.asnetworkzone.com     ← WHO answered (the DNS server)
Address:  192.168.0.101

Name:    WinSrvAsNZ02.asnetworkzone.com     ← the ANSWER
Address:  192.168.0.102
```

**2. IP → name (uses the reverse zone):** `nslookup 192.168.0.103` → `Name: WinSrvAsNZ03.asnetworkzone.com`

**3. Ask a specific DNS server** (put its IP second): `nslookup WinSrvAsNZ01 192.168.0.102` → asks 2022 instead of your default. Great for testing the secondary.

**4. Ask for a record type:** `nslookup -type=SOA asnetworkzone.com` · `nslookup -type=NS asnetworkzone.com`

**5. Interactive mode:** type `nslookup` alone → you get a `>` prompt → type names one after another → `server 192.168.0.102` switches server → `set type=PTR` changes the type → `exit` to leave.

| You see | It means |
| --- | --- |
| `Server: UnKnown` | The DNS server has no PTR for its own IP. The answer below can still be correct. Fix: PTR for .101 (Step 4). |
| `Non-existent domain` | DNS answered "no such name". Typo, or the A/PTR record is missing. |
| `DNS request timed out` | Nobody answered. DNS service stopped, wrong DNS IP, or port 53 blocked. |
| `Non-authoritative answer` | The answer came from a server that doesn't own the zone (a copy or a cache). Normal on 2025 (stub). |

**The PowerShell version: `Resolve-DnsName`**

```powershell
Resolve-DnsName WinSrvAsNZ02                         # name → IP
Resolve-DnsName 192.168.0.103                        # IP → name
Resolve-DnsName WinSrvAsNZ01 -Server 192.168.0.102   # ask 2022
Resolve-DnsName asnetworkzone.com -Type SOA          # one record type
```

> 💡 `ping WinSrvAsNZ02` also uses DNS, but it tests two things at once (DNS **and** the network). `nslookup` tests **only DNS**, so it tells you exactly where a problem is.

> 💡 Interview: "How do you check DNS?" → `nslookup` (name and IP), `ipconfig /all` (which DNS server I use), `ipconfig /flushdns` (clear the local cache), `ipconfig /displaydns` (see the cache).

---

## Step 6 — Allow zone transfers to .102 and .103 (on 2019)

Before 2022 and 2025 may copy our zone, the primary must allow it. This also stops strangers from downloading our whole phone book.

1. Right-click **asnetworkzone.com → Properties → Zone Transfers** tab.
2. Tick **Allow zone transfers** → **Only to the following servers** → **Edit…** → add `192.168.0.102` and `192.168.0.103` → OK. (A red ❌ next to an IP is OK now: those servers don't run DNS yet.)
3. Click **Notify…** → **The following servers** → add `192.168.0.102` and `192.168.0.103` → OK.
4. **Apply → OK.**
5. Do the **same** on the reverse zone `0.168.192.in-addr.arpa`.

> 💡 **Notify** = 2019 rings the others when something changes, so they copy the update quickly.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
foreach ($z in "asnetworkzone.com","0.168.192.in-addr.arpa") {
  Set-DnsServerPrimaryZone -Name $z -SecureSecondaries TransferToSecureServers -SecondaryServers 192.168.0.102,192.168.0.103 -Notify NotifyServers -NotifyServers 192.168.0.102,192.168.0.103
}
```
</details>

### 📸 What I did (Dec 13, 2026)

**1. Properties was grey at first.** I right-clicked the zone while **Forward Lookup Zones** was still selected. Fix: **left-click** the zone first, then right-click → **Properties**.

![Properties menu](../screenshots/56-zone-properties-menu.png)

**2. General tab:** Status **Running**, Type **Primary**, file `asnetworkzone.com.dns`, Dynamic updates **Nonsecure and secure** (with the warning). Replication: *Not an Active Directory-integrated zone*.

![General tab](../screenshots/57-zone-properties-general.png)

**3. Zone Transfers → Only to the following servers → Edit:** I added `192.168.0.102`. A red ❌ and *"A timeout occurred…"*: normal, because 2022 doesn't run DNS yet. The **Server FQDN** column still shows **WINSRVASZ02.asnetworkzone.com**: found through my reverse zone (PTR) ✅.

![Allow transfers .102](../screenshots/58-allow-transfers-102-timeout.png)

![Forward: .102 only](../screenshots/59-forward-transfers-102-only.png)

**4. The same on the reverse zone** (right-click → Properties → Zone Transfers). The reverse zone has a **WINS-R** tab instead of WINS.

![Reverse properties](../screenshots/60-reverse-properties-menu.png)

![Typing .102](../screenshots/61-reverse-allow-typing-102.png)

![Reverse .102 timeout](../screenshots/62-reverse-allow-102-timeout.png)

![Reverse .102 only](../screenshots/63-reverse-transfers-102-only.png)

**5. Then I added `192.168.0.103` to both zones:** forward and reverse now allow transfers only to **.102 (WINSRVASZ02)** and **.103 (WINSRVASZ03)** ✅.

![Forward .102 + .103](../screenshots/64-forward-transfers-102-103.png)

![Reverse .102 + .103](../screenshots/65-reverse-allow-102-103.png)

**6. Notify… → Automatically notify → The following servers: .102 and .103** (red ❌ timeout again: normal for now). Done on both zones. → OK → Apply.

![Notify](../screenshots/66-notify-102-103.png)

![Notify validating](../screenshots/67-notify-validating.png)

---

## Step 7 — Secondary zone on 2022 (.102)

1. **DNS settings on 2022:** `ncpa.cpl` → IPv4 → **Preferred `192.168.0.102`**, **Alternate `192.168.0.101`** → OK.
2. **Install DNS Server** the same way as Step 1 (check the server is **WINSRVASNZ02 / 192.168.0.102**).
3. `dnsmgmt.msc` → right-click **Forward Lookup Zones → New Zone… → Secondary zone** → Next.
4. **Zone name:** `asnetworkzone.com` → Next.
5. **Master DNS Servers:** type `192.168.0.101` → Enter. A **green ✅** means 2022 can reach 2019. → Next → **Finish**.
6. Same for the reverse zone: **Reverse Lookup Zones → New Zone → Secondary → IPv4 → Network ID `192.168.0` → master `192.168.0.101` → Finish**.
7. Click the zones. The **records appear by themselves**. If not, wait a minute, or right-click the zone → **Transfer from Master**.
8. Add the DNS suffix `asnetworkzone.com` (Step 5a) and test: `nslookup WinSrvAsNZ01`.

**How to tell it is a secondary:** right-click the zone: there is **no "New Host"**. And **Properties → General → Type: Secondary**.

> 💡 A red ❌ at the master means 2022 can't reach 2019 on port 53. Check `ping 192.168.0.101` first. The firewall can stay **on**: installing DNS opens port 53 by itself.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.0.102,192.168.0.101
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerSecondaryZone -Name "asnetworkzone.com" -ZoneFile "asnetworkzone.com.dns" -MasterServers 192.168.0.101
Add-DnsServerSecondaryZone -NetworkId "192.168.0.0/24" -ZoneFile "0.168.192.in-addr.arpa.dns" -MasterServers 192.168.0.101
```
</details>

### 📸 What I did (Dec 13, 2026)

**7a. DNS settings on 2022:** `ncpa.cpl` → Ethernet0 → Properties → IPv4. IP `192.168.0.102`, mask /24, gateway .1 (unchanged). **Preferred DNS `192.168.0.102`** (itself), **Alternate `192.168.0.101`** (the primary) ✅.

![ncpa Ethernet0](../screenshots/68-2022-ncpa-ethernet0.png)

![IPv4 item](../screenshots/69-2022-ethernet-properties-ipv4.png)

![DNS .102 / .101](../screenshots/70-2022-dns-102-alt-101.png)

**7b. Installed DNS with PowerShell this time** (no wizard): `Install-WindowsFeature DNS -IncludeManagementTools` → **Success: True, Restart Needed: No**. Check: `Get-WindowsFeature DNS` → **[X] DNS Server Installed** ✅. One line instead of 8 wizard pages!

![Installing](../screenshots/71-2022-install-dns-progress.png)

![Installed](../screenshots/72-2022-install-dns-success.png)

**7c. Secondary zone (forward):** New Zone → **Secondary zone** → name `asnetworkzone.com` → Master **192.168.0.101**: green ✅ **WINSRVASZ01…, Validated OK** (2022 reaches 2019 on port 53, firewall still on) → Finish (Type: **Secondary**, Lookup: Forward).

![Secondary](../screenshots/73-2022-zone-type-secondary.png)

![Zone name](../screenshots/74-2022-zone-name.png)

![Master .101 OK](../screenshots/75-2022-master-101-green-ok.png)

![Completing](../screenshots/76-2022-completing-secondary.png)

**🎉 The records copied by themselves:** SOA (serial **[7]**, same as 2019), NS, winsrvasz01, WINSRVASZ02, WINSRVASZ03. I typed **zero** records on 2022. That's a **zone transfer**.

![Records copied](../screenshots/77-2022-secondary-records-copied.png)

**7d. Secondary zone (reverse):** Network ID **192.168.0** → `0.168.192.in-addr.arpa` ✅ (no typo this time!) → master .101 green **OK** → Finish (Secondary, Reverse). After F5: the 3 PTR records copied, SOA serial **[9]** like 2019 ✅.

![Network ID 192](../screenshots/78-2022-reverse-network-id-192.png)

![Master OK](../screenshots/79-2022-reverse-master-101-ok.png)

![Completing](../screenshots/80-2022-reverse-completing-secondary.png)

![PTR copied](../screenshots/81-2022-reverse-ptr-copied.png)

**7e. DNS suffix `asnetworkzone.com` on 2022** → restart. Then `nslookup winsrvasz01` and `nslookup 192.168.0.101`: **Server: WINSRVASZ02.asnetworkzone.com / 192.168.0.102**. 2022 answers **by itself** from its own read-only copy ✅ (no need to ask 2019).

![2022 suffix](../screenshots/82-2022-dns-suffix.png)

![2022 nslookup](../screenshots/83-2022-nslookup-answers-from-102.png)

> 💡 **DNS suffix in one line:** it's the server's **surname**. Host name `WINSRVASZ02` + suffix `asnetworkzone.com` = full name (FQDN) `WINSRVASZ02.asnetworkzone.com`. Workgroup servers need it set by hand; servers that join a domain get it automatically.

---

## Step 8 — Stub zone on 2025 (.103)

1. **DNS settings on 2025:** Preferred `192.168.0.103`, Alternate `192.168.0.101`.
2. **Install DNS Server** (check **WINSRVASNZ03 / 192.168.0.103**). 2025 can be slow in VMware Workstation. Be patient.
3. `dnsmgmt.msc` → **Forward Lookup Zones → New Zone… → Stub zone** → zone name `asnetworkzone.com` → keep the file name → master `192.168.0.101` → **Finish**.
4. Click the zone. You should see **only** SOA, NS and an A record for the DNS server(s). **Not** all three host records. That's correct for a stub.
5. Add the DNS suffix and test: `nslookup WinSrvAsNZ02`. It still works: the stub asks 2019 for the answer.

> 💡 **Why a stub?** It always knows **who** to ask for `asnetworkzone.com`, even if those DNS servers change later. It doesn't store the full phone book.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.0.103,192.168.0.101
Install-WindowsFeature DNS -IncludeManagementTools
Add-DnsServerStubZone -Name "asnetworkzone.com" -ZoneFile "asnetworkzone.com.dns" -MasterServers 192.168.0.101
```
</details>

### 📸 What I did (Dec 13, 2026)

**8a. DNS on 2025:** was `192.168.0.1` (gateway). Now **Preferred `192.168.0.103`**, **Alternate `192.168.0.101`** ✅.

![2025 DNS](../screenshots/84-2025-dns-103-alt-101.png)

**8b. PowerShell install:** **Success True, Restart No** → **[X] DNS Server Installed** ✅. (DHCP from Lab 06 stays untouched.)

![2025 install](../screenshots/85-2025-install-dns-success.png)

**8c. Stub zone:** New Zone → **Stub zone** ("only NS, SOA, and possibly glue Host (A) records… not authoritative") → `asnetworkzone.com` → file `asnetworkzone.com.dns` → master **192.168.0.101 OK** ✅ → Finish (Type **Stub**).

![Stub](../screenshots/86-2025-zone-type-stub.png)

![Zone name](../screenshots/87-2025-zone-name.png)

![Zone file](../screenshots/88-2025-zone-file.png)

![Master OK](../screenshots/89-2025-master-101-ok.png)

![Completing](../screenshots/90-2025-completing-stub.png)

**The stub has only 3 records:** **SOA**, **NS** (winsrvasz01.asnetworkzone.com) and the **glue A** record **winsrvasz01 → 192.168.0.101**. No WINSRVASZ02 or 03: a stub knows **who** has the phone book, not the whole book ✅. Compare with 2022 (secondary), which has every record.

![Stub records](../screenshots/91-2025-stub-soa-ns-a-only.png)

**8d. DNS suffix on 2025 → restart → `nslookup winsrvasz02`:**

![2025 suffix](../screenshots/92-2025-dns-suffix.png)

![2025 nslookup](../screenshots/93-2025-nslookup-unknown-non-authoritative.png)

How to read this answer, line by line:

| Line | Meaning |
| --- | --- |
| `DNS request timed out` + `Server: UnKnown` | nslookup first asks "what is the **name** of my DNS server 192.168.0.103?" (an IP → name question). 2025 has **no reverse zone**, so nobody answers in time → *UnKnown*. Only a cosmetic problem. |
| `Address: 192.168.0.103` | 2025 itself answered ✅ |
| `Non-authoritative answer:` | 2025 does **not own** this zone (it's only a stub). It asked 2019 behind the scenes and passed the answer on. |
| `winsrvasz02.asnetworkzone.com → 192.168.0.102` | The correct answer ✅, even though WINSRVASZ02 is **not** in the stub. |

**Fix for *UnKnown* (extra, not in the teacher's class):** give 2025 a reverse zone too, as a stub: New Zone → **Stub** → Reverse → IPv4 → `192.168.0` → master `192.168.0.101`. (Zone transfers to .103 are already allowed on 2019's reverse zone.)

**8e (extra). Reverse stub on 2025:** New Zone → **Stub** → IPv4 reverse → `192.168.0` (`0.168.192.in-addr.arpa`) → master .101 OK → Finish (Stub, Reverse). Inside: only **SOA** (serial [11]) and **NS**. No glue A here: the name server's name (`winsrvasz01.asnetworkzone.com`) lives in the *forward* zone, so the reverse zone doesn't need to "glue" it.

![Stub](../screenshots/94-2025-rev-stub-type.png)

![192.168.0](../screenshots/95-2025-rev-network-id-192.png)

![File](../screenshots/96-2025-rev-zone-file.png)

![Master OK](../screenshots/97-2025-rev-master-ok.png)

![Completing](../screenshots/98-2025-rev-completing-stub.png)

![SOA + NS](../screenshots/99-2025-rev-stub-soa-ns.png)

**Result:** the first try (zone still loading) still said *UnKnown*. A moment later: **Server: WINSRVASZ03.asnetworkzone.com** ✅, no timeout. `nslookup 192.168.0.102` → **WINSRVASZ02.asnetworkzone.com** (IP → name through the reverse stub) ✅.

![Fixed](../screenshots/100-2025-nslookup-fixed-winsrvasz03.png)

### 📘 Study note: SOA, NS and glue A records

These are the 3 records a **stub zone** keeps. Every zone (primary and secondary too) has them.

| Record | Full name | Simple meaning | In my lab |
| --- | --- | --- | --- |
| **SOA** | Start of Authority | The zone's **ID card / settings**: which server is the primary (the boss), the admin's email (`hostmaster`), the **serial number** (version; +1 on every change), and the timers: **refresh** (how often copies check for changes, 900 s), **retry** (600 s), **expire** (a copy stops answering after 1 day without the primary), **TTL** (how long others may remember an answer, 1 h). There is **exactly one** SOA per zone. | `[serial], winsrvasz01.asnetworkzone.com., hostmaster.…` |
| **NS** | Name Server | **Who** serves this zone: the list of DNS servers that hold it. Written as a **name**, not an IP. | `winsrvasz01.asnetworkzone.com.` |
| **A (glue)** | Host record used as "glue" | The **IP of the name server** listed in NS. Without it you'd know the server's *name* but not *where* it is: you'd need DNS to find the DNS server, a chicken-and-egg problem. The glue A record "sticks" the name to the IP. | `winsrvasz01 → 192.168.0.101` |

**How a stub uses them:** someone asks 2025 for `winsrvasz02`. 2025 checks its stub: **NS** says "winsrvasz01 serves this zone", **glue A** says "winsrvasz01 is at 192.168.0.101". So 2025 asks 192.168.0.101, gets the answer, and passes it back (**non-authoritative**). **SOA** tells 2025 how often to refresh this small list.

> 💡 Phone book picture: **SOA** = the cover page (publisher, edition number, when to get a new copy). **NS** = "the full book is kept at the WINSRVASZ01 office". **Glue A** = that office's street address.


---

## Step 9 — DNSSEC: sign the zone (on 2019)

1. Right-click **asnetworkzone.com → DNSSEC → Sign the Zone…** → Next.
2. **Customize zone signing parameters** → Next.
3. **Key Master:** keep 2019 → Next → Next.
4. **Key Signing Key (KSK):** click the existing key → **Edit…** (or **Add…**) → algorithm **RSA/SHA-256**, keep the default length → OK → Next.
5. **Zone Signing Key (ZSK):** keep the defaults → Next.
6. **Next Secure (NSEC):** keep **NSEC3** → Next.
7. **Trust Anchors:** leave unticked → Next → **Signing and Polling:** defaults → Next → Next → **Finish**.
8. Press **F5**. New records appear next to the old ones: **DNSKEY**, **RRSIG** (the signatures) and **NSEC3**.

| Key | Job |
| --- | --- |
| **KSK** (Key Signing Key) | Signs the zone's own keys (DNSKEY). |
| **ZSK** (Zone Signing Key) | Signs every normal record (A, PTR…). |
| **NSEC3** (Next Secure) | Proves a name does **not** exist, so nobody can fake "no such name". |

> 💡 To change settings later: **DNSSEC → Unsign the Zone**, then sign again.

<details><summary>💻 PowerShell way (click to open)</summary>

```powershell
Invoke-DnsServerZoneSign -ZoneName "asnetworkzone.com" -SignWithDefault -Force
Get-DnsServerResourceRecord -ZoneName "asnetworkzone.com" -RRType RRSIG | Select-Object -First 5
```
</details>

### 📸 What I did (Dec 13, 2026)

**9a. Started the wizard:** left-click the zone, then right-click **asnetworkzone.com → DNSSEC → Sign the Zone**. (Before signing: SOA serial **[9]**, 3 A records.) Welcome page → Next.

![DNSSEC menu](../screenshots/101-dnssec-sign-the-zone-menu.png)

![Wizard welcome](../screenshots/102-dnssec-wizard-welcome.png)

**9b. Customize zone signing parameters** → Next. Key Master = **WINSRVASZ01**.

![Customize](../screenshots/103-dnssec-customize-parameters.png)

**9c. The KSK (Key Signing Key):** RSA/SHA-256, **2048 bits**, signature validity **168 hours** (7 days), automatic rollover every **755 days** ✅.

![KSK intro](../screenshots/104-dnssec-ksk-intro.png)

![New KSK](../screenshots/105-dnssec-new-ksk-rsa-sha256-2048.png)

**9d. The ZSK (Zone Signing Key):** RSA/SHA-256, **1024 bits** (smaller, because it signs every record and is changed more often), record validity **240 hours**, rollover every **90 days** ✅.

![New ZSK](../screenshots/106-dnssec-new-zsk-1024.png)

**9e. NSEC3** (50 iterations, random salt of 8) → Trust Anchors: distribution **unticked** (we have no domain controller) → Signing and Polling: defaults (DS algorithm SHA-1 and SHA-256, TTL 3600).

![NSEC3](../screenshots/107-dnssec-nsec3.png)

![Trust anchors](../screenshots/108-dnssec-trust-anchors.png)

![Signing and polling](../screenshots/109-dnssec-signing-polling.png)

**9f. Summary → Next → "The zone has been successfully signed"** → Finish ✅.

![Summary](../screenshots/110-dnssec-summary.png)

![Signed](../screenshots/111-dnssec-signed-successfully.png)

**9g. F5: the signed zone.** The zone icon now has a 🔒 lock. SOA serial went **[9] → [10]**. New records: **4 DNSKEY** (two `256` = ZSK, two `257` = KSK; each has an active + a standby key), **RRSIG** signatures for NS, SOA, DNSKEY and NSEC3PARAM, **NSEC3PARAM** and **NSEC3** records with scrambled names (hashes of the real names, so nobody can read the list of names) ✅.

![Signed zone records](../screenshots/112-dnssec-records-dnskey-rrsig-nsec3.png)

**9h. Then I unsigned it:** **DNSSEC → Unsign the Zone**. All the DNSSEC records went away and the zone is back to normal: SOA serial **[11]**, NS, 3 A records ✅. (Every change, even unsigning, raises the serial, so 2022 copies the new version.)

![Unsign menu](../screenshots/113-dnssec-unsign-the-zone.png)

![Back to normal](../screenshots/114-dnssec-unsigned-back-to-normal.png)

> 🧠 **Lesson:** Sign → records get signatures (RRSIG) and keys (DNSKEY). Unsign → they are removed and the normal records stay. DNSSEC **signs**, it does **not** encrypt: anyone can still read the A records, but nobody can fake them.

---

## Finish

**Save to GitHub** (laptop):

```powershell
cd D:\Linux\Vergank
git add Wintel/Labs/Lab-07-DNS-Primary-Secondary-Stub Wintel/Labs/README.md
git commit -m "Lab 07: DNS primary, secondary, stub and DNSSEC"
git push
```

**Tell DHCP:** the DHCP scope on 2025 (Lab 06 Step 5) should hand out our DNS servers, so clients can use names.

## Verification checklist

- [ ] `hostname` on 2025 says `WINSRVASNZ03`
- [ ] 2019: forward zone `asnetworkzone.com` (Primary) and reverse zone `0.168.192.in-addr.arpa` (Primary)
- [ ] 3 A records and 3 PTR records
- [ ] `nslookup WinSrvAsNZ02` and `nslookup 192.168.0.103` answer from 192.168.0.101
- [ ] Zone Transfers: only to .102 and .103, Notify set (both zones)
- [ ] 2022: both zones are **Secondary** and show the records
- [ ] 2025: zone is **Stub** with only SOA, NS and A
- [x] 2019: zone signed, DNSKEY and RRSIG records visible
- [ ] Snapshots `before-DNS` exist; git pushed

## Troubleshooting

| Problem | Likely cause | Fix |
| --- | --- | --- |
| `nslookup` says *DNS request timed out* / *Server: UnKnown* | No PTR for the DNS server's own IP, or the server's DNS points elsewhere | Check the PTR for .101 exists; check Preferred DNS in `ncpa.cpl` |
| `Non-existent domain` | Typo in the name, or the A record is missing | Check the record in the forward zone; check spelling |
| Red ❌ at the master on 2022/2025 | Can't reach 2019 on port 53 | `ping 192.168.0.101`; check 2019's DNS service is running |
| Secondary zone is empty / "Zone not loaded" | Transfers not allowed for this IP | Step 6 again on **both** zones; then **Transfer from Master** |
| Names work only with the full FQDN | No DNS suffix | Step 5a |

## Quick-check questions

1. Forward lookup zone resolves ____ → ____. *(name → IP)*
2. Where can you create new records: primary, secondary or stub? *(only primary)*
3. Which three record types does a stub zone hold? *(SOA, NS, A)*
4. What does the tick "Create associated pointer (PTR) record" do? *(adds the reverse entry automatically)*
5. Why is "Allow only secure dynamic updates" grey? *(needs Active Directory)*
6. Does DNSSEC encrypt records? *(No, it signs them)*
7. Which port does DNS use, and which protocol carries zone transfers? *(53; TCP)*

[← All labs](../../README.md)
