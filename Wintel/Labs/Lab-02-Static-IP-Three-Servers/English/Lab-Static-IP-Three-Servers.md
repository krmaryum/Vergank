# Lab: Give your three servers a static IP (and make them talk)

**Language:** English | [Roman Urdu](../Roman-Urdu/Lab-Static-IP-Three-Servers-ur.md)

[← All labs](../../README.md) · Lab 02

## 🗺 Roadmap (the whole lab on one page)

![Lab 02 roadmap poster](../Lab-02-Roadmap-Poster-en.png)

_See also [the big map of all labs](../../English/Labs-Big-Map-en.png)._

In this lab you give each of your Windows Server VMs (2019, 2022 and 2025) its own **fixed (static) IP address**, put all three on the same private VMware network, and prove they can talk to each other with `ping`. This is the base for the DHCP lab ([Lab-DHCP-Split-Scope](../../../Day-06-DHCP-Installation-and-Configuration/Class-notes/English/Lab-DHCP-Split-Scope.md)), so do this one first. Take it slowly; every step says what you should see.

> **This lab was done for real on Dec 6, 2026.** Every screenshot below comes from my own lab, including the two mistakes I made and how I fixed them. Look for the 🔧 **Real mistake** boxes.

## Why a server needs a static IP

Think of an IP address like a **house address**. Your laptop can move house every few days and nobody cares. But a **server** is like a shop: people (other computers) need to find it at the same address every day. If the DNS or DHCP server's address changed, nobody could find it.

- **Dynamic IP (DHCP):** a DHCP server (at home, your router) hands out an address. It can change.
- **Static IP:** you type the address by hand. It never changes. **Servers use static IPs.**

## What you will build

| VM | IP address | Subnet mask | Default gateway | Preferred DNS |
| --- | --- | --- | --- | --- |
| Windows Server 2019 | `192.168.0.101` | `255.255.255.0` | `192.168.0.1` | `192.168.0.1` |
| Windows Server 2022 | `192.168.0.102` | `255.255.255.0` | `192.168.0.1` | `192.168.0.1` |
| Windows Server 2025 | `192.168.0.103` | `255.255.255.0` | `192.168.0.1` | `192.168.0.1` |

All three are on the network **`192.168.0.0/24`** (`/24` is a short way of writing mask `255.255.255.0`).

### Why 192.168.0.0/24?

1. **It's a private address range.** Some IP ranges are reserved for private networks (homes, offices, labs). Anyone can use them inside their own network, for free, and they are never used on the public internet. There are three (from the standard called **RFC 1918**):

   | Private range | Short form | Typical use |
   | --- | --- | --- |
   | `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` | Big companies (and my home router: `10.0.0.x`) |
   | `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` | Medium networks |
   | `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` | Homes, small offices, labs |

2. **`/24` is the easiest size to read.** `/24` = mask `255.255.255.0`: the first three numbers (`192.168.0`) are the network, the last number is the computer. That gives **254 usable addresses** (`.1` to `.254`). `.0` is the network's own name (network address) and `.255` is the "everyone" address (broadcast), so those two can't be given to a computer. 254 is plenty for a lab.
3. **It doesn't clash with my home network.** My home router uses `10.0.0.x`. If the lab used the same range, two devices could end up with the same IP. A different range keeps the lab separate.
4. **Why `.1` for the gateway and `.101–.103` for the servers?** By habit (convention), the router usually gets the first address, `.1`. The servers got `.101`, `.102`, `.103` so they're easy to remember and leave plenty of free addresses for the **DHCP scope** in the next lab.

### The four boxes, explained simply

| Box | What it means | House example |
| --- | --- | --- |
| **IP address** | This computer's own address. Must be **different** on every computer. | House number 101 on 0-Street |
| **Subnet mask** | Says which part of the IP is the "street" (network) and which is the "house number" (host). `255.255.255.0` means the first three numbers `192.168.0` are the street. | Which street you live on |
| **Default gateway** | The router: the door used to reach **other** networks, like the internet. | The main gate of the neighbourhood |
| **DNS server** | Turns names (like `google.com`) into IP addresses. | The phone book |

