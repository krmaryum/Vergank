# Lab 06: Move DHCP from Server 2019 to Server 2025

**Language:** English | [Roman Urdu](../Roman-Urdu/Lab-Move-DHCP-to-2025-ur.md)

In Lab 05 I made Server 2019 my DHCP server. In the Day 06 class, my teacher (Vergank Panchal) used **Server 2025** as the DHCP server. In this lab I **remove** DHCP from 2019 and **build it again on 2025**, using the same settings as the teacher.

[← All labs](../../README.md) · Lab 06 · Before this: [Lab 05 (DHCP split scope)](../../Lab-05-DHCP-Split-Scope/English/Lab-DHCP-Split-Scope.md)

> ✅ **Done** (Dec 12–13, 2026). 46 of my own screenshots, with my mistakes and fixes.

## 🗺 Roadmap (the whole lab on one page)

![Lab 06 roadmap poster](../Lab-06-Roadmap-Poster-en.png)

## ✅ My progress

- [x] Step 1: Snapshot 2019, then remove the DHCP role (restart done)
- [x] Step 2: Check that VMware's own DHCP is still off
- [x] Step 3: Install DHCP on 2025 (.103)
- [x] Step 4: Complete DHCP configuration
- [x] Step 5: Create the scope `ASNetworkZone Lab`
- [x] Step 6: Test from the 2022 client (`ipconfig /release`, `/renew`)

## What changes in this lab

| VM | IP | Before (Lab 05) | After (Lab 06) |
| --- | --- | --- | --- |
| Windows Server 2019 | `192.168.0.101` (static) | DHCP server | **No DHCP**. Normal server |
| Windows Server 2022 | `192.168.0.102` (static) | Second DHCP plan | **Client** for the test |
| Windows Server 2025 | `192.168.0.103` (static) | Client | **DHCP server** |

> 💡 **Why must the DHCP server keep a static IP?** It hands out addresses to everyone else. If its own address could change, the clients would not always find it. So a DHCP server always has a **fixed** IP.

**The teacher's scope (Day 06 class), which we build on 2025:**

| Setting | Value |
| --- | --- |
| Scope name | `ASNetworkZone Lab` (description: the date) |
| Range | `192.168.0.1` – `192.168.0.254`, mask `255.255.255.0` (/24) |
| Exclusions | Teacher: `192.168.0.1` – `192.168.0.20` and `192.168.0.103`. **Mine:** `192.168.0.1` – `192.168.0.20` and `192.168.0.101` – `192.168.0.103` |
| Lease | 9 hours (8-hour shift + 1 hour) |
| Router (gateway) | `192.168.0.1` |
| Domain / DNS | `asnetworkzone.com` / Teacher: `192.168.0.103`. **Mine:** `192.168.0.101`, then `192.168.0.102` (both hold the full zone after Lab 07) |
| Activate | Yes |

> 💡 **Why do I exclude .101 and .102 too?** In my lab, 2019 (`.101`) and 2022 (`.102`) use those addresses as **static** IPs. If DHCP gave `.101` to a PC, it would clash with 2019 (IP conflict). Rule: **exclude every static IP** that is inside the range.

## Step 1 — Remove DHCP from Server 2019

**Why remove it?** Two DHCP servers giving out the same range at the same time can give the **same IP to two PCs**. That is an **IP conflict**, and both PCs lose the network. So first we turn off the old server, then we build the new one.

**1a. Snapshot first.** In VMware click the 2019 VM → **VM → Snapshot → Take Snapshot** → name `before-removing-DHCP`. A snapshot is a **save point**: if something goes wrong, you can go back to this moment.

**1b. Remove the role:**

1. **Server Manager → Manage → Remove Roles and Features**.
2. **Before You Begin** → Next.
3. **Server Selection** → your server is already selected → Next.
4. **Server Roles** → **untick DHCP Server**. A popup asks to remove the **DHCP Server Tools** too → **Remove Features**. → Next.
5. **Features** → change nothing → Next.
6. **Confirmation** → tick **Restart the destination server automatically if required** → **Remove**.
7. Wait. The server restarts by itself.

**You should see:** after the restart, **DHCP** is gone from the left menu in Server Manager.

> 💡 Removing DHCP does **not** change 2019's own static IP (`192.168.0.101`). It only stops 2019 from giving IPs to other computers.

<details><summary>Same thing in PowerShell (optional)</summary>

