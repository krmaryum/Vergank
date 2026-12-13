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
- [ ] Step 3: Reverse lookup zone `192.168.0`
- [ ] Step 4: A records + PTR records for the three servers
- [ ] Step 5: DNS suffix + test with `nslookup`
- [ ] Step 6: Allow zone transfers to .102 and .103
- [ ] Step 7: Secondary zone on 2022 (.102)
- [ ] Step 8: Stub zone on 2025 (.103)
- [ ] Step 9: DNSSEC: sign the zone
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

### 📸 What I did

*(Screenshots come here.)*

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

### 📸 What I did

*(Screenshots come here.)*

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

### 📸 What I did

*(Screenshots come here.)*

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

### 📸 What I did

*(Screenshots come here.)*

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

### 📸 What I did

*(Screenshots come here.)*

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

### 📸 What I did

*(Screenshots come here.)*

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

### 📸 What I did

*(Screenshots come here.)*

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
- [ ] 2019: zone signed, DNSKEY and RRSIG records visible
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