> **Important about this lab:** there is **no real router** at `192.168.0.1`. We type it because Windows likes a gateway, and the DHCP lab uses it as a "pretend" gateway. So these servers will **not have internet**. That's fine: we only need them to talk to **each other**. Later, when Server 2019 runs DNS (Day 05), you can change the DNS box to `192.168.0.101`.

### The three golden rules

1. **Every IP is different, every mask is the same.** The first three numbers (`192.168.0`) match on all three servers; only the last number changes (`101`, `102`, `103`).
2. **All three VMs are on the same VMware network.** In this lab: **Host-only**.
3. **The firewall stays ON, with one rule that allows ping.** Windows blocks ping replies by default.

## Before you start (5 minutes)

1. **Take a snapshot** of each VM: VMware → right-click the VM → **Snapshot → Take Snapshot** → name it `before-static-IP`. If something breaks, you can go back.
2. On each server, open **Command Prompt** and run `ipconfig /all`. Write down what you see. This is the "before" picture.

Here is what Server 2022 showed **before** the change. Look at **DHCP Enabled: Yes** and the IP **10.0.0.209**: it got that address automatically from the home router (DHCP Server `10.0.0.1`). That means the VM was on **Bridged** networking, sharing your home network.

![Before: Server 2022 gets 10.0.0.209 automatically from the home router](../screenshots/01-before-dhcp-address-10-0-0-209.png)

## Step 1 — Put all three VMs on Host-only (on your host PC)

**Why Host-only and not Bridged?**

| VMware network | What it is | Good for this lab? |
| --- | --- | --- |
| **Bridged** (VMnet0) | VM sits on your **home** network, like another laptop. | No. Your lab DHCP server could hand out addresses to your family's phones and fight your home router. |
| **Host-only** (VMnet1) | A private network: only the VMs (and your PC) are on it. No internet. | **Yes.** Safe and private. It's also what the DHCP lab uses. |
| **NAT** (VMnet8) | VMs share your PC's internet, VMware gives addresses. | Not for this lab. |

For **each** VM (2019, 2022, 2025):

1. VMware → select the VM → **Edit virtual machine settings** (or VM → **Settings**).
2. Click **Network Adapter**. In the list it still says **Bridged (Automatic)**.
3. On the right, choose **Host-only: A private network shared with the host** → **OK**.

![Server 2019: Network Adapter changed from Bridged to Host-only](../screenshots/05-2019-vmware-network-host-only.png)

**You should see:** in the VM's **Devices** list, **Network Adapter: Host-only**.

![Server 2019 devices list shows Host-only](../screenshots/06-2019-summary-host-only.png)

Do the same for Server 2022 and Server 2025:

![Server 2022: choosing Host-only](../screenshots/07-2022-vmware-network-host-only.png)

![Server 2022 devices list shows Host-only](../screenshots/08-2022-summary-host-only.png)

![Server 2025 devices list shows Host-only](../screenshots/09-2025-summary-host-only.png)

> **Tip: is the same VM listed twice in your Library?** In my lab, **WinSRV-2019** appeared twice. Before you change settings, look at **Virtual Machine Details → Configuration file** at the bottom (for example `D:\VMs\WinSRV-2019\WinSRV-2019.vmx`) to make sure you're editing the VM you actually start. To clean up the duplicate, right-click it → **Remove** (this only removes it from the list; it doesn't delete any files).

## Step 2 — Open the IPv4 settings on Server 2019

1. Press `Win + R`, type **`ncpa.cpl`**, press Enter. (This opens **Network Connections** straight away.)
   *Long way:* Control Panel → Network and Internet → Network and Sharing Center → **Change adapter settings**.
