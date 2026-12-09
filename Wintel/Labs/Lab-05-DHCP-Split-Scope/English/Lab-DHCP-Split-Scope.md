# Lab 05: DHCP on your VMware servers (one server, then 80/20 with two)

**Language:** English | [Roman Urdu](../Roman-Urdu/Lab-DHCP-Split-Scope-ur.md)

This lab repeats what we did in class on Day 06, then does the homework: two DHCP servers sharing one network with the **80/20 rule**, and a test where one server goes down. Take it slowly; every step says what you should see.

[← All labs](../../README.md) · Lab 05 · Class notes: [Day 06](../../../Day-06-DHCP-Installation-and-Configuration/Class-notes/English/Wintel-day-06-12-05-26.md)

> 🔄 **In progress** (started Dec 9, 2026). Your own screenshots and any mistakes you hit will be added to each step as you go.

## 🗺 Roadmap (the whole lab on one page)

![Lab 05 roadmap poster](../Lab-05-Roadmap-Poster-en.png)

## ✅ My progress

- [ ] Before you start: snapshot `before-DHCP` on all 3 VMs, and write down 2025's settings (static `192.168.0.103`, mask `255.255.255.0`, gateway `192.168.0.1`, DNS `192.168.0.1`)
- [x] Step 1: VMware's DHCP on VMnet1 turned off
- [x] Step 2: DHCP role installed on 2019 (.101)
- [x] Step 3: Scope **ASNZ-Lab** created and active (.121–.200)
- [ ] Step 4: Client 2025 got an IP from .101
- [ ] Step 5: Reservation, Deny filter, Backup and Restore
- [ ] Step 6: Server 2022 (.102) hands out .201–.220
- [ ] Step 7: Disaster test passed (client got its IP from .102)
- [ ] Cleanup: 2025 back to static .103, DHCP on 2019 started again

## 🤔 Check yourself (before you start)

**Q1. Why turn off VMware's DHCP?**
Your answer: *"Two servers answering = confusion. We want only ours to answer."* ✅ Exactly right.

**Q2. Why must the two servers' ranges not overlap?**
Your answer was *"backup/restore"*. Not quite: backup and restore is a different feature (Step 5).
The real reason: if both servers could hand out the **same address**, server 01 might give `.150` to PC-A and server 02 might give `.150` to PC-B. Two PCs with one IP = an **IP conflict**, and both lose the network. Exclusions keep the ranges apart (.121–.200 and .201–.220), so this can never happen.

## What you will build

| VM | IP (static) | Role in this lab |
| --- | --- | --- |
| Windows Server 2019 | `192.168.0.101` | **DHCP Server 01** (gives 80% of the addresses) + our DNS server from Day 05 |
| Windows Server 2022 | `192.168.0.102` | **DHCP Server 02** (gives 20%) |
| Windows Server 2025 (or any Windows 10/11 VM) | changes to **automatic** for the test | **Client** |

**The address plan** (network `192.168.0.0/24`, mask `255.255.255.0`):

| Range | Used for |
| --- | --- |
| `192.168.0.1` | Gateway (router) |
| `192.168.0.2 – .120` | Fixed IPs: our servers (.101–.103) and room for future servers |
| `192.168.0.121 – .200` | Handed out by **Server 01** (80 addresses = 80%) |
| `192.168.0.201 – .220` | Handed out by **Server 02** (20 addresses = 20%) |
| `192.168.0.221 – .254` | Spare, not handed out |

Both servers get the **same scope** (`192.168.0.1 – 192.168.0.254`). **Exclusions** decide which part each one gives out, so they never hand out the same IP.

## Before you start (5 minutes)

1. **Take a snapshot** of each VM: VMware → right-click the VM → **Snapshot → Take Snapshot** → name it `before-DHCP`. If anything goes wrong you can go back.
2. On the client VM (Server 2025), run `ipconfig /all` and **write down** its IP, mask, gateway and DNS. You'll put them back at the end, because it's your stub DNS server from Day 05.
3. Make sure all three VMs use **Host-only** networking: VM → **Settings → Network Adapter → Host-only**.