```powershell
Uninstall-WindowsFeature DHCP -IncludeManagementTools -Restart
```
</details>

### 📸 What I did (Dec 12, 2026)

**1. I opened Add Roles and Features by habit.** No problem: on its first page there is a link **"Start the Remove Roles and Features Wizard"**. I clicked it.

![Remove link inside the Add wizard](../screenshots/01-add-wizard-remove-link.png)

**2. The Remove wizard opened.** Its checklist reminds you to save role data, move settings to another server, and tell users about downtime. In a company you would plan this in a change ticket. → Next.

![Remove wizard: Before you begin](../screenshots/02-remove-wizard-before-you-begin.png)

**3. Server Selection:** **WINSRVASNZ01, 192.168.0.101, Windows Server 2019 Datacenter**. The right server. ✅ → Next.

![Server selection](../screenshots/03-server-selection-2019-101.png)

**4. Server Roles:** **DHCP Server** is ticked, because it is installed.

![DHCP Server ticked](../screenshots/04-dhcp-server-ticked-before.png)

**5. I unticked it.** A popup asked to remove **DHCP Server Tools** (the management console). I clicked **Remove Features**: 2019 won't manage DHCP anymore.

![Remove DHCP tools popup](../screenshots/05-remove-dhcp-tools-popup.png)

**6. DHCP Server is now unticked.** → Next.

![DHCP Server unticked](../screenshots/06-dhcp-server-unticked.png)

**7. Features:** I changed nothing. → Next.

![Features page](../screenshots/07-features-no-change.png)

**8. Confirmation:** the list shows **DHCP Server** and **DHCP Server Tools**. I ticked **Restart automatically if required**. → **Remove**.

![Confirm removal](../screenshots/08-confirm-removal-auto-restart.png)

**9. Removal progress.**

![Removal progress](../screenshots/09-removal-progress.png)

**10. 2019 restarted by itself** to finish the removal. This is normal.

![Restarting](../screenshots/10-2019-restarting.png)

## Step 2 — Check that VMware's own DHCP is still off (host PC)

VMware has its own small DHCP service. If it is on, the client gets a wrong IP like `192.168.126.x` from VMware instead of from our Windows server. I turned it off in Lab 05 (Dec 9), so this is only a check.

1. VMware Workstation → **Edit → Virtual Network Editor**.
2. **Change Settings** (admin, click Yes).
3. Click **VMnet1** (Host-only).
4. **"Use local DHCP service to distribute IP address to VMs"** must be **unticked**. If it's ticked: untick → **Apply → OK**. If not: **Cancel**.

### 📸 What I did (Dec 12, 2026)

**1. The editor opens read-only** (everything grey). Click **Change Settings** (shield = admin).

![Virtual Network Editor read-only](../screenshots/11-vne-read-only.png)

**2. VMnet1 selected.** The **DHCP** column shows **"-"** for VMnet1 and VMnet2 (= off), and the box is unticked. ✅ Only VMnet8 (NAT) says Enabled. That's fine because our servers don't use NAT. I clicked **Cancel** because nothing needed to change.

![VMnet1 DHCP off](../screenshots/12-vne-vmnet1-dhcp-off.png)

## Step 3 — Install DHCP on Server 2025