2. Right-click **Ethernet0** → **Properties**.
3. Click **Internet Protocol Version 4 (TCP/IPv4)** (don't untick it!) → **Properties**.

![Ethernet0 Properties: select Internet Protocol Version 4](../screenshots/10-ethernet0-properties-ipv4.png)

## Step 3 — Type the static IP

1. Select **Use the following IP address** and type:
   - IP address: `192.168.0.101`
   - Subnet mask: `255.255.255.0` (Windows fills this in when you click the box; check it)
   - Default gateway: `192.168.0.1`
2. Select **Use the following DNS server addresses**:
   - Preferred DNS server: `192.168.0.1`
   - Alternate DNS server: leave empty
3. Click **OK**, then **Close**.

This is Server 2019 in my lab:

![Server 2019 IPv4 properties with 192.168.0.101](../screenshots/02-ipv4-properties-static-101.png)

> **Check every number before clicking OK.** A very common mistake is typing **198**.168 instead of **192**.168. If you do, Windows shows this warning:
>
> ![Warning: the default gateway is not on the same network segment](../screenshots/03-typo-198-gateway-warning.png)
>
> *"The default gateway is not on the same network segment (subnet)…"* means: your IP says you live on street `198.168.0`, but your gateway is on street `192.168.0`. They don't match. **Always click No**, fix the number, and click OK again.

If Windows asks **"Do you want to allow your PC to be discoverable by other PCs and devices on this network?"**, click **Yes** (it's your private lab).

## Step 4 — Check that it worked on Server 2019

**Way 1 (picture):** in Network Connections, double-click **Ethernet0** → **Details…**

![Details after the change: DHCP Enabled No, IPv4 192.168.0.101](../screenshots/04-details-after-static-101.png)

**You should see:**

- **DHCP Enabled: No** (you typed it by hand now)
- **IPv4 Address: 192.168.0.101**
- Subnet Mask `255.255.255.0`, Default Gateway `192.168.0.1`, DNS Server `192.168.0.1`

**Way 2 (command):** open Command Prompt and run:

```cmd
ipconfig /all
```

Look for the same values under **Ethernet adapter Ethernet0**.

> **"Unidentified network" and a yellow ⚠ on the network icon?** That's **normal** in this lab. Windows tries to reach the gateway and the internet, finds nothing (there is no real router at `192.168.0.1`), so it says "Unidentified network" and "No internet". Your servers can still talk to each other.
>
> ![Ethernet0 shows Unidentified network: normal in this lab](../screenshots/14-unidentified-network.png)

## Step 5 — Do the same on Server 2022 and Server 2025

Repeat **Steps 2–4** on the other two servers. **Only the IP address changes**:

| Server | IP address | Everything else |
| --- | --- | --- |
| 2022 | `192.168.0.102` | same mask, gateway and DNS |
| 2025 | `192.168.0.103` | same mask, gateway and DNS |

> 🔧 **Real mistake (Server 2022): the third number was 1, not 0.**
>
> I typed **192.168.1.102** instead of 192.168.0.102:
>
> ![Mistake: IP typed as 192.168.1.102](../screenshots/11-2022-mistake-192-168-1-102.png)
>
> Windows warned me that the gateway is not on the same network:
>
> ![The gateway warning for 192.168.1.102](../screenshots/12-2022-mistake-gateway-warning.png)
>
> I clicked **Yes**, so Windows **saved the wrong address**. The Details window showed it:
>
> ![Details show the wrong IP 192.168.1.102](../screenshots/13-2022-mistake-details-1-102.png)
>
> **Why it's wrong:** with mask `255.255.255.0`, `192.168.1.x` is a **different street** from `192.168.0.x`. Server 2022 could not reach the other two servers.
>
> **The fix:** open the IPv4 properties again, change the **1** to **0**, and click OK:
>
> ![Fixed: 192.168.0.102](../screenshots/15-2022-fixed-ipv4-0-102.png)
>
> **Lesson:** that warning is your friend. If you see it, click **No** and check the numbers.

**Server 2022, correct result:** DHCP Enabled **No**, IPv4 Address **192.168.0.102**.

![Server 2022 details: 192.168.0.102](../screenshots/16-2022-details-0-102.png)

**Server 2025:**

![Server 2025 IPv4 properties: 192.168.0.103](../screenshots/17-2025-ipv4-103.png)

![Server 2025 details: 192.168.0.103](../screenshots/18-2025-details-103.png)

On Server 2025 the adapter may say **"Identifying…"** for a minute. Then it changes to "Unidentified network". That's normal.

<details><summary>Same thing in PowerShell (optional, run as Administrator)</summary>

First check the adapter name with `Get-NetAdapter` (in our VMs it's `Ethernet0`). Then, for example on Server 2022:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 192.168.0.102 -PrefixLength 24 -DefaultGateway 192.168.0.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.0.1
```

`-PrefixLength 24` is the same as mask `255.255.255.0`. If the adapter still has an old address from DHCP, first run `Set-NetIPInterface -InterfaceAlias "Ethernet0" -Dhcp Disabled`.
</details>

## Step 6 — Allow ping through the firewall (on all three servers)

`ping` sends a small "are you there?" message (called an **ICMP Echo Request**). Windows Firewall blocks it by default, so the ping fails even when the network is fine.

> 🔧 **Real mistake (Server 2022): turning the whole firewall off.**
>
> To make ping work, I first turned Windows Defender Firewall **off** for Private and Public networks:
>
> ![Mistake: firewall turned off on Server 2022](../screenshots/19-2022-mistake-firewall-off.png)
>
> Ping then works, but **this is the wrong fix**. It's like removing the front door of the house because one visitor couldn't knock. A server with no firewall is open to every kind of traffic, not only ping. In a company this would fail a security check.
>
> **The fix:** turn the firewall back **on** (Control Panel → Windows Defender Firewall → **Turn Windows Defender Firewall on or off** → **Turn on** for both) and add one small rule that allows **only ping** (below).
>
> ![Firewall turned back on for Private and Public](../screenshots/20-2022-firewall-back-on.png)

First, check that the firewall is **on** on every server (Server 2019 shown):

![Server 2019 firewall is on](../screenshots/21-2019-firewall-on.png)

Then, on **each** server, open **PowerShell as Administrator** (right-click Start → **Windows PowerShell (Admin)**, or **Terminal (Admin)** on Server 2025) and run:

```powershell
New-NetFirewallRule -DisplayName "Allow Ping" -Protocol ICMPv4 -IcmpType 8 -Action Allow
```

**You should see:** `DisplayName : Allow Ping`, `Enabled : True`, `Direction : Inbound`, `Action : Allow`, and `Status : The rule was parsed successfully from the store.`

![Server 2019: Allow Ping rule created](../screenshots/22-2019-allow-ping-rule.png)

![Server 2022: Allow Ping rule created](../screenshots/23-2022-allow-ping-rule.png)

![Server 2025: Allow Ping rule created](../screenshots/24-2025-allow-ping-rule.png)

`-IcmpType 8` means "Echo Request", the ping message. `Profile : Any` means the rule works on every network type (including "Unidentified network", which Windows treats as Public). This rule only allows ping; everything else stays protected.

<details><summary>Same thing with the mouse (optional)</summary>

`Win + R` → **`wf.msc`** → **Inbound Rules** → find **File and Printer Sharing (Echo Request - ICMPv4-In)** → right-click → **Enable Rule** (enable every line with that name, there's one per profile).
</details>

## Step 7 — The test: ping each other

On **Server 2019**:

```cmd
ping 192.168.0.102
ping 192.168.0.103
```

On **Server 2022**:

```cmd
ping 192.168.0.101
ping 192.168.0.103
```

On **Server 2025**:

```cmd
ping 192.168.0.101
ping 192.168.0.102
```

**You should see** lines like `Reply from 192.168.0.102: bytes=32 time<1ms TTL=128` and `Lost = 0 (0% loss)`. (Windows sends 4 pings. If you press `Ctrl + C` early, like I did, it stops sooner; that's fine.)

**My real results:**

From **Server 2019** → 2022 and 2025:

![Ping from Server 2019: replies from .102 and .103](../screenshots/25-ping-from-2019.png)

From **Server 2022** → 2019 and 2025:

![Ping from Server 2022: replies from .101 and .103](../screenshots/26-ping-from-2022.png)

From **Server 2025** → 2019 and 2022:

![Ping from Server 2025: replies from .101 and .102](../screenshots/27-ping-from-2025.png)

🎉 All six pings got replies with **0% loss**. The three servers can talk to each other.

## My lab results (Dec 6, 2026)

| Server | VMware network | IP / mask | Gateway / DNS | DHCP Enabled | Firewall | Allow Ping rule |
| --- | --- | --- | --- | --- | --- | --- |
| WinSRV-2019 | Host-only | 192.168.0.101 / 255.255.255.0 | 192.168.0.1 | No | On | Yes |
| Windows Server 2022 | Host-only | 192.168.0.102 / 255.255.255.0 | 192.168.0.1 | No | On (turned back on) | Yes |
| WinSRV-2025 | Host-only | 192.168.0.103 / 255.255.255.0 | 192.168.0.1 | No | On | Yes |

| Ping | Result |
| --- | --- |
| 2019 → 2022 (.102) | Replies, 0% loss |
| 2019 → 2025 (.103) | Replies, 0% loss |
| 2022 → 2019 (.101) | Replies, 0% loss |
| 2022 → 2025 (.103) | Replies, 0% loss |
| 2025 → 2019 (.101) | Replies, 0% loss |
| 2025 → 2022 (.102) | Replies, 0% loss |

## Verification checklist

Tick each line when it's true.

| # | Check | Command / place | Expected |
| --- | --- | --- | --- |
| 1 | All three VMs on the same network | VM → Settings → Network Adapter | **Host-only** on all three |
| 2 | 2019 has its static IP | `ipconfig /all` on 2019 | IPv4 `192.168.0.101`, DHCP Enabled **No** |
| 3 | 2022 has its static IP | `ipconfig /all` on 2022 | IPv4 `192.168.0.102`, DHCP Enabled **No** |
| 4 | 2025 has its static IP | `ipconfig /all` on 2025 | IPv4 `192.168.0.103`, DHCP Enabled **No** |
| 5 | Same mask everywhere | `ipconfig /all` | `255.255.255.0` on all three |
| 6 | Firewall is ON everywhere | Control Panel → Windows Defender Firewall | Green shields for Private and Public |
| 7 | Ping rule on every server | `Get-NetFirewallRule -DisplayName "Allow Ping"` | `Enabled : True` |
| 8 | 2019 ↔ 2022 | `ping 192.168.0.102` from 2019, and back | Replies, 0% loss |
| 9 | 2019 ↔ 2025 | `ping 192.168.0.103` from 2019, and back | Replies, 0% loss |
| 10 | 2022 ↔ 2025 | `ping 192.168.0.103` from 2022, and back | Replies, 0% loss |

## Troubleshooting

| Problem | Likely cause and fix |
| --- | --- |
| Warning: *"The default gateway is not on the same network segment"* | A typo in the first three numbers: **198**.168.0 or 192.168.**1** instead of 192.168.0 (both happened in my lab), or a wrong mask. Click **No** and fix the numbers. |
| You clicked **Yes** on that warning by mistake | Windows saved the wrong IP. Open IPv4 properties again, fix the number, click OK. Check with Details or `ipconfig /all`. |
| *"Unidentified network"*, yellow ⚠, "No internet" | **Normal here.** There's no real router at `192.168.0.1`. Ping between servers still works. |
| `Request timed out.` | 1) The **Allow Ping** rule is missing on the server you are pinging (Step 6). 2) The VMs are on different VMware networks (Step 1). 3) The target VM is off. |
| Ping works only after turning the firewall off | Wrong fix. Turn the firewall back **on** and add the **Allow Ping** rule instead. |
| `Destination host unreachable.` | The two servers are not on the same street: check the first three numbers (`192.168.0`) and the mask on both. Also check both are **Host-only**. |
| `General failure.` or `PING: transmit failed` | The adapter is disabled or the IP isn't saved. Run `ipconfig`; if Ethernet0 is missing, enable it in `ncpa.cpl`. |
| *"Windows has detected an IP address conflict"* | Two machines have the **same** IP. Each server needs its own last number (101, 102, 103). |
| `ipconfig` shows `169.254.x.x` | The adapter is still set to **Obtain automatically** and found no DHCP server. Do Step 3 again and choose **Use the following IP address**. |
| `ipconfig` still shows `10.0.0.x` | The VM is still on **Bridged** and getting an address from your home router. Do Step 1, then Steps 2–3. |
| Settings changed but nothing is different | You may have edited a **duplicate** VM in the Library. Check the **Configuration file** path under Virtual Machine Details. |

## Check your understanding

These are the quick-check questions from the day I did this lab, plus a few more. Try to answer before opening the answers.

1. Why must the first three numbers (`192.168.0`) be the same on all three servers?
2. Why do servers use a static IP instead of DHCP?
3. You can ping from 2019 to 2022, but not from 2022 to 2019. Which server needs a fix, and what fix?
4. Why do we use Host-only instead of Bridged for this lab?
5. Your server says "Unidentified network". Is the lab broken?
6. Server 2022 was set to `192.168.1.102`. Why couldn't it ping `192.168.0.101`?
7. Why is turning the firewall off a bad way to make ping work?
8. What does `ncpa.cpl` stand for, and what does it open?

<details><summary>Answers</summary>

1. They make all three servers part of the **same network** (subnet). With mask `255.255.255.0`, the first three numbers are the network ("the street") and only the last number is the computer ("the house"). Computers on the same network talk directly. If the street is different, they need a router, and we don't have one.
2. Other computers must always find a server at the same address. If a DNS or DHCP server's IP changed, clients would lose it.
3. **Server 2019**, the one that doesn't answer. The server being pinged must allow the **inbound** ping (ICMP Echo Request). 2019's firewall is blocking it, so run the **Allow Ping** rule on 2019.
4. Host-only is a private network. With Bridged, our lab DHCP server could give addresses to devices at home and fight the home router.
5. No. It only means there's no internet / real gateway. Ping between the servers still works.
6. **Different network** (that was my own answer on lab day, and it's correct ✔). With mask `255.255.255.0`, the first three numbers are the network. `192.168.1.x` and `192.168.0.x` differ in the third number, so they are different networks (different streets). Without a router between them, they can't talk. The clue was Windows' warning that the gateway is "not on the same network segment".
7. It removes **all** protection: the server is open to every kind of traffic, not just ping. The right way is to keep the firewall on and allow only what you need (one ping rule).
8. **N**etwork **C**onnections **P**anel **A**pplet. Files ending in `.cpl` are **Control Panel** files, so `ncpa.cpl` opens Network Connections directly. Other useful ones: `sysdm.cpl` (System Properties: computer name, domain), `appwiz.cpl` (Programs and Features), `firewall.cpl` (Windows Defender Firewall), `timedate.cpl` (Date and Time).
</details>

## Cleanup

Nothing to clean up: **keep these static IPs**, the DHCP lab needs them. If something went badly wrong, revert to the `before-static-IP` snapshot and start again.

**Next:** [Lab: DHCP on your VMware servers](../../../Day-06-DHCP-Installation-and-Configuration/Class-notes/English/Lab-DHCP-Split-Scope.md).