## Step 1 — Turn off VMware's own DHCP (on your host PC)

VMware has its own little DHCP server on the Host-only network. If you leave it on, your client gets an address like `192.168.126.128` from VMware instead of from your Windows server (this happened in class).

1. VMware Workstation → **Edit → Virtual Network Editor**.
2. Click **Change Settings** (needs admin; click Yes).
3. Select **VMnet1** (Host-only).
4. **Untick** "Use local DHCP service to distribute IP address to VMs".
5. **Apply → OK**.

> Remember: VMnet0 = Bridged, VMnet1 = Host-only, VMnet8 = NAT.

### 📸 What I did (Dec 9, 2026)

**1. Edit menu** in VMware Workstation (my VMs are in the **labs** folder: WinSRV-2019, WinSRV-2025, Windows Server 2022).

![Edit menu](../screenshots/01-vmware-edit-menu.png)

**2. Virtual Network Editor** opens read-only first. Everything is grey until you click **Change Settings** (the shield means admin).

![Change Settings](../screenshots/02-vne-change-settings.png)

**3. Before:** VMnet1 shows DHCP **Enabled**, and the box "Use local DHCP service..." is ticked.

![VMnet1 DHCP enabled](../screenshots/03-vmnet1-dhcp-enabled.png)

**4. Untick** the box. The DHCP column for VMnet1 changes to **-** (off). Then **Apply**.

![Unticked](../screenshots/04-vmnet1-dhcp-unticked.png)

**5. After Apply:** VMnet1 DHCP is **-**. Done. ✅

![Done](../screenshots/05-vmnet1-dhcp-off-done.png)