1. **Snapshot** 2025: `before-DHCP-install`.
2. Open **PowerShell as Administrator** (right-click Start → Terminal/PowerShell (Admin)).
3. Check the static IP: `ipconfig /all` → **DHCP Enabled: No**, IPv4 `192.168.0.103`, mask `255.255.255.0`, gateway `192.168.0.1`.
4. Install the role:

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Get-WindowsFeature DHCP*
```

- `-IncludeManagementTools` also installs the DHCP console (`dhcpmgmt.msc`).
- `DHCP*` = everything whose name starts with DHCP.

**You should see:** `Success True`, `Restart Needed No`, and **[X] DHCP Server … Installed**.

### 📸 What I did (Dec 12, 2026)

**1. `ipconfig /all` on 2025.** Host name **WINSRVASZ03**, **DHCP Enabled: No** (static ✅), IPv4 `192.168.0.103`, mask `255.255.255.0`, gateway `192.168.0.1`. DNS shows `192.168.0.1` because I haven't done the Day 05 DNS lab yet.

![ipconfig on 2025](../screenshots/13-2025-ipconfig-static-103.png)

> 💡 The teacher's 2025 is named **WinSrvAsNZ03**. Mine is **WINSRVASZ03** (no N). I'll fix this in the DNS lab, because DNS names must match exactly.

**2. Installing.** PowerShell shows "Collecting data…" with a progress bar. 2025 is slow on VMware, so be patient.

![Install progress](../screenshots/14-install-dhcp-progress.png)

**3. Done:** Success **True**, Restart Needed **No**, and `Get-WindowsFeature` shows **[X] DHCP Server, Installed**. ✅

![Install success](../screenshots/15-install-dhcp-success-installed.png)

## Step 4 — Complete DHCP configuration

```powershell
Add-DhcpServerSecurityGroup
Restart-Service DHCPServer
Get-Service DHCPServer
```

- `Add-DhcpServerSecurityGroup` creates the local groups **DHCP Administrators** (can change DHCP) and **DHCP Users** (can only look). No output = normal.
- `Restart-Service DHCPServer` restarts the service so it uses the new groups.
- `Get-Service DHCPServer` → **Running**.
- Then in Server Manager: yellow **flag → Complete DHCP configuration → Commit → Close** so the warning goes away.

> 💡 **Authorize?** In a company with **Active Directory**, the DHCP server must be **authorized** in AD before it can give out IPs. My servers are in a **workgroup**, so there's nothing to authorize yet.

### 📸 What I did (Dec 12, 2026)

**1. The three commands.** The yellow **"WARNING: Waiting for service … to start"** lines are normal: Windows is just waiting for the service to come back. Then **Status: Running**. ✅

![Security groups and service running](../screenshots/16-security-group-restart-running.png)

**2. The yellow flag** ⚠️ in Server Manager (top right) = "this role still needs setup".

![Yellow flag](../screenshots/17-yellow-flag-warning.png)

**3. Click the flag:** *Post-deployment Configuration … Configuration required for DHCP Server at WINSRVASZ03* → **Complete DHCP configuration**.

![Complete DHCP configuration link](../screenshots/18-flag-complete-dhcp-configuration.png)

**4. Description page:** it will create **DHCP Administrators** and **DHCP Users** → **Commit**.

![Commit](../screenshots/19-post-install-wizard-commit.png)

**5. Summary:** *Creating security groups … Done* ✅ → **Close**. It says to restart the DHCP service. I had already run `Restart-Service DHCPServer`, but running it once more is harmless.

![Summary Done](../screenshots/20-post-install-summary-done.png)

## Step 5 — Create the scope

**What is a scope?** A **scope** is the list of IP addresses the DHCP server is allowed to hand out on one network, **plus** the settings every PC gets with its IP (gateway, DNS, domain, lease time). One network = one scope.

1. Backup first: snapshot `before-scope`, **or** shut down 2025 and copy its folder (I use copies). The copy must be from **after** Step 4.
2. `Win + R` → **`dhcpmgmt.msc`**.
3. Expand the server, then **expand IPv4** (Server Options, Policies, Filters appear).
4. Right-click **IPv4 → New Scope...** → Next.

| Wizard page | What to enter | What it means |
| --- | --- | --- |
| Scope Name | Name `ASNetworkZone Lab` · Description: the date | A name so future admins know what this scope is for. In a company: the department/VLAN name and the CTASK number |
| IP Address Range | Start `192.168.0.1` · End `192.168.0.254` · Length `24` · Mask `255.255.255.0` | The full **"box"** of addresses on this network. `/24` = the first 24 bits (`192.168.0`) are the network, the last part (`1–254`) is for hosts |
| Add Exclusions | `192.168.0.1`–`192.168.0.20` and `192.168.0.101`–`192.168.0.103` | Addresses **inside the box** that DHCP must **never** give: the gateway, servers and other static IPs |
| Lease Duration | 0 days, 9 hours, 0 minutes | How long a PC may **borrow** its IP (8-hour shift + 1 hour) |
| Configure DHCP Options | Yes, configure now | |
| Router (Default Gateway) | `192.168.0.1` | Option **003**: the door out of the network |
| Domain Name and DNS Servers | `asnetworkzone.com` · `192.168.0.101`, `192.168.0.102` | Options **015** and **006**: the phone book servers |
| WINS Servers | empty | WINS is old; nobody uses it today |
| Activate Scope | Yes, activate now | An inactive scope gives nothing (red down-arrow) |

> 💡 **Range vs exclusions, in simple words:** the **range** is a box of 254 addresses. **Exclusions** are the ones we take out of the box because they're already used by fixed devices. DHCP only hands out what's left: `.21–.100` and `.104–.254`.

<details><summary>Same thing in PowerShell (for learning)</summary>

```powershell
Add-DhcpServerv4Scope -Name "ASNetworkZone Lab" -StartRange 192.168.0.1 -EndRange 192.168.0.254 -SubnetMask 255.255.255.0 -LeaseDuration 0.09:00:00 -State Active
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.1   -EndRange 192.168.0.20
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.101 -EndRange 192.168.0.103
Set-DhcpServerv4OptionValue -ScopeId 192.168.0.0 -Router 192.168.0.1 -DnsServer 192.168.0.101,192.168.0.102 -DnsDomain asnetworkzone.com
```

- `0.09:00:00` = 0 days, 09 hours, 00 minutes, 00 seconds.
- **ScopeId** `192.168.0.0` = the network address, the scope's "ID".
- Don't run these if you already made the scope with the wizard: it would exist twice and give an error.
</details>

**Check it (run these):**

```powershell
Get-DhcpServerv4Scope
Get-DhcpServerv4ExclusionRange
Get-DhcpServerv4OptionValue -ScopeId 192.168.0.0
```

### 📸 What I did (Dec 13, 2026)

**1. `dhcpmgmt.msc`** from PowerShell opens the console. The server shows as **winsrvasz03.asnetworkzone.com**: the DNS suffix from Lab 07 is working. I expanded **IPv4** first, so the full menu appears → **New Scope...**

![New Scope menu](../screenshots/21-dhcpmgmt-ipv4-new-scope.png)

**2. Welcome** → Next.

![Welcome](../screenshots/22-new-scope-welcome.png)

**3. Scope Name:** `ASNetworkZone Lab`, description `14 Dec 2026`. → Next.

![Scope name](../screenshots/23-scope-name.png)

**4. IP Address Range:** `192.168.0.1` – `192.168.0.254`, length **24** → mask **255.255.255.0** filled in by itself. ✅

![IP address range](../screenshots/24-ip-address-range.png)

**5. Add Exclusions and Delay:** I added `192.168.0.1 to 192.168.0.20` and `192.168.0.101 to 192.168.0.103`. Both show in the list. ✅ Subnet delay stays **0**.

![Exclusions](../screenshots/25-exclusions-two-ranges.png)

> 💡 **Subnet delay** = how many milliseconds this server waits before answering a client. It's used when two DHCP servers share a network and you want one to answer first. With one server, keep **0**.

**6. Lease Duration:** 0 days, **9** hours, 0 minutes. ✅

![Lease 9 hours](../screenshots/26-lease-9-hours.png)

**7. Configure DHCP Options:** **Yes, I want to configure these options now**. *Options* = the extra settings each PC gets with its IP.

![Configure options](../screenshots/27-configure-options-yes.png)

**8. Router (Default Gateway):** `192.168.0.1` → Add. ✅ (option 003)

![Router](../screenshots/28-router-gateway-1.png)

**9. Domain Name and DNS Servers:** parent domain `asnetworkzone.com`. I typed the **Server name** `winsrvasz02` and clicked **Resolve**: Windows found its IP by itself. That proves my DNS (Lab 07) works. 🎉

![DNS list with .103 pre-filled](../screenshots/29-dns-list-103-prefilled.png)

> ❌ **Watch out: `192.168.0.103` was already at the top of the list.** I didn't type it. The wizard **copies the DNS servers from the DHCP server's own network settings**, and after Lab 07, 2025 points to itself (`.103`).
> 2025 only holds a **stub** zone (it only knows where the real DNS is, then asks `.101`). Clients should go straight to the servers with the **full** zone. A PC always asks the **top** DNS server first, so order matters.
> **Fix:** select `192.168.0.103` → **Remove**.

**10. After the fix:** `192.168.0.101` (top, primary) and `192.168.0.102` (secondary). ✅ (options 015 and 006)

![DNS fixed](../screenshots/30-dns-fixed-101-102.png)

**11. WINS Servers:** left empty → Next. *WINS is the old, pre-DNS name system. Nobody uses it today.*

![WINS empty](../screenshots/31-wins-empty.png)

**12. Activate Scope:** **Yes, I want to activate this scope now**. *An inactive scope hands out nothing.*

![Activate](../screenshots/32-activate-scope-yes.png)

**13. Finish.** The last page mentions **failover** (two DHCP servers sharing one scope). That's a topic for later.

![Finish](../screenshots/33-wizard-finish.png)

**14. Address Pool:** the green arrow line is the **distribution range** `192.168.0.1–.254`. The two **red X** lines are the **exclusions** (`.1–.20` and `.101–.103`). The red X means "never hand these out".

![Address pool](../screenshots/34-address-pool.png)

**15. Scope Options:** **003 Router**, **006 DNS Servers**, **015 DNS Domain Name**. ✅

![Scope options](../screenshots/35-scope-options-003-006-015.png)

**16. PowerShell checks:** State **Active**, LeaseDuration **09:00:00**, both exclusion ranges, and options **3, 6, 15**. There's also option **51 Lease = 32400**: the lease in **seconds** (9 × 60 × 60 = 32400). ✅

![PowerShell checks](../screenshots/36-powershell-checks.png)

## Step 6 — Test from the 2022 client

**What happens here?** The client asks "Is there a DHCP server?" (a **broadcast**), and 2025 answers. This is **DORA**: **D**iscover → **O**ffer → **R**equest → **A**cknowledge.

1. On 2022, **write down its static settings first**: `ipconfig /all` (we put them back in Cleanup).
2. `ncpa.cpl` → adapter → Properties → **IPv4** → **Obtain an IP address automatically** **and** **Obtain DNS server address automatically** → OK.
3. In Admin PowerShell:

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

| Command | What it does |
| --- | --- |
| `ipconfig /release` | Gives the IP back to the DHCP server (for a moment the PC has no IP) |
| `ipconfig /renew` | Asks for an IP again: DORA happens |
| `ipconfig /all` | Shows everything, including **DHCP Server** and **Lease Obtained / Expires** |

4. On 2025: DHCP console → Scope → **Address Leases**, or:

```powershell
Get-DhcpServerv4Lease -ScopeId 192.168.0.0
```

**You should see on 2022:** DHCP Enabled **Yes**, IPv4 **192.168.0.21**, DHCP Server **192.168.0.103**, DNS Servers **192.168.0.101, 192.168.0.102**, lease **9 hours**.

### 📸 What I did (Dec 13, 2026)

**1. Before:** 2022 is static: DHCP Enabled **No**, `192.168.0.102`, DNS `.102` and `.101`. I saved this to put it back later.

![2022 before](../screenshots/37-2022-before-static-102.png)

![2022 IPv4 static before](../screenshots/38-2022-ipv4-static-before.png)

**2. I switched the IP to automatic but left DNS manual** (my first try).

![IP auto, DNS manual](../screenshots/39-2022-ipv4-auto-ip-dns-manual.png)

**3. It worked!** IPv4 **192.168.0.21** (the first free IP after the excluded `.1–.20`), **DHCP Server 192.168.0.103** (from 2025 ✅), lease 10:56 PM → 7:56 AM = **9 hours**, Connection-specific DNS Suffix **asnetworkzone.com** (option 015 ✅). But **DNS Servers** were still `.102`, `.101`: the ones I typed by hand, not from DHCP.

![Got .21 from .103](../screenshots/40-2022-got-21-from-103.png)

> 💡 **Lesson:** "Obtain an IP automatically" and "Obtain DNS automatically" are **two separate choices**. If DNS stays manual, the PC ignores option 006 from the scope.

**4. I also chose Obtain DNS server address automatically.**

![IP and DNS auto](../screenshots/41-2022-ipv4-auto-ip-and-dns.png)

**5. Now DNS Servers = 192.168.0.101, 192.168.0.102**, in the same order as option 006. ✅ Everything comes from DHCP.

![DNS from DHCP](../screenshots/42-2022-dns-from-dhcp-101-102.png)

**6. `/release` → `/renew` → `/all`:** after release the IP line is empty; after renew it got **192.168.0.21 again**, with a new Lease Obtained time (11:02 PM).

![Release and renew](../screenshots/43-2022-release-renew-all.png)

> 💡 **Why the same IP again?** The DHCP server remembers each client by its **MAC address** (Physical Address `00-0C-29-48-59-C1`). If that IP is still free, the same PC gets it back.

**7. On 2025: `Get-DhcpServerv4Lease`** shows `192.168.0.21`, MAC `00-0c-29-48-59-c1`, **WINSRVASZ02**, **Active**. ✅

![Lease on 2025](../screenshots/44-2025-get-dhcpserverv4lease.png)

## Cleanup — put 2022 back to static

2022 is my **secondary DNS server**, so it must have a fixed IP again.

1. `ipconfig /release` (gives `.21` back politely).
2. `ncpa.cpl` → IPv4 → **Use the following IP address**: `192.168.0.102` · `255.255.255.0` · gateway `192.168.0.1` · Preferred DNS `192.168.0.102` · Alternate DNS `192.168.0.101`.
3. Check: `ipconfig /all` → DHCP Enabled **No**, and `nslookup winsrvasz01` → `192.168.0.101`.

<details><summary>DNS part in PowerShell (optional)</summary>

```powershell
Set-DnsClientServerAddress -InterfaceAlias Ethernet0 -ServerAddresses 192.168.0.102,192.168.0.101
```
</details>

### 📸 What I did (Dec 13, 2026)

![Typo 10.101](../screenshots/45-2022-mistake-dns-10-101.png)

> ❌ **My mistake: typo in the Alternate DNS.** I typed `192.168.**10**.101` instead of `192.168.**0**.101`. That address is on a **different network** that doesn't exist in my lab. Nothing broke, because `.102` answers first, so this kind of typo can hide for a long time. If `.102` were ever down, 2022 couldn't find any DNS server.
> **Lesson:** always read `ipconfig /all` **line by line** after changing settings. (Same lesson as the `198` typo in Lab 02.)

**Fixed:** DNS `192.168.0.102`, `192.168.0.101`, DHCP Enabled **No**, and `nslookup winsrvasz01` answers **192.168.0.101** (from server WINSRVASZ02). ✅ Lab done! 🏁

![Fixed and nslookup](../screenshots/46-2022-fixed-dns-nslookup.png)

## 🤔 Check yourself

**Q1. Why do we remove DHCP from 2019 *before* we build it on 2025?**
Answer: so only **one** DHCP server gives out this range. Two servers with the same range can give one IP to two PCs (an IP conflict).

**Q2. Does removing the DHCP role change 2019's own IP?**
Answer: no. 2019 keeps its static `192.168.0.101`.

**Q3. What does "-" in the DHCP column of the Virtual Network Editor mean?**
Answer: VMware's own DHCP is **off** on that network.

**Q4. Why exclude .101 and .102 when the teacher excluded only .103?**
Answer: 2019 and 2022 use them as static IPs. Exclude **every** static IP inside the range.

**Q5. Why remove .103 from the DNS list in the wizard?**
Answer: the wizard copied it from 2025's own settings. 2025 only has a **stub** zone. Clients should use the servers with the full zone (.101, .102), and the top one is asked first.

**Q6. The client got its IP from DHCP but DNS is still the old typed one. Why?**
Answer: "Obtain DNS server address automatically" wasn't selected. IP and DNS are two separate choices.

**Q7. Which `ipconfig /all` line proves which server gave the lease?**
Answer: **DHCP Server . . . : 192.168.0.103**.

## Troubleshooting

| What you see | Why | Fix |
| --- | --- | --- |
| Can't find "Remove Roles" | You opened the Add wizard | Click the link **Start the Remove Roles and Features Wizard** on its first page, or Manage → Remove Roles and Features |
| DHCP still in Server Manager after removal | Restart not done yet | Restart the server |
| Client gets `192.168.126.x` | VMware's DHCP is on | Virtual Network Editor → VMnet1 → untick "Use local DHCP service" |
| Something broke | — | Revert to the snapshot `before-removing-DHCP` |
| New Scope is greyed out | IPv4 not loaded yet | Expand IPv4 first, then right-click |
| `.103` appears in the DNS list by itself | Wizard copies the server's own DNS settings | Select it → Remove; keep `.101` on top |
| Client gets `169.254.x.x` | No DHCP server answered | Scope activated? Service running (`Get-Service DHCPServer`)? Same VMnet? |
| Client's DNS doesn't change | DNS still set manually | IPv4 → Obtain DNS server address automatically |
| DNS works but a server IP looks odd | Typo (e.g. `192.168.10.101`) | Read `ipconfig /all` line by line and fix |
