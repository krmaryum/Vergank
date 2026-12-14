# Lab 06: Move DHCP from Server 2019 to Server 2025

**Language:** English | [Roman Urdu](../Roman-Urdu/Lab-Move-DHCP-to-2025-ur.md)

In Lab 05 I made Server 2019 my DHCP server. In the Day 06 class, my teacher (Vergank Panchal) used **Server 2025** as the DHCP server. In this lab I **remove** DHCP from 2019 and **build it again on 2025**, using the same settings as the teacher.

[← All labs](../../README.md) · Lab 06 · Before this: [Lab 05 (DHCP split scope)](../../Lab-05-DHCP-Split-Scope/English/Lab-DHCP-Split-Scope.md)

> 🔄 **In progress** (started Dec 12, 2026). My screenshots and mistakes are added to each step as I go.

## 🗺 Roadmap (the whole lab on one page)

![Lab 06 roadmap poster](../Lab-06-Roadmap-Poster-en.png)

## ✅ My progress

- [x] Step 1: Snapshot 2019, then remove the DHCP role (restart done)
- [x] Step 2: Check that VMware's own DHCP is still off
- [x] Step 3: Install DHCP on 2025 (.103)
- [x] Step 4: Complete DHCP configuration
- [ ] Step 5: Create the scope `ASNetworkZone Lab`
- [ ] Step 6: Test from the 2022 client (`ipconfig /release`, `/renew`)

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

*(Coming next.)* `dhcpmgmt.msc` → IPv4 → **New Scope** with the settings from the table above.

## Step 6 — Test from the 2022 client

*(Coming next.)* On 2022: IPv4 → **Obtain an IP address automatically** → `ipconfig /release` → `ipconfig /renew` → `ipconfig /all`. It should get `192.168.0.21` and show **DHCP Server: 192.168.0.103**.

## 🤔 Check yourself

**Q1. Why do we remove DHCP from 2019 *before* we build it on 2025?**
Answer: so only **one** DHCP server gives out this range. Two servers with the same range can give one IP to two PCs (an IP conflict).

**Q2. Does removing the DHCP role change 2019's own IP?**
Answer: no. 2019 keeps its static `192.168.0.101`.

**Q3. What does "-" in the DHCP column of the Virtual Network Editor mean?**
Answer: VMware's own DHCP is **off** on that network.

## Troubleshooting

| What you see | Why | Fix |
| --- | --- | --- |
| Can't find "Remove Roles" | You opened the Add wizard | Click the link **Start the Remove Roles and Features Wizard** on its first page, or Manage → Remove Roles and Features |
| DHCP still in Server Manager after removal | Restart not done yet | Restart the server |
| Client gets `192.168.126.x` | VMware's DHCP is on | Virtual Network Editor → VMnet1 → untick "Use local DHCP service" |
| Something broke | — | Revert to the snapshot `before-removing-DHCP` |