> 💡 **Which VMnet are my VMs on?** I checked all three VMs (screenshots in Step 2's "check first" part): each Network Adapter says plain **Host-only**, and plain Host-only always means **VMnet1**. So VMnet1 was the right one to turn off. ✅
>
> But VMnet1's subnet is 192.168.**38**.0 and my servers use 192.168.**0**.x. Why does that still work? Because the servers have **static** IPs. The VMnet subnet is only what VMware's own DHCP (and the host PC's adapter) would use. Our VMs set their own IPs, so they can talk to each other on any subnet, as long as they all agree. VMnet2 (192.168.0.0) is a different, unused Host-only network, and its DHCP is off too.
>
> VMnet8 (NAT) still says Enabled. That's fine: our VMs aren't on NAT.

## Step 2 — Install DHCP on Server 2019 (Server 01)

1. **Server Manager → Manage → Add Roles and Features**.
2. Next → **Role-based or feature-based installation** → Next → select this server → Next.
3. Tick **DHCP Server** → **Add Features** → Next, Next, Next → **Install**. No restart is needed.
4. When it finishes, click the **yellow flag** in Server Manager → **Complete DHCP configuration** → Next → **Commit** → Close. (This creates the DHCP Administrators and DHCP Users groups. In a workgroup there's nothing to authorize.)
5. Open the console: `Win + R` → **`dhcpmgmt.msc`**.

**You should see:** your server name with **IPv4** and **IPv6** under it.

<details><summary>Same thing in PowerShell (optional)</summary>

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
```
</details>


### 📸 What I did (Dec 9, 2026)

**Check first: all 3 VMs on Host-only.** VM → **Settings → Network Adapter**. All three say **Host-only** (= VMnet1).

![2019 Host-only](../screenshots/06-2019-network-adapter-host-only.png)

![2022 Host-only](../screenshots/07-2022-network-adapter-host-only.png)

![2025 Host-only](../screenshots/08-2025-network-adapter-host-only.png)

**Extra adapter on 2019.** WinSRV-2019 had a leftover **Network Adapter 2**. I unticked **Connected** so it can't confuse things.

![2019 Network Adapter 2 disconnected](../screenshots/09-2019-adapter2-disconnected.png)

> ⚠️ **Mistake to fix:** "**Connect at power on**" is still ticked on Network Adapter 2. That means it comes back the next time the VM starts. Untick it too (or click **Remove** if you don't need that adapter).

**1. Before You Begin** → Next. (It reminds you: strong admin password and a **static IP**. We have both.)

![Before you begin](../screenshots/10-wizard-before-you-begin.png)

**2. Role-based or feature-based installation** → Next.

![Role-based](../screenshots/11-wizard-role-based.png)

**3. Select the server:** WINSRVASNZ01, 192.168.0.101, Windows Server 2019 → Next.

![Select server](../screenshots/12-wizard-select-server.png)

**4. Tick DHCP Server.**

![Tick DHCP Server](../screenshots/13-wizard-tick-dhcp-server.png)

**5. Add Features** (the DHCP management tools come with it).

![Add Features](../screenshots/14-wizard-add-features.png)

**6. Features page:** nothing extra to tick → Next (and Next on the DHCP Server info page).

![Features](../screenshots/15-wizard-features-next.png)

**7. Confirm → Install.**

![Confirm](../screenshots/16-wizard-confirm-install.png)

> 💡 I ticked **"Restart the destination server automatically if required"**. Fine in a lab (DHCP doesn't even need a restart). In a company, never do this without permission: a surprise restart of a live server stops everyone's work.

**8. Installing...**

![Installing](../screenshots/17-wizard-installing.png)

**9. "Configuration required. Installation succeeded on WINSRVASNZ01."** Next: click **Complete DHCP configuration** (sub-step 4 above).

![Installation succeeded](../screenshots/18-install-succeeded.png)

## Step 3 — Create the scope on Server 01

Right-click **IPv4 → New Scope** → Next.

| Wizard page | What to enter |
| --- | --- |
| Scope Name | Name: `ASNZ-Lab` · Description: today's date (in a company: the CTASK number) |
| IP Address Range | Start `192.168.0.1` · End `192.168.0.254` · Length `24` · Mask `255.255.255.0` |
| Add Exclusions | `192.168.0.1` – `192.168.0.120` → **Add**, then `192.168.0.201` – `192.168.0.254` → **Add** |
| Lease Duration | 0 days, **9** hours, 0 minutes |
| Configure DHCP Options | **Yes, I want to configure these options now** |
| Router (Default Gateway) | `192.168.0.1` → **Add** |
| Domain Name and DNS Servers | Parent domain `asnetworkzone.com` · IP address `192.168.0.101` → **Add** (if "Resolve" by name fails, just type the IP: we're in a workgroup) |
| WINS Servers | leave empty → Next |
| Activate Scope | **Yes, I want to activate this scope now** |

Click **Finish**.

**You should see:** `Scope [192.168.0.0] ASNZ-Lab` with no red arrow. Open **Address Pool**: it shows the range and your two exclusions.

<details><summary>Same thing in PowerShell (optional)</summary>

```powershell
Add-DhcpServerv4Scope -Name "ASNZ-Lab" -StartRange 192.168.0.1 -EndRange 192.168.0.254 -SubnetMask 255.255.255.0 -LeaseDuration 0.09:00:00 -State Active
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.1   -EndRange 192.168.0.120
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.201 -EndRange 192.168.0.254
Set-DhcpServerv4OptionValue -ScopeId 192.168.0.0 -Router 192.168.0.1 -DnsServer 192.168.0.101 -DnsDomain asnetworkzone.com -Force
```
</details>

### 📸 What I did (Dec 9, 2026)

**1. Open the DHCP console** (`dhcpmgmt.msc`). At first only the server name **winsrvasnz01** shows.

![DHCP console](../screenshots/19-dhcp-console-opened.png)

**2. Expand it:** **IPv4** and **IPv6** appear (green tick = the service is running).

![IPv4 and IPv6](../screenshots/20-console-ipv4-ipv6.png)

**3. Right-click IPv4 too early:** the menu is short and **New Scope** is greyed out.

![New Scope greyed](../screenshots/21-new-scope-greyed.png)

> 💡 **Why greyed?** The console was still loading IPv4. Click the arrow to **expand IPv4** first (you see Server Options, Policies, Filters), then right-click again.

![IPv4 expanded](../screenshots/22-ipv4-expanded.png)

**4. Now right-click IPv4 → New Scope...** (the full menu shows).

![New Scope](../screenshots/23-ipv4-new-scope.png)

**5. Welcome** → Next.

![Welcome](../screenshots/24-new-scope-welcome.png)

**6. Scope Name:** `ASNZ-Lab`, description = date → Next.

![Scope name](../screenshots/25-scope-name-asnz-lab.png)

**7. IP Address Range:** ⚠️ my mistake here, see the box below.

![Range typo](../screenshots/26-mistake-range-typo.png)

![Error](../screenshots/27-mistake-range-error.png)

> ❌ **My mistake: typo in the IP range.** I typed Start **198**.168.0.1 and End **191**.168.0.254. Windows said: *"The starting address is not valid for this range. Make sure that the host ID is not 0."*
>
> **Why:** with mask /24, the first 3 numbers are the **network** part, and they must be the same for Start and End. 198.168.0 and 191.168.0 are two different networks, so Windows can't make one range from them. (The "host ID" wording is just a general message.)
>
> **Fix:** click OK, and type Start `192.168.0.1` and End `192.168.0.254`. Length stays **24**, mask **255.255.255.0**.
>
> **Lesson:** read the IPs back before clicking Next. I made the same kind of typo in Lab 02 (198 instead of 192 for the gateway), so 192 is my "check twice" number. 😉

**8. Add Exclusions:** `192.168.0.1 to 192.168.0.120` and `192.168.0.201 to 192.168.0.254` are in the list. Delay stays **0** (this is Server 01, it should answer first) → Next.

![Exclusions](../screenshots/28-exclusions-added.png)

**9. Lease Duration:** 0 days, **9** hours, 0 minutes → Next.

![Lease 9 hours](../screenshots/29-lease-9-hours.png)

**10. Configure DHCP Options:** **Yes, I want to configure these options now** → Next.

![Options yes](../screenshots/30-configure-options-yes.png)

**11. Router (Default Gateway):** `192.168.0.1` → **Add** → Next.

![Router](../screenshots/31-router-gateway.png)

**12. Domain Name and DNS Servers:** parent domain `asnetworkzone.com`, IP `192.168.0.101` → **Add**.

![DNS page](../screenshots/32-dns-page.png)

![Not a valid DNS address](../screenshots/33-dns-not-valid-warning.png)

> 💡 **Learning box: two surprises on the DNS page**
>
> **a) `192.168.0.1` was already in the list.** I didn't type it. The wizard copies the DNS server from the server's own network card, and 2019's NIC has DNS = .1 from Lab 02. But **.1 is the gateway, not a DNS server**. Select `192.168.0.1` → **Remove**, so clients only get `192.168.0.101`.
>
> **b) "The IP Address 192.168.0.101 is not a valid DNS address, do you still want to add it?"** When you click Add, the wizard quickly asks that address a DNS question. Nobody answered, because **2019 doesn't have the DNS role** (look at the dashboard: *Roles: 2* = DHCP + File and Storage). Click **Yes**: it's fine for this lab. Clients still get .101 as their DNS server; it just won't answer name lookups until DNS is installed there. (In a company you'd point clients to a DNS server that really works.)

**13. Second try on the DNS page:** I tried adding `192.168.0.1` again and got the same warning. This time I clicked **No** (the gateway is not a DNS server).

![Gateway warning, No](../screenshots/34-readd-gateway-warning-no.png)

**14. My DNS list:** ⚠️ another typo, see the box below.

![DNS typo](../screenshots/35-mistake-dns-typo-198-162.png)

> ❌ **My mistake: typo in the DNS address.** The list shows **198.162**.0.101 instead of **192.168**.0.101. Two numbers wrong this time! Clients would ask a DNS server that doesn't exist.
>
> **Best fix (still on this page):** select it → **Remove**, type `192.168.0.101` → **Add** (click **Yes** on the "not a valid DNS address" warning, as before).
>
> **Fix after the wizard (what I did):** DHCP console → **IPv4 → Scope [192.168.0.0] ASNZ-Lab → Scope Options** → double-click **006 DNS Servers** → select `198.162.0.101` → **Remove** → type `192.168.0.101` → **Add** (Yes on the warning) → **OK**.
>
> PowerShell way: `Set-DhcpServerv4OptionValue -ScopeId 192.168.0.0 -DnsServer 192.168.0.101 -Force`
>
> **Lesson:** this is my third 198-instead-of-192 typo (Lab 02 gateway, Step 3 range, and now DNS). Before every Next, read each IP out loud: "one-nine-**two** dot one-six-**eight**".

**15. WINS Servers:** leave empty → Next. (WINS is an old name system; we don't use it.)

![WINS empty](../screenshots/36-wins-empty.png)

**16. Activate Scope:** **Yes, I want to activate this scope now** → Next.

![Activate](../screenshots/37-activate-scope-yes.png)

**17. Finish.** (The text mentions **failover**. That's another way to share a scope between two servers; we use the 80/20 split instead.)

![Finish](../screenshots/38-wizard-finish.png)

**18. The scope appears** under IPv4 in the console. ✅ Expand it and open **Address Pool** to see the range and your two exclusions, and **Scope Options** to check 003 Router = .1 and 006 DNS = .101.

![Scope in console](../screenshots/39-scope-in-console.png)


**19. Fixing the DNS typo.** Scope → **Scope Options** shows 3 options: **003 Router**, **006 DNS Servers** and **015 DNS Domain Name** (the asnetworkzone.com we typed).

![Scope Options](../screenshots/40-scope-options-list.png)

![Delete on 006](../screenshots/41-mistake-delete-006.png)

> ❌ **My mistake: Delete instead of Properties.** I right-clicked **006 DNS Servers** and chose **Delete**. That removes the **whole option**, not just the wrong IP, so clients would get **no** DNS server at all.
>
> **Remember:** to **change** an option, double-click it (or right-click → **Properties**). **Delete** = throw the whole thing away.
>
> **How I got it back:** right-click **Scope Options → Configure Options...** → tick **006 DNS Servers** → IP `192.168.0.101` → **Add** → **Yes** on the warning → **OK**.

![Configure Options, tick 006](../screenshots/42-configure-options-tick-006.png)

![Add, Yes](../screenshots/43-006-add-yes.png)

**20. Final Scope Options:** 003 Router, 006 DNS Servers, 015 DNS Domain Name. ✅ Step 3 done!

![Final scope options](../screenshots/44-scope-options-final.png)


## Step 4 — Test from the client

On the client VM (Server 2025):

1. `Win + R` → `ncpa.cpl` → right-click the adapter → **Properties** → **Internet Protocol Version 4** → **Obtain an IP address automatically** and **Obtain DNS server address automatically** → OK → Close.
2. Open **Command Prompt as administrator** and run:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

**You should see:**

- IPv4 Address `192.168.0.121` (the first free address after the exclusions)
- DHCP Enabled: **Yes**
- DHCP Server: **192.168.0.101**
- Default Gateway `192.168.0.1`, DNS Servers `192.168.0.101`
- Lease Obtained / Lease Expires 9 hours apart

On Server 01, click **Address Leases** (press F5): the client is listed with its IP and MAC address.

## Step 5 — Practice: reservation, filter, backup

**Reservation**

1. Address Leases → right-click the client → **Add to Reservation**. *Or* Reservations → **New Reservation**: name `Boss-PC`, IP `192.168.0.150`, MAC address (copy it from `ipconfig /all` "Physical Address"; dashes are fine), Supported types **Both** → Add.
2. On the client: `ipconfig /release` then `ipconfig /renew` → it now gets the reserved IP.

**Deny filter**

1. **Filters → Deny** → right-click → **Enable**.
2. Right-click Deny → **New Filter** → paste the client's MAC → Add.
3. On the client: `ipconfig /release` and `ipconfig /renew` → **it fails** (and may show a `169.254.x.x` address).
4. Delete the filter and disable Deny again, then renew: the client gets its IP back.

**Backup and restore**

1. Right-click the server name → **Backup** → keep `C:\Windows\System32\dhcp\backup` → OK.
2. Delete the reservation you made.
3. Right-click the server → **Restore** → same folder → OK → **Yes** (the DHCP service restarts).
4. Refresh: the reservation is back.

## Step 6 — Add Server 02 on Server 2022 (the 20%)

1. On Server 2022, install the DHCP role exactly as in **Step 2**.
2. Create the **same** scope as in **Step 3** (same name, range `192.168.0.1 – .254`, `/24`, 9 hours, same router and DNS), but use these **exclusions** instead:
   - `192.168.0.1` – `192.168.0.200`
   - `192.168.0.221` – `192.168.0.254`

   So Server 02 can only give out `192.168.0.201 – .220`.

<details><summary>PowerShell for Server 02 (optional)</summary>

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerv4Scope -Name "ASNZ-Lab" -StartRange 192.168.0.1 -EndRange 192.168.0.254 -SubnetMask 255.255.255.0 -LeaseDuration 0.09:00:00 -State Active
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.1   -EndRange 192.168.0.200
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.221 -EndRange 192.168.0.254
Set-DhcpServerv4OptionValue -ScopeId 192.168.0.0 -Router 192.168.0.1 -DnsServer 192.168.0.101 -DnsDomain asnetworkzone.com -Force
```
</details>

> **Good to know:** a reservation lives on **one** server. In a company, create the same reservation on **both** DHCP servers so the device still gets its fixed IP if one server is down.

## Step 7 — The real test: Server 01 goes down

1. First remove the reservation from Server 01 (so the client is a normal client again).
2. On **Server 2019** stop DHCP: open PowerShell as admin → `Stop-Service DHCPServer` (or shut the VM down).
3. On the **client**:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

**You should see:** an address between `192.168.0.201` and `192.168.0.220`, and **DHCP Server: 192.168.0.102**. Server 02 took over. 🎉

4. Start Server 01 again: `Start-Service DHCPServer`.

**Think about it:** what would happen if 25 new laptops joined while Server 01 was down? Only 20 would get an address. That's why some companies choose 70/30 or 60/40, or use **DHCP Failover** (Windows Server 2012+) so both servers share the whole range.

## Verification checklist

| Check | Expected |
| --- | --- |
| Client `ipconfig /all`, both servers up | IP in `.121 – .200` (or `.201 – .220` if Server 02 answered first), DHCP Server = `.101` or `.102` |
| Server 01 stopped | IP in `.201 – .220`, DHCP Server = `192.168.0.102` |
| Address Leases on each server | Shows the client with its MAC and lease expiry |
| No VMware address | Never `192.168.126.x` (VMnet1 DHCP is off) |

## Troubleshooting

| Problem | Likely cause and fix |
| --- | --- |
| Client gets `192.168.126.x` | VMware's DHCP on VMnet1 is still on. Do **Step 1**, then disable/enable the client's adapter. |
| Client gets `169.254.x.x` | No DHCP server answered: scope not **activated** (red arrow), DHCP service stopped, a **Deny** filter on its MAC, or the VMs are on different networks (check all are **Host-only**). |
| Scope shows a red down-arrow | Right-click the scope → **Activate**. |
| "Resolve" can't find `asnetworkzone.com` in the DNS page | Normal in a workgroup. Type the DNS server's IP and click **Add**. |
| Client got an IP but no internet | Expected: Host-only has no internet, and `192.168.0.1` is only a pretend gateway in this lab. |
| `Set-DhcpServerv4OptionValue` complains about the DNS server | Add `-Force` (skips the check), or make sure the DNS service is running on `192.168.0.101`. |
| Restore says the service will stop | Normal. It stops and restarts DHCP. In a company, do it only with approval. |

## Cleanup

1. On the client, put back the **static** IP, mask, gateway and DNS you wrote down at the start.
2. Keep the DHCP role on both servers if you like (it's useful later), or **revert to the `before-DHCP` snapshot**.
3. If you'll use Bridged or NAT networks for other labs, you can turn VMnet1's DHCP back on. Our Windows DHCP only works on the network its servers are on.

---

[← All labs](../../README.md) · [Day 06 notes](../../../Day-06-DHCP-Installation-and-Configuration/Class-notes/English/Wintel-day-06-12-05-26.md)
