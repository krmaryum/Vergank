# Wintel Day 06 — Class Notes (12/05/26)

Dec 5, 2026 · @khalid

**Lecture video:** [Day 06 class recording on YouTube](https://youtu.be/PW9Vl5sCQ-8)

**Language:** English | [Roman Urdu](../Roman-Urdu/Wintel-day-06-12-05-26-ur.md)

## Class overview

Day 6 was about our second server role: **DHCP (Dynamic Host Configuration Protocol)**, the server that gives IP addresses to computers automatically. The first half was theory: the four **types of communication** (unicast, multicast, broadcast, anycast), the DHCP **client** and **server**, what a **scope** is, why companies make **many scopes**, the **80/20 golden rule** for two DHCP servers, L2/L3 switches, the **requirements** before you build a DHCP server, and the **lease period**. The second half was a lab on Windows Server 2025 (the steps are the same on 2019 and 2022): install the DHCP role, create a scope, test it from a client, fix a VMware Workstation problem, make a **reservation**, add **scope options**, use **filters**, take a **backup and restore**, and make a **superscope**. The class was taught in Urdu/Hindi by Vergank Panchal; these notes are a full English rendering, organized by topic.

**In simple words:** if DNS is the network's **phone book**, DHCP is the network's **front desk**. A new device walks in and asks, "Who am I and where do I sit?" DHCP gives it an IP address, the gateway, the DNS server and a few more settings, for a limited time.

**Instructor's framing:** after DNS, DHCP is the next core server. The DHCP console also tells a new admin about **90% of a company's network design**: its departments (scopes), VLANs, gateways and DNS servers. When you join a new company, look at the DHCP server first.

## Teacher's outline (class handout)

This is the outline from the class (my `Day06` notes file), cleaned up. Each item is explained in the parts below.

- **"DHCP version 2008–2025 = 6.0"*** (Part 10)
- **Types of communication:** unicast (single-cast) – IPv4; multicast – IPv4; broadcast – IPv4; anycast – IPv6* (Part 1)
- **DHCP:** client and server. The server holds a **scope** (IP range), e.g. IPv4 Class C, network ID 24 bits + host ID 8 bits = `192.168.0.0/24` (**CIDR**), i.e. `192.168.0.0` + `255.255.255.0` (Parts 2–3)
- **Scopes per department:** IT, Sales, HR (Part 4)
- **Requirements of DHCP:** server OS (Windows) or a managed L2/L3 switch or a router; static IP (`192.168.0.103`); gateway `192.168.0.1`; DNS `192.168.0.103`; domain name `ASNetworkZone.com`; NTP (additional); IP range (from the network team); admin access; server reboot optional but take approval (Part 7)
- **Static** = permanent; **dynamic** = temporary (Part 8)
- **Lease period:** minimum, default (8 days), maximum* (Part 8)

The instructor's slide (below) shows the **80/20 golden rule** and two DHCP servers sharing one `/23` network (Part 5).

![Instructor's slide: 80/20 golden rule and split scopes on Server01 and Server02](../DHCP-80-20-split-scope-slide.png)

\* Items marked with a star are explained or corrected in *Points to double-check*. The lease table and the slide's ranges are fixed in Parts 5 and 8.

## Part 1 — The four types of communication

Before DHCP, the instructor asked: in how many ways can devices talk on a network? (Students guessed TCP/UDP, SSH, DORA and ARP. Those are protocols, not communication **types**.) There are four:

| Type | Meaning | Class example | IPv4 | IPv6 |
| --- | --- | --- | --- | --- |
| **Unicast** (single-cast) | One sender → **one** receiver | A phone or Teams call between the instructor and one student. Only those two know what was said. | Yes | Yes |
| **Multicast** | One sender → a **chosen group** | This class: the trainer teaches many students at the same time, but only the ones who joined. | Yes | Yes |
| **Broadcast** | One sender → **everyone** on the network, wanted or not | A loudspeaker in the street, or TV/FM radio. IT people listen; others find it noise. | Yes | **No** |
| **Anycast** | One sender → the **nearest one** of a group that shares the same address | Calling a company's helpline number: you are connected to the nearest available branch. | Not as a standard address type* | Yes |

**Why this matters for DHCP:** a new computer with no IP address doesn't know who the DHCP server is, so it **broadcasts**: "Is there a DHCP server here?" The switch sends that message out of **every active port**. Too many broadcasts = network "noise" that slows everyone down.

**Two ways to stop a device from broadcasting for an IP:**
1. Give it an IP address **by hand** (static), or
2. Put a **DHCP server** on the network to answer it.

## Part 2 — What is DHCP? Client and server

**DHCP = Dynamic Host Configuration Protocol.** Its main job: give **IP addresses automatically (dynamically)** to computers and other network devices, for **IPv4 or IPv6**.

### The DHCP client

- The **DHCP Client** service is built into **every** operating system: Windows, Linux, phones, printers, anything that joins a wired or Wi-Fi network. You don't install it.
- See it on Windows: `Win + R` → `services.msc` → **DHCP Client**.
- Its job: find a DHCP server and **accept** an IP address from it. It talks **only** to the DHCP server (not to DNS, AD or other servers) for this.
- If there is **no** DHCP server, it keeps broadcasting the request again and again. *(Extra: meanwhile Windows gives itself an **APIPA** address, `169.254.x.x`. If you ever see 169.254 on a PC, it means "I could not reach a DHCP server.")*

### The DHCP server

- The **server** part you must **deploy** yourself (the DHCP Server role).
- It hands out IP addresses and, with them, other settings called **options**:
  - **Default gateway** (router) of the company
  - **DNS server(s)**
  - **Domain name** (e.g. `asnetworkzone.com`)
  - Optionally a **time server (NTP)**. NTP = **Network Time Protocol**, so all computers keep the same time as the server.*
- **Ports (interview question):** the DHCP **server** listens on **UDP 67**; the **client** uses **UDP 68**.
- Speed: a new device gets its address within a few seconds; the instructor said the whole process takes **less than about 15 seconds**.

**Small vs big companies:** small companies, to save budget, run DHCP and NTP (and more) on **one** server. Big multinationals keep **DHCP and NTP on separate servers**, so if the DHCP server goes down, time service doesn't go down with it.

## Part 3 — Scope and IP addressing basics

**Scope = an IP range** (a "container") that the DHCP server hands out. Before you build DHCP you must know which range to give. Usually the **network team** decides this and tells the server team.

**Plan for growth:** if you have 1,000 employees, don't make exactly 1,000 addresses. Laptops, phones on Wi-Fi, printers and new joiners all need IPs, and the company will grow. In class we took an example of about 200 users, so a **Class C** network is enough.

### Network ID and host ID

An IPv4 address has two parts:

- **Network ID** = which network (street name)
- **Host ID** = which device on that network (house number)

In a Class C style network like `192.168.0.0/24`:

- the first **24 bits** (`192.168.0`) are the **network ID**
- the last **8 bits** are the **host ID**
- 8 bits = 2⁸ = **256** numbers (0–255). Remove 2 special ones, `.0` (the network itself) and `.255` (broadcast), and you get **254 usable hosts** (`.1` to `.254`).*

### CIDR (slash) notation

Two ways to write the same network:

| Long way | Short way (CIDR) |
| --- | --- |
| `192.168.0.0` with mask `255.255.255.0` | `192.168.0.0/24` |
| `192.168.0.0` with mask `255.255.254.0` | `192.168.0.0/23` |

`/24` means "the first 24 bits are the network part". **CIDR = Classless Inter-Domain Routing.*** It is quicker for people to say, and network devices work in this format.

### Example IP plan used in class

| IP | Used for |
| --- | --- |
| `192.168.0.1` | Default gateway (router) |
| `192.168.0.2`, `.3` … | Servers (static) |
| `192.168.0.101 / .102 / .103` | Our three lab servers (2019 / 2022 / 2025) from Day 04–05 |
| The rest | Given out by DHCP |

## Part 4 — How many scopes? Broadcast, departments and VLANs

The instructor asked: "We have about 135 devices and won't grow for two years. Do we need more than one scope?"

- **Technically:** no. If you only want devices to talk, **one scope is enough**. (Sarfaraz's answer, and it's correct for a small network.)
- **In a real company:** the server admin should **recommend multiple scopes**, and explain why to management *before* the build, because when an issue comes later management will ask "Didn't you plan this?" Reasons:
  1. **Separate servers from users.** Servers should be in a **different IP range/subnet** from employee PCs (for security and stability).
  2. **Less broadcast.** In one big flat network, every new device's broadcast reaches all ~134 other devices. Many devices = lots of unwanted noise. Split the big network into **smaller subnets**.
  3. **One scope per department:** e.g. **IT**, **Sales**, **HR**. Easy to manage and to read later.
  4. **Isolate management and employees** (Nadeem's point).

### VLANs (Sarfaraz's point)

A **VLAN (Virtual LAN)** splits one physical switch into several separate networks. The **network team** creates VLANs on the switches (e.g. VLAN 10 = Sales, VLAN 20 = HR). The **server team** then creates a DHCP **scope for each VLAN's subnet**, so each department gets addresses from its own range. Each VLAN is its own broadcast area, which is exactly how broadcasts are kept small.

## Part 5 — Redundancy: the 80/20 golden rule and split scopes

**Problem:** one DHCP server is a **single point of failure**. If its OS corrupts, a virus hits, or the motherboard/CPU/RAM dies, new devices can't get addresses and broadcasts increase.

**Idea:** add a **second DHCP server**. Unlike DNS, there is **no primary or secondary** in DHCP: both servers are equal.

Khalid suggested **syncing** the two servers. The instructor said syncing needs **clustering**, which comes later in the course.* Without clustering, Microsoft's classic answer is the **80/20 rule**:

### The 80/20 "golden rule"

- Put **80%** of the addresses on **DHCP Server 01** and the other **20%** on **DHCP Server 02**.
- Both servers serve the **same network**, but their ranges **don't overlap**, so they never give out the same IP twice.
- If Server 01 dies, Server 02 still has 20% of the addresses for new devices. The network is not completely down.
- The rule is **not fixed**: 70/30, 60/40, even 50/50 are fine. Choose based on how many free addresses you need if one server fails.

**Worked example (my own, for a `/24`):** we need about 100 client addresses.

| Server | Range it gives out | Share |
| --- | --- | --- |
| Server 01 | `192.168.0.21` – `192.168.0.100` | 80 addresses (80%) |
| Server 02 | `192.168.0.201` – `192.168.0.220` | 20 addresses (20%) |

In Windows, you do this by creating the **same scope** (`192.168.0.0/24`) on **both** servers and using **exclusions** so each server only gives out its own part.

### What happens if one server goes down?

Example: the shift starts at 10:00 and Server 01 crashes at 11:30.

- By 11:30 most devices already have an IP **lease** (for the day, or longer). They keep working; their IP does **not** change.
- Only devices that join **after** the crash (late arrivals) need a new IP. They get one from **Server 02**.
- That gives you time to **restore** the broken server.

### The instructor's two "no downtime at all" designs

The instructor then went beyond 80/20: give **each server its own big range**, so either server alone can serve everyone.

1. **Two subnets + a router:** Server 01 serves `192.168.0.0/24`, Server 02 serves `192.168.1.0/24`, and a **router** joins the two networks. *(Correction: broadcasts don't cross routers, so the router needs a **DHCP relay agent** ("IP helper") to pass DHCP requests to a server in the other subnet. And to cover a failure, each server needs a scope for **both** subnets.)*
2. **No router, use a bigger subnet (/23):** change the mask from `/24` to **`/23`** (`255.255.254.0`) on both servers. Now `192.168.0.x` **and** `192.168.1.x` are **one network** and can talk without a router.

### The slide, explained (and corrected)

The slide shows design 2:

| | Server01 | Server02 |
| --- | --- | --- |
| Server's own IP | `192.168.0.2/23` (`255.255.254.0`) | `192.168.1.2/23` (`255.255.254.0`) |
| Scope ranges | `192.168.0.1–100` and `192.168.1.1–100` | `192.168.0.101–254` and `192.168.1.101–254` |

Points to fix before you use it:

1. **One network, one scope.** `192.168.0.0/23` runs from `192.168.0.0` to `192.168.1.255` (510 usable hosts). In Windows DHCP that is **one scope**: `192.168.0.1 – 192.168.1.254`, mask `255.255.254.0`. You can't create two scopes with the same network ID on one server. Each server's "two ranges" are made with **exclusions** inside that one scope.
2. **Exclude the fixed IPs.** Server01's ranges start at `192.168.0.1`, which is the **gateway**, and include `192.168.0.2` (**Server01's own IP**) and `192.168.1.2` (**Server02's IP**). Always exclude the gateway, the servers and any other static IPs.
3. **Inside a /23, `192.168.0.255` and `192.168.1.0` are normal usable addresses.** Only `192.168.0.0` (network) and `192.168.1.255` (broadcast) are special.
4. **The ranges on the slide are close to 40/60, not 80/20** (Server01 = 200 addresses, Server02 = 308). That's fine: the rule is flexible, as the instructor said.

A corrected version (keeping the slide's split):

| | Server01 (`192.168.0.2/23`) | Server02 (`192.168.1.2/23`) |
| --- | --- | --- |
| Scope (same on both) | `192.168.0.1 – 192.168.1.254`, mask `255.255.254.0` | same |
| Exclude | `192.168.0.1 – 192.168.0.20` (gateway + servers), `192.168.0.101 – 192.168.1.20`, `192.168.1.101 – 192.168.1.254` | `192.168.0.1 – 192.168.0.100`, `192.168.1.0 – 192.168.1.20` (incl. `.1.2`) |
| Hands out | `.0.21–.0.100` and `.1.21–.1.100` | `.0.101–.0.255` and `.1.21–.1.254` |

### Failover (preview)

DHCP can be set up **without failover** (what we did today) or **with failover** (high availability). Failover clustering will be shown in the clustering chapter.*

## Part 6 — L2 and L3 switches; managed vs unmanaged

(Asked by a classmate without an IT background; Sarfaraz and the instructor explained.)

**OSI model refresher** (7 layers; today we need the first three):

| Layer | Name | Device | Works with |
| --- | --- | --- | --- |
| 1 | Physical | Hub, cables, ports | Bits |
| 2 | Data Link | **Switch** (L2) | **MAC** addresses |
| 3 | Network | **Router**, **L3 switch** | **IP** addresses |

- **L2 switch:** connects devices inside **one** network using MAC addresses.
  - **Unmanaged:** buy it (8/16/24 ports), plug in power and cables, done. No settings at all.
  - **Managed:** you can configure it: **VLANs**, **port security** (e.g. port 5 only works for one specific PC; another laptop is blocked), **STP/RSTP** (stops loops), and so on.
- **L3 switch:** an advanced switch (common since about 2008–2010) that does **switching + basic routing**. A company may not need a separate router. L3 switches are always **managed**.

A **managed** L2/L3 switch or a **router** can also act as a DHCP server. In this course we use Windows Server.

## Part 7 — Requirements before you install DHCP

1. **A device to run it:** a Windows (or Linux) server OS, a **managed** L2/L3 switch, or a router.
2. **A static IP on the DHCP server** itself (e.g. `192.168.0.103` on our Server 2025).
3. **The gateway IP** (e.g. `192.168.0.1`).
4. **The DNS server IP(s)**: one, two or all of them (e.g. `192.168.0.103`, or `.101` and `.102`).
5. **The domain name** (e.g. `asnetworkzone.com`), so clients are told the domain too.
6. **NTP:** additional, not required.
7. **The IP range to hand out**, which the network team provides. This is the most important one.
8. **Admin access** on the server.
9. **Reboot approval.** Installing DHCP does **not** need a restart, but if the server was **patched** earlier and not rebooted, it will ask for one. Get reboot approval in advance.

### Working in a company: changes, emails and SLAs

- Work like this comes as a **change** (with a **CTASK** number) in the ticketing tool, usually 1–3 days before it's due. The network team should already have put the range, gateway, etc. in it.
- **Read the task as soon as you get it.** If anything is missing, **email** the network team at once (mention the change number), **attach that email to your task**, and send a **follow-up** before the deadline. A phone call is fine, but always follow it with an email.
- Then if the deadline (**SLA**) is missed, your email proves the delay came from the other team. Sending the email at the last minute is not acceptable.
- Your **visibility** in a company comes from your **emails and task closures**; that's what managers look at for appraisals.
- **P1 / P2:** priority-1 incident = "the bomb has exploded" (critical outage). P2 = "the bomb has fallen but not exploded yet". Follow the checklist, keep updating, and you'll be fine.

## Part 8 — Static vs dynamic IP, and the lease period

| | Static | Dynamic |
| --- | --- | --- |
| Who sets it | An admin, by hand | The DHCP server |
| How long | **Permanent**, until someone changes it on that machine | **Temporary**: a **lease** for a fixed time, then it goes back to the DHCP pool |
| Used for | Servers, gateway, printers | Users' PCs, laptops, phones |

**Lease period (pen example):** if you borrow a classmate's pen, you keep it until the class ends and then give it back. A DHCP lease is the same: the device **borrows** an IP for a set time.

### Lease period limits in Windows DHCP (corrected table)

My raw notes had the numbers in the wrong columns. Here is the clear version:

| | Days | Hours | Minutes |
| --- | --- | --- | --- |
| **Minimum** | 0 | 0 | **1** |
| **Default** | **8** | 0 | 0 |
| **Maximum** | **999** | **23** | **59** |

The boxes in the wizard won't go higher than **999** days, **23** hours or **59** minutes. *(Extra: the scope's Properties also have an **Unlimited** option. Don't use it for clients.)*

- **1 minute:** possible, but not used in real life. Devices would ask again and again and flood the network with DHCP traffic.
- **Very short (30 min – 1 hour):** useful for places like **cafés** or **government offices** where visitors use Wi-Fi briefly.
- **999 days (about 2.7 years):** also bad. Every device that ever connected would hold its IP for years and your pool would run out.
- **Instructor's best practice:** match the lease to the **office shift**, plus a buffer, because IT shifts often stretch. For an 8-hour shift use **9 hours**. In the end the network team's value in the task wins.
- *Extra:* a client doesn't wait until the lease ends. It tries to **renew at 50%** of the lease time (and again at 87.5%), so working devices keep the same IP. Microsoft's default for office wired networks is 8 days; short leases are mainly for Wi-Fi/guest networks.

## Part 9 — How a client gets an address: DORA (extra, not taught yet)

A student guessed "DORA" earlier. It isn't a communication type, but it's the **DHCP process** and a top interview question, so learn it now:

1. **D**iscover — client broadcasts: "Any DHCP server here?" (from UDP 68 to UDP 67)
2. **O**ffer — server: "You can have `192.168.0.21`."
3. **R**equest — client: "Yes, I'll take `192.168.0.21`." (broadcast, so other servers know)
4. **A**cknowledge — server: "Confirmed. It's yours for 9 hours, and here are your gateway and DNS."

## Part 10 — Lab: install the DHCP Server role

**Lab setup in class:** the instructor's servers were set to **Host-only** (instead of Bridged) for today. Tip: keep practice VMs on **Host-only** so they don't keep downloading Windows updates and slowing down; keep a clean copy of your VM image as a backup.

1. Check the OS: `Win + R` → `winver` (class: Windows Server 2025 Datacenter, 24H2).
2. Check the static IP: `ncpa.cpl` → adapter → **Properties** → IPv4 (class: `192.168.0.103`).
3. Optional: `services.msc` → before installing there's only **DHCP Client**; **DHCP Server** appears after the role is installed.
4. **Server Manager** → **Manage** → **Add Roles and Features** → Next → Role-based → select your server → tick **DHCP Server** → **Add Features** → Next … → **Install**. (No restart needed; tick "Restart automatically if required" only if you have approval.) Server 2025 was slow to install; 2019 and 2022 are quicker.
5. Open the console: `Win + R` → **`dhcpmgmt.msc`**. (`.msc` = Microsoft **Management** Console snap-in.*) Or: Start → search "DHCP" (2025), or **Tools / Administrative Tools → DHCP** (2019/2022). You can pin it to the taskbar.
6. *(Extra, recommended)* In Server Manager click the **flag** → **Complete DHCP configuration** → Commit. This creates the local **DHCP Administrators** and **DHCP Users** groups. In a domain it also **authorizes** the server in Active Directory.

In the console you'll see the server with **IPv4** and **IPv6**. Under IPv4: Server Options, Policies, Filters (and Scopes once you make one).

**Interview question: "What is the DHCP version?"** The instructor's answer: from Windows Server 2008 to 2025 it's "DHCP version 6", because before 2008 the console only had IPv4, and from 2008 it supports **both IPv4 and IPv6**.* *(See the correction: the accurate way to say it is that Server 2008 and later support **DHCPv4 and DHCPv6**.)*

## Part 11 — Lab: create a scope (New Scope Wizard)

Right-click **IPv4** → **New Scope** → Next.

1. **Name and description.** Don't invent a name: use what the change task says, e.g. the department (**IT**, **Sales**), or the **VLAN number** (e.g. `1573`). Class: **ASNetworkZone Lab**. In **Description** put the CTASK number; with no ticketing tool, write the build date (class: `5 Dec 2026`) so future admins know when it was made.
2. **IP address range:** start `192.168.0.1`, end `192.168.0.254`. Length/mask `24` / `255.255.255.0` (change it only if the network team says so, e.g. `/23` = `255.255.254.0`).
3. **Add exclusions and delay:** IPs already in use that DHCP must **not** hand out. Class: `192.168.0.1 – 192.168.0.20` (gateway + future servers) and `192.168.0.103` (the DHCP server itself; for a single IP put the same address in Start and End).
4. **Lease duration:** class used **9 hours** (8-hour shift + 1).
5. **Configure DHCP options:** **Yes, configure now**.
6. **Router (default gateway):** `192.168.0.1` → Add.
7. **Domain name and DNS servers:** parent domain `asnetworkzone.com`; add the DNS server. **Resolve** by domain name didn't work because we're in a **workgroup**, so the instructor typed the **server name** and clicked Resolve, or you can type the IP (`192.168.0.103`) directly → Add.
8. **WINS servers:** skip (nobody uses WINS today).
9. **Activate scope:** **Yes, activate now** (or later, if the task says so).
10. Finish. An **inactive** scope shows a **red down-arrow**; right-click → **Activate** to start it.

## Part 12 — Lab: test from a client (and fix VMware)

1. On a second VM: `ncpa.cpl` → adapter → IPv4 → **Obtain an IP address automatically** (and obtain DNS automatically) → OK.
2. Double-click the adapter → **Details**.

**Problem in class:** the client got `192.168.126.128`, which is **not** from our scope. It came from **VMware's own DHCP** on the Host-only network.

**Fix (on the host PC):** VMware Workstation → **Edit** → **Virtual Network Editor** → **Change Settings** (admin) → select **VMnet1** (Host-only) → **untick "Use local DHCP service to distribute IP address to VMs"** → Apply → OK.
(VMnet0 = Bridged, VMnet1 = Host-only, VMnet8 = NAT.)

3. On the client, **disable then enable** the network adapter (or `ipconfig /release` and `ipconfig /renew`).
4. Now Details shows `192.168.0.21`: the first free address after the excluded `.1–.20`. It also shows lease obtained/expires (9 hours later), the gateway, the **DHCP server** and the **DNS server**.
5. On the server: scope → **Address Leases** lists every device that received an IP (name, IP, MAC, expiry).

### Useful commands (run CMD/PowerShell **as administrator**)

| Command | What it does |
| --- | --- |
| `ipconfig` | Shows IP, mask, gateway |
| `ipconfig /all` | Full details: MAC, DHCP enabled, DHCP server, DNS, lease obtained/expires |
| `ipconfig /release` | Gives the current IP back to DHCP |
| `ipconfig /renew` | Asks DHCP for an IP again |

## Part 13 — Lab: reservations

A **reservation** = "this device (by **MAC address**) always gets **this** IP". Use it for the boss's PC, printers, print servers, management devices. They get their IP instantly and never "fight" for one, even if the pool is full.

- **Way 1:** Address Leases → right-click the device → **Add to Reservation** (it keeps its current IP).
- **Way 2:** Reservations → **New Reservation** → name (or CTASK), IP (class: `192.168.0.35`), **MAC address** (copy it from the lease's Properties), description → supported types **Both** (DHCP and BOOTP; BOOTP is the pre-2000 ancestor of DHCP) → Add.
- You can't edit the IP of an existing reservation: **delete** it and make a new one.
- On the client: `ipconfig /release` then `ipconfig /renew` → now it gets `192.168.0.35`.

## Part 14 — Lab: scope options

Scope Options show what DHCP tells clients. Right now: **003 Router** and **006 DNS Servers** (and **015 DNS Domain Name** once you're in a domain; in our workgroup it wasn't sent).

To add more: right-click **Scope Options** → **Configure Options**. In class the instructor ticked the **Time Server** option and added the server by name → Resolve → Add → OK, so clients are told where to get the time.*

- **Scope options** apply to one scope; **Server options** apply to **all** scopes on the server.
- Later, **Group Policy** in Active Directory will be the better way to set things like time.

## Part 15 — Lab: filters (Allow and Deny)

Filters control **which devices** get an IP, by **MAC address**. (Analogy: relatives you'd rather not host: you don't refuse them, you just make excuses.)

- **Deny list:** right-click **Deny** → **Enable**, then **New Filter** → add the unwanted device's MAC. That device will **not** get an IP from this server.*
- **Allow list:** enable **Allow** and add the MAC of **every** company device (from your **asset inventory**). Then **only** those devices get IPs; nobody else does.
- There's no "guest" filter with a time limit; for guests you'd use a separate scope with a short lease.
- *(Extra: a user can still type a static IP by hand, so filters are a control, not full security. Real protection uses switch port security / 802.1X.)*

## Part 16 — Lab: backup and restore

- **Backup:** right-click the **server name** → **Backup**. Default folder: `C:\Windows\System32\dhcp\backup`. You can choose another drive (D:, E:) or a NAS/SAN path. *(Extra: Windows also backs up the DHCP database automatically every 60 minutes to that folder.)*
- **Restore:** right-click the server → **Restore** → pick the backup folder. Windows warns that the **DHCP service will stop and restart**, so take that risk only when you can (and with approval).
- Demo in class: a reservation and a scope option were deleted "by mistake", then **restored**. Both came back.

## Part 17 — Lab: superscope and multicast scope

**Second scope:** class made **ASNetworkZone Prod** with range `192.168.1.1 – 192.168.1.254`, lease 9 hours, no options.

**Superscope (interview question):** right-click IPv4 → **New Superscope** → name (class: `ASNetworkZone_IP`) → **Ctrl+click** to choose the scopes (at least two) → Finish. A superscope is a **group of scopes**; easier to manage. *(Extra: its real technical use is when **two or more subnets run on the same physical network** ("multinets"), so one DHCP server can hand out addresses from both.)*

**Multicast scope (interview question):** right-click IPv4 → **New Multicast Scope**. It hands out **Class D** multicast addresses (`224.0.0.0 – 239.255.255.255`) to applications/devices that use multicasting. Rare in companies; know what it is for interviews. (Not created in class.)

**Three scope types to remember:** **scope**, **superscope**, **multicast scope**.

## Part 18 — Homework lab: two DHCP servers

- Take a **second server**, install DHCP, and split the addresses as in Part 5 (80/20 or the slide's /23 design).
- You need **three machines**: Server 01, Server 02 and a **client**.
- Shut down (or stop DHCP on) one server; on the client run `ipconfig /release` + `/renew` (or disable/enable the adapter) and check that the **other** server now gives an IP (`ipconfig /all` → **DHCP Server** line).
- Step-by-step guide for our VMs: [Lab: DHCP on your VMware servers](Lab-DHCP-Split-Scope.md).

## Career and work-life asides

- **Learn by teaching:** the instructor asks students (like Sarfaraz) to explain topics: it builds bonding, and you master a thing by teaching it. He became a trainer by accident: classmates kept asking him to explain things.
- **Data center series:** the instructor is publishing a YouTube series on data centers (server room vs data center, Tier 1/2/3, cloud's impact). He was busy with a **Nutanix** project this week (Prism Central, patching AHV hosts, DR drill).
- **Question of the Day:** the **ASNetworkZone** YouTube channel has a **Posts** section with a daily quiz (VMware, cloud, networking) with explanations. Try it at least every other day.
- **VM tip:** VMs used every day on Bridged mode keep pulling updates; use Host-only for practice and keep a copy of a clean image.

## Points to double-check (exam vs class)

Some statements in class (or in my raw notes) were simplified, or were slips of the tongue. Learn the correct version. These come from my own knowledge, not a fresh lookup, so verify them against Microsoft Learn or the RFCs.

| Said in class / raw notes | What's actually the case |
| --- | --- |
| "DHCP version 2008–2025 = 6.0" | There is no "DHCP 6.0" product version. Since **Windows Server 2008** the DHCP Server role supports **two protocols: DHCPv4 (for IPv4) and DHCPv6 (for IPv6)**, which is why the console shows both. A good interview answer: "Windows Server 2008 onward supports DHCPv4 and DHCPv6." |
| Anycast works only in IPv6; IPv6 "maybe" also has broadcast | **IPv6 has no broadcast at all**; it uses **multicast** instead. Anycast is a formal address type in **IPv6**; in IPv4 it's done with routing tricks (e.g. public DNS servers), not a separate address class. |
| Anycast = getting information indirectly (the trainer tells Sarfaraz, who tells everyone) | Anycast = **one address shared by several devices**; your packet goes to the **nearest** one. A better example: a helpline number that connects you to the nearest branch. The "message passed on" example is closer to a **relay**. |
| Lease table: Min 1 / 0 / 0; Default 8 days; Max 59 / 23 / 999 (and "35 days" said once) | Minimum **1 minute**; default **8 days**; maximum **999 days 23 hours 59 minutes** (see Part 8). "35" was a slip. |
| A 1-minute lease means the device asks every minute | Close: the client tries to **renew at 50%** of the lease, so with 1 minute it asks about every 30 seconds. Either way: far too much traffic. |
| 8 bits = about 255, minus 1 = 254 hosts | 8 bits = **256** values (0–255). Minus **2** (network `.0` and broadcast `.255`) = **254** usable hosts. |
| CIDR = "Class slash Inter-Domain ID" | **CIDR = Classless Inter-Domain Routing.** |
| Class C is the best practice for 200 users | A `/24` (254 hosts) is a good fit, but today we size networks with **CIDR**, not classes. Classes (A/B/C) are old; `192.168.x.x` is simply a **private** range. |
| Spoken mask for /23: "255.255.255.254" | The /23 mask is **`255.255.254.0`** (the slide is correct). |
| Slide: Server01 scope `192.168.0.1–100` + `192.168.1.1–100`; Server02 `0.101–254` + `1.101–254` | In Windows it's **one /23 scope** (`192.168.0.1–192.168.1.254`) split with **exclusions**; and you must **exclude** `.0.1` (gateway), `.0.2` and `.1.2` (the servers' own IPs). See the corrected table in Part 5. |
| Two servers on two subnets joined by a router will serve each other's clients | Broadcasts **don't cross routers**. The router needs a **DHCP relay agent / IP helper** pointing to the DHCP servers, and each server needs a scope for the other subnet to cover a failure. |
| To sync two DHCP servers you need a failover **cluster** | Since **Windows Server 2012** there is **DHCP Failover**: two DHCP servers share the same scope and sync leases, in **Load Balance** (e.g. 50/50) or **Hot Standby** mode, **without** Windows Failover Clustering. Clustering is another (older, heavier) option. 80/20 split scope is the classic method when neither is used. |
| NTP = "Network Tie Protocol"; DHCP gives clients the time zone | **NTP = Network Time Protocol.** The DHCP option only tells clients **where** a time server is (option **004 Time Server** / **042 NTP Servers**). It doesn't set the **time zone**. Windows PCs mostly ignore it: in a domain they sync time from the domain controllers. |
| Add Roles and Features was spoken as "add VLAN feature" | It's **Add Roles and Features**. |
| `dhcpmgmt.msc`: MSC = "Microsoft Services Console" | `.msc` = **Microsoft Management Console** snap-in. |
| Activating the scope "authorizes" it | **Activate** = the scope starts handing out IPs. **Authorize** is different: in an Active Directory domain, a DHCP **server** must be **authorized in AD** before it can work (this stops rogue DHCP servers). In a workgroup no authorization is needed. |
| Deny filter: "even if it's connected, DHCP will give it an IP" | A MAC in the **Deny** list will **not** get an IP. (Slip of the tongue.) |
| A VLAN number is the VLAN's "port number"; by default all ports are in "VLAN 0" | It's the **VLAN ID** (1–4094), not a port number. On most switches all ports are in **VLAN 1** (the default VLAN) out of the box. |
| A superscope is just a collection of scopes for easy management | True, and its main technical purpose is serving **multiple subnets on one physical network** (multinets). |
| Multicast range "224.0.0.0 to 239.254.200" (spoken) | Class D multicast is **`224.0.0.0 – 239.255.255.255`**. |
| DHCP "IP version 4 and IP address" in the console | The console shows **IPv4** and **IPv6** under the server. |

**Correct as taught:** DHCP server = UDP **67**, client = UDP **68**; default lease **8 days**; scope = IP range; exclusions; reservations need the **MAC address**; backup path `C:\Windows\System32\dhcp\backup`; restore restarts the DHCP service; VMware VMnet0/1/8 = Bridged/Host-only/NAT.

## Summary

Day 6 was DHCP, the server that hands out IP addresses automatically.

- **Communication types:** unicast (one-to-one), multicast (one-to-group), broadcast (one-to-all, IPv4 only), anycast (one-to-nearest, IPv6). A device with no IP **broadcasts** to find DHCP.
- **DHCP:** Dynamic Host Configuration Protocol. The **client** service is in every OS; the **server** role you install. Server UDP **67**, client UDP **68**. It gives IP + mask + gateway + DNS + domain name (+ optional time server).
- **Scope:** an IP range. `/24` = 254 usable hosts; CIDR = slash notation. Use **multiple scopes** (per department/VLAN) to cut broadcasts and keep servers separate from users.
- **Redundancy:** two DHCP servers with **non-overlapping** ranges of the same network: the **80/20 rule** (70/30, 60/40, 50/50 also OK), or bigger subnets (/23). Leases keep working if one server dies. DHCP Failover (2012+) or clustering = high availability.
- **Switches:** L2 = MAC, L3 = IP + routing; managed switches support VLANs and port security.
- **Requirements:** server OS/managed switch/router, static IP, gateway, DNS, domain name, IP range (network team), admin access, reboot approval. Missing info → email the network team, attach it to the task.
- **Lease:** static = permanent, dynamic = leased. Min 1 minute, default 8 days, max 999 d 23 h 59 m. Match it to the shift + a buffer (e.g. 9 hours).
- **Lab:** Add Roles and Features → DHCP Server → `dhcpmgmt.msc` → New Scope (name/CTASK, range, exclusions, lease, router 003, DNS 006, activate). Disable VMware's DHCP on **VMnet1**. Test with `ipconfig /all`, `/release`, `/renew`. Then reservations (MAC), scope options, Allow/Deny filters, backup/restore, superscope, multicast scope.

## Flashcards

Cover the Answer column and test yourself. Answers use the exam-correct values.

| # | Question | Answer |
| --- | --- | --- |
| 1 | What does DHCP stand for? | Dynamic Host Configuration Protocol |
| 2 | What is DHCP's main job? | To give IP addresses (and settings like gateway and DNS) to devices automatically |
| 3 | Name the four types of communication | Unicast, multicast, broadcast, anycast |
| 4 | Unicast means? | One sender to one receiver (one-to-one) |
| 5 | Multicast means? | One sender to a chosen group (like a class) |
| 6 | Broadcast means? | One sender to everyone on the network (like a loudspeaker or FM radio) |
| 7 | Anycast means? | One address shared by several devices; the packet goes to the nearest one |
| 8 | Which IP version has no broadcast? | IPv6 (it uses multicast instead) |
| 9 | Why does a new device broadcast on the network? | It has no IP and doesn't know who the DHCP server is |
| 10 | Two ways to stop a device broadcasting for an IP? | Give it a static IP by hand, or put a DHCP server on the network |
| 11 | Where is the DHCP Client service and do you install it? | Built into every OS (`services.msc` → DHCP Client); no install needed |
| 12 | Which ports does DHCP use? | Server UDP 67, client UDP 68 |
| 13 | Address a Windows PC gives itself when no DHCP answers? | APIPA: `169.254.x.x` |
| 14 | Besides the IP, what does DHCP give clients? | Subnet mask, default gateway, DNS server(s), domain name (optionally a time server) |
| 15 | What does NTP stand for? | Network Time Protocol |
| 16 | What is a scope? | A range of IP addresses the DHCP server hands out |
| 17 | In 192.168.0.0/24, how many bits are network ID and host ID? | 24 bits network ID, 8 bits host ID |
| 18 | How many usable hosts in a /24, and why? | 254: 256 values minus the network (.0) and broadcast (.255) addresses |
| 19 | What does CIDR stand for? | Classless Inter-Domain Routing (slash notation like /24) |
| 20 | Subnet mask for /24 and for /23? | /24 = 255.255.255.0; /23 = 255.255.254.0 |
| 21 | Why create multiple scopes in a company? | Less broadcast, servers separate from users, one scope per department/VLAN, easier management |
| 22 | Who creates VLANs and who creates the matching DHCP scopes? | The network team creates VLANs on switches; the server team creates a scope for each VLAN's subnet |
| 23 | What is the 80/20 golden rule? | Split one network's addresses: 80% on DHCP Server 01, 20% on Server 02, with no overlap |
| 24 | Is the 80/20 split fixed? | No: 70/30, 60/40 or 50/50 also work |
| 25 | In Windows, how do two servers split one scope? | Create the same scope on both and use exclusions so each gives out only its part |
| 26 | If a DHCP server crashes at 11:30, who is affected? | Only devices that need a new IP after the crash; devices with a lease keep working |
| 27 | What does a router need so DHCP works across subnets? | A DHCP relay agent (IP helper), because broadcasts don't cross routers |
| 28 | Which feature syncs two DHCP servers without a cluster? | DHCP Failover (Windows Server 2012+): Load Balance or Hot Standby |
| 29 | L2 switch vs L3 switch? | L2 switches by MAC address in one network; L3 also routes by IP address |
| 30 | Managed vs unmanaged switch? | Unmanaged = plug and play, no settings; managed = configurable (VLANs, port security, STP) |
| 31 | Three kinds of devices that can be a DHCP server? | A server OS (Windows/Linux), a managed L2/L3 switch, a router |
| 32 | Requirements before installing DHCP? | Static IP, gateway, DNS IP(s), domain name, IP range from the network team, admin access, reboot approval |
| 33 | Info missing from a change task: what do you do? | Email the network team at once (with the change number), attach the email to the task, send a follow-up |
| 34 | Static vs dynamic IP? | Static = set by hand, permanent; dynamic = from DHCP, temporary (leased) |
| 35 | Minimum, default and maximum lease in Windows DHCP? | Min 1 minute; default 8 days; max 999 days 23 hours 59 minutes |
| 36 | Instructor's best practice for lease time? | Match the shift plus a buffer, e.g. 9 hours for an 8-hour shift |
| 37 | When does a client try to renew its lease? | At 50% of the lease time (again at 87.5%) |
| 38 | What are the four DORA steps? | Discover, Offer, Request, Acknowledge |
| 39 | Run command for the DHCP console? | `dhcpmgmt.msc` |
| 40 | Which DHCP protocols does Windows Server 2008+ support? | DHCPv4 and DHCPv6 |
| 41 | What are exclusions? | IPs inside the scope that DHCP must not hand out (gateway, servers, printers) |
| 42 | Activate a scope vs authorize a server? | Activate = the scope starts giving IPs; authorize = allow the DHCP server in Active Directory (domain only) |
| 43 | Client got 192.168.126.x in the VMware lab. Why and fix? | VMware's own DHCP on VMnet1; untick 'Use local DHCP service' in Virtual Network Editor |
| 44 | Commands to give back and get a new IP? | `ipconfig /release`, then `ipconfig /renew` |
| 45 | Command to see DHCP server and lease times? | `ipconfig /all` |
| 46 | What is a reservation and what does it need? | A fixed IP always given to one device; needs the device's MAC address |
| 47 | Scope option numbers for router, DNS and domain name? | 003 Router, 006 DNS Servers, 015 DNS Domain Name |
| 48 | Deny filter vs Allow filter? | Deny = listed MACs get no IP; Allow = only listed MACs get an IP |
| 49 | Default DHCP backup folder? | `C:\Windows\System32\dhcp\backup` |
| 50 | What happens during a DHCP restore? | The DHCP service stops and restarts |
| 51 | What is a superscope? | A group of scopes managed together (used for several subnets on one physical network) |
| 52 | What is a multicast scope and which range? | A scope for multicast apps/devices; Class D 224.0.0.0 – 239.255.255.255 |
| 53 | VMware VMnet0, VMnet1, VMnet8? | Bridged, Host-only, NAT |

## Next class

- The instructor will check the book and decide what's next; there are a few more basic DHCP topics to cover.
- **DHCP failover** will come with the **clustering** chapter; **Active Directory** (sites, Group Policy) is coming later, and DNS/DHCP will be revised then in a domain.
- **Homework:** do the DHCP lab yourself (install, scope with exclusions, test from a client, reservation, filter, backup/restore, superscope), then the two-server test: [Lab: DHCP on your VMware servers](Lab-DHCP-Split-Scope.md).
