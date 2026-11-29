# Wintel Day 05 — Class Notes (11/29/26)

Nov 29, 2026 · @khalid

**Lecture video:** not added yet.

**Language:** English | [Roman Urdu](Wintel-day-05-11-29-26-ur.md)

## Class overview

Day 5 started our first real server role: **DNS (Domain Name System)**. The first half was theory: why DNS matters, how computers found each other before DNS (the hosts file, BIND and WINS), how DNS grew from Windows Server 2000 to today, zones, resource records and top-level domains. The second half was a lab on our three servers: we made Server 2019 the **primary** DNS server, created forward and reverse lookup zones and A/PTR records, tested with `nslookup`, allowed zone transfers, made Server 2022 a **secondary** and Server 2025 a **stub** DNS server, and finished by securing the zone with **DNSSEC**. The class was taught in Urdu/Hindi by Vergank Panchal; these notes are a full English rendering, organized by topic.

**Instructor's framing:** DNS is the **core server**. It is the first server you build in any company and the last one you remove. Every other role depends on it, so put "good in DNS" on your CV.

**In simple words:** DNS is the phone book of a network. People remember **names**; computers talk using **IP addresses**. DNS turns one into the other.

## Teacher's outline (class handout)

The instructor shared a one-page outline (**DNS.txt**) and slides (**Name Resolver.pdf**). This is the outline, cleaned up; each item is explained in the parts below.

- **Updates on old servers:** SP1 → SP2 → "SP2 R2" (Part 4)
- **Name resolvers:** hosts file, BIND (Unix), WINS, then DNS (Parts 2–4)
- **DNS history:** Windows Server 2000 (WINS + DNS) → 2003 → 2008 → 2012 (Part 4)
- **DNS benefits:** open standard*, centralized management, core server, top-level domains (.com, .co.in, .co.us, .edu, .org, .gov, .mil, .net, .ac*) (Parts 6–7)
- **Zones:** FLZ (forward lookup zone) = name → IP; RLZ (reverse lookup zone) = IP → name; conditional forwarders (2008*); DNS security / Trust Points: ZSK, KSK, NSEC (2012*) (Parts 8–10)
  - Name = CN (computer name), DN (domain name), FQDN = CN + DN, e.g. `System01.ASNetworkZone.com`
- **"Sub zones" (zone types):** primary (read/write), secondary (read-only), stub (read-only; NS, SOA, A records; 2003), plus **AD-integrated** from the slides (Part 9)
- **Resource records:** A (IPv4), AAAA (IPv6), PTR, Alias/CNAME, MX, SRV (Part 8)
- **DNS requirements:** server OS, admin access, domain name (any name on a LAN), IP address (Part 11)

\* Items marked with a star are corrected in *Points to double-check*. The outline says "open source"; the slides themselves say **open standard**, which is the right term.

**What is a name resolver?** (from the slides) A system or service that translates human-readable **names** into machine-readable **addresses**, and back: name → IP or IP → name. The slides list three types: **BIND, WINS and DNS** (the hosts file came before all of them).

The slides' agenda also lists **"About DNS Query"**, but that slide wasn't in the PDF and it wasn't taught today. Expect it in a later class.

## Part 1 — Why DNS matters

You need DNS almost everywhere:

- **Opening a website** like google.com: your computer must first find google.com's IP address.
- **Logging in to Active Directory (AD)**: clients find the domain controllers through DNS.
- **Other roles** such as **DHCP** and **WDS** (Windows Deployment Services), and non-Microsoft systems like **VMware ESXi / vCenter** and **Linux servers**, all need working DNS.
- **Cloud:** on AWS the DNS service is called **Route 53**, because DNS works on **port 53**. Google and Microsoft clouds have their own DNS services too.
- **Web hosting:** hosting companies (GoDaddy, Hostinger and others) show you a "name resolver". Behind it is DNS.

**Who is the "DNS admin"?** The person people come to when "my website must go live", or "my application works with an IP but not with a name". When the network goes down, the first question is often "Is DNS OK?" A small mistake by a DNS admin can take the whole company down.

Only **Windows Server** and **Linux** are usually used to *run* DNS servers. Everything else (phones, printers, laptops) just *uses* DNS.

The instructor called DNS the **easiest** role in the course to understand and to build in a lab, and also one of the most interesting.

## Part 2 — Before DNS: the hosts file

The very first "name resolver" was a simple text file called **hosts**. It still exists today on every OS: Windows, Linux, phones, even hypervisors.

### Where is it? (interview question!)

`C:\Windows\System32\drivers\etc\hosts`

Interviewers often ask for this path, and also for the **SAM file** path we saw when creating users (`C:\Windows\System32\config\SAM`). Write both in your notebook and draw a box around them so you can find them fast.

### What's inside

- It's a plain Notepad file. Lines starting with **#** are **comments** (notes for humans; Windows ignores them).
- Each entry is: **IP address**, press **Tab**, **computer name**. For example:

```
192.168.0.12    system02
192.168.0.13    system03
```

### How admins used it (before 2000)

1. You can't save changes straight into the `etc` folder with normal rights, so the instructor **copied** the file to the Desktop, edited it there, and saved it.
2. On each computer, **rename the old file** to `hosts_old` (never delete the old file!) and paste the new one in its place.
3. Repeat on **every** computer in the company: servers and clients.
4. In old days, ISPs also published a big hosts file of all websites. Admins downloaded it (over slow dial-up), merged their own entries, and copied it to all computers about every **15–20 days**. Between offices, files were sent on **floppies** by courier.

### The problem

- **No centralized management.** There was no script to push it; you walked to every PC.
- With 200–250 computers this took about **a week**, and as soon as 5 new computers joined, you started again.

## Part 3 — BIND and WINS: the next step

### BIND (Unix)

- **BIND** (Berkeley Internet Name Domain) runs on **Unix**. Per the slides, it was designed at the **University of California, Berkeley** in the early **1980s**; today's version, **BIND 9**, first came out in **2000**.
- Idea: keep the updated hosts information on **one BIND server**, and give every computer that server's IP. Computers ask BIND instead of each keeping its own file. No more walking to every PC.
- Drawback: you need **Unix administrators**, who were rare and expensive. For 3 shifts (with leave cover) you'd need about 4–5 of them. Unix commands are harder than Linux.

### WINS (Microsoft)

- **WINS** (Windows Internet Name Service) was Microsoft's competitor: a Windows server running the WINS service with the hosts-style file attached. The instructor called that file the "LAN Manager" file (its real name is **LMHOSTS**; see *Points to double-check*). The slides say the same: WINS is Windows-based and resolves name → IP using the **LMHOSTS** file.

### The big problem with both: multiple sites

Companies are drawn as a **triangle** (the organization/domain). Inside it are **sites**: offices in different geographic locations, for example a head office in New Jersey plus branches.

- With WINS or BIND, every site needed its **own server** and its **own admins**.
- The servers at different sites **did not talk to each other**. Each one resolved names only inside its own site.
- To share an update between sites, you physically couriered the file (on floppies that sometimes didn't even work on the other PC).

The instructor said WINS and BIND are not useful for us today, and that DNS replaced them. (Partly true; see *Points to double-check*.)

## Part 4 — DNS arrives: the name and the history

### DNS full form

People say "Domain Naming Service", "Domain Naming Server" or "Domain Naming System". The official name is **Domain Name System**. The instructor's way to use the three words:

- **System:** the method/mechanism that does name resolving for your infrastructure.
- **Server:** the computer on which you installed DNS.
- **Service:** the DNS service running on that server, which you manage from its console.

When explaining DNS officially, say **Domain Name System**.

### DNS in Windows Server versions (as told in class)

| Version | What the instructor said was new |
| --- | --- |
| **Windows Server 2000** | DNS added **next to WINS**. Microsoft took no risk: you could keep using WINS and try DNS on the same server. |
| **2003** | Both WINS and DNS. New zone type: **stub zone**. |
| **2008** | New: **conditional forwarders**. |
| **2012** | New: **DNSSEC** (DNS security). |
| **2012 → 2025** | Only bug/vulnerability fixes. If you can build DNS on 2012, you can build it on 2022 or 2025 the same way. |

(Some of these years are not quite right; see *Points to double-check*.)

### Service packs, R2 and builds

- Old servers (NT, 2000) got **Service Pack 1, 2, 3…** updates.
- From 2003 onward Microsoft also released **R2** ("Release 2") versions, which added new features. (2003 R2, 2008 R2, 2012 R2.)
- Today there are no service packs. We talk about **versions/builds**. Type **`winver`** (Win+R) to see it: the instructor's Windows 11 showed **25H2**; the Server 2019 lab VM showed **1809** (an ISO from about 2018; old, but fine for the lab).

### Why companies stay one version behind ("N-1")

- A brand-new version may have bugs or security holes, and the vendor may take weeks to fix them. The company carries the loss meanwhile.
- **Real story:** the network team upgraded their firewalls. At the same time Apple pushed a phone update. The two weren't compatible: Apple devices couldn't join the company Wi-Fi. Rolling back the firewall didn't help; phones can only roll back within a short window. It took about **15 days** until Apple sent a fix.
- **Lesson:** learn the newest versions in a **test environment**, but don't run them in **production** until they're tested.

### How companies test new things: POC

Before buying a product or deploying a role, companies run a **POC (proof of concept)**: the vendor/OEM installs it and demos it for a week up to about two months, often **free of cost**. If it works smoothly, it moves into production. If not, the company declines and the vendor uninstalls the software (and takes back any hardware).

## Part 5 — DNS and security

- Most attacks on a company (viruses, hackers) target **DNS**. In security courses, "DNS attacks" is usually the **first chapter**.
- **Why:** the DNS server holds the company's whole **inventory**: every server's name and IP. If an attacker gets it, they don't have passwords, but they know exactly what to attack next.
- That's why DNS has received many security updates, and why we'll secure our zone in the lab (DNSSEC, Part 15).

## Part 6 — How DNS is organized

### Small vs large environments

- DNS works for any size: 5, 500 or 500,000 computers on **one site**.
- A **large environment** is measured by the **number of sites** (geographic locations), not the number of devices. 500 devices spread across many cities is "large".
- A company can also have **multiple domains**, for example a group of companies (pharmacy, hotels, travel, IT), each with its own domain.

### Key benefits of DNS (from class)

1. **Open service** (see the correction about "open source" below). On Windows you can't change its source code; Microsoft customized it for you. On Linux (BIND) you get the source and can customize.
2. **Centralized management.** Hire a **DNS admin** at the head office, where the primary DNS server is. Other sites also get DNS servers, but only normal **Windows admins** are needed there to install them; all changes are made centrally.
   - A **DNS admin** works only on core DNS. A **Windows admin** knows a bit of every role (AD, DHCP, VPN, RDP, DNS…). The more roles you master, the more job opportunities you get.
3. **Core server.** You can't deploy any other server or even run a website without DNS.

### Primary and secondary servers

- The **first** DNS server you build is the **primary** (read **and** write). You create all entries there.
- Every other DNS server is a **secondary** (**read-only**). Entries **replicate** (copy) from the primary to the secondaries. It works **one way**: primary → secondary.
- Worried the primary might crash? Put **two** DNS servers in the head office. Add more DNS servers at any site with heavy load. There is **no limit**; add as many as your traffic ("hits") needs.

### Example: Google and Amazon

- Years ago, a query to google.com from Delhi travelled to the **US**, which was slow.
- Now Google has DNS and web servers near you (for example a data center in **Gurgaon**, and DNS servers inside ISPs), so your query is answered quickly.
- Google opens a **country version** (google.co.in in India, google.co.us in the US…), even when the address bar shows google.com.
- **amazon.com** opens the US store (US products, USD prices). **amazon.in** opens the India store (Indian flag, INR prices, cash on delivery or UPI). DNS plus local servers let companies build country-specific businesses.

## Part 7 — Names: flat names, top-level domains and buying a domain

### Flat names vs hierarchy

Old name resolvers only did **name → IP**, and names were **flat** (just "google", with no ".com"). DNS brought a **hierarchy** with **top-level domains (TLDs)**: the last part of a name, like `.com`.

### The original seven TLDs (as taught)

| TLD | Used for |
| --- | --- |
| **.com** | Commercial companies that run a business and earn revenue |
| **.edu** | Education (the instructor's example: an education board's website) |
| **.org** | Organizations |
| **.net** | Network companies |
| **.gov** | Government |
| **.mil** | Military |
| 7th: the instructor said **.ac** (academic, e.g. colleges) | Actually the 7th original is **.int** (international organizations). See *Points to double-check*. |

**Interview tip:** "What is a top-level domain?" is a standard DNS interview question. Mention it yourself while explaining DNS, or the interviewer will ask.

### TLDs today

- Many more now: **.info, .biz, .xyz, .ai** (AI companies), **.io** (startups/developers), **.tech** and so on.
- **Country** domains: `.in` (India), `.us`… and **second-level** ones like **.co.in** = commercial in India.
- Good full lists: **Wikipedia**, or better, **IANA**, run by **ICANN** (the organization behind internet names and numbers). Hosting sites also show available TLDs.

### Buying a domain name

- **Lab/LAN only:** use any name you like (even google.com); it only lives inside your network.
- **Public/internet:** you must **buy** the name from a registrar such as **GoDaddy** or **Hostinger**. Big companies usually buy their domain right after registering the firm.
- Registrar sites tell you if a name is free and suggest alternatives (asnetworkzone.com was taken, so it offered .in, .online, .tech…). A first-year domain can cost very little (for example ₹99), usually ₹200–1,000 a year. You renew every year (or buy 3 or 5 years at once).
- If the name is taken, GoDaddy's **broker** can contact the owner for you (he saw a fee of about **₹17,000**).
- **whois** sites (like who.is) show when a domain was registered and when it expires. asnetworkzone.com: registered **3 March 2013**, expires **3 March 2027**. Owner details are now usually **hidden for privacy**.
- **Domain squatting:** some brokers buy a domain as soon as a company with that name is registered, then sell it to the company for much more. The instructor's story: the jiostar.com domain was held by a student who asked Jio to pay for his education in exchange for it.

## Part 8 — Zones, names and resource records

### Two lookup zones

DNS splits its database into parts. For name resolving there are two main **zones**:

| Zone | Resolves | Memory trick |
| --- | --- | --- |
| **Forward lookup zone** | **Name → IP** | In the console the **name comes first** |
| **Reverse lookup zone** | **IP → name** | In the console the **IP comes first** |

The instructor admitted he mixed these up in interviews as a fresher. Look at the DNS console: whichever comes first in the list is what you start from.

### What "name" means here

- **Computer/host name** (the instructor called it **CN**): e.g. `system01` or `pc01`.
- **Domain name (DN):** e.g. `asnetworkzone.com`.
- **FQDN (Fully Qualified Domain Name)** = host name + domain name: `system01.asnetworkzone.com`.

### Resource records

In the hosts file you typed "IP Tab name". In DNS you create **resource records** instead. "Resource" = something we access again and again (mostly servers); "record" = its entry. You create them in both the forward and reverse zones.

| Record | What it's for |
| --- | --- |
| **A** | Name → **IPv4** address |
| **AAAA** ("quad-A") | Name → **IPv6** address |
| **PTR** (pointer) | IP → name (lives in the reverse zone) |
| **CNAME** (alias) | A second, shorter name (nickname) for a host. The outline lists "Alias" and "CNAME" separately, but they are the **same record** (Windows calls it *Alias (CNAME)*). |
| **MX** | The company's **mail** server |
| **SRV** | **Services**: which server offers a service, and on which port. The slides say "used for chat server" (chat/SIP is one use); in Windows the big one is how computers **find domain controllers**. |
| **NS** (name server) | Which DNS servers serve this zone |
| **SOA** (start of authority) | The zone's main settings: primary server, admin, serial number, timers |

**Why names?** Like your phone contacts: you don't remember numbers, you search a name. If you have four "Sarfraz" contacts, you add the company or place to the name. Same with servers.

**CNAME example:** a person named "Jagdeep Singh" is "Jaggi" to friends and "Jaggu" at home. One person, several names. A long server name can get a short alias the same way.

## Part 9 — Zone types: primary, secondary, stub and conditional forwarders

Forward and reverse lookup zones are the "managers". Inside them you choose a zone **type**:

- **Primary zone:** created on the **first** DNS server. **Read and write.** All records are created here.
- **Secondary zone:** on every additional DNS server. **Read-only** copy, replicated from the primary. The slides give two reasons to have one: **redundancy** (names still resolve if the primary is down) and **load balancing** (queries are shared between servers).
- **Stub zone** (new in 2003): instead of copying all records, it keeps only the records that say **which servers** hold the zone. On a stub you'll see three record types: **NS** (name servers), **SOA** (start of authority) and an **A record** for the DNS server(s). If it can't answer, it sends the query on to the primary. The instructor's reasoning: searching 2 records is faster than searching 1,000, so the stub was made for speed. (The real purpose is a bit different; see *Points to double-check*.)
- **AD-integrated zone** (from the slides): the zone is stored **inside Active Directory** instead of a separate `.dns` file. It gets AD's **security, replication and fault tolerance**, and it's the only kind that allows **secure dynamic updates**. That's why the "Store the zone in Active Directory" option was greyed out in our lab: we have no AD yet.
- You can't skip the primary: secondaries and stubs are read-only and always get their data from a primary.
- Replication over long distances (e.g. primary in Sydney, secondary in India) takes time, so you set a replication schedule. A record added a minute ago may not have reached the secondary yet.

### Parent and child domains

- The **first** domain of a company is the **root / parent** domain, e.g. `a.com`.
- A **child** domain always carries its parent's name, like a surname: child `b` under `a.com` is **`b.a.com`**; child `c` is **`c.a.com`**.
- The instructor's analogies: a baby born in a Pandey family gets the surname Pandey. South Indian names often include the father's and grandfather's names (like the TV hero "Pandit Gangadhar Vidyadhar Mayadhar Omkarnath Shastri" in *Shaktimaan*).
- If you control DNS, you can understand a company's **entire infrastructure**.

### Conditional forwarders

- `a.com`, `b.com` and `c.com` each have their own DNS servers. A query for `a.com` arrives at `c.com`'s DNS server. It shouldn't try to answer it; it **redirects** the query to `a.com`'s DNS server.
- Example: a query arriving at the AS Network Zone DNS for Systems SLA's domain is not refused; it is forwarded to the systemsla.com DNS server.
- A student's analogy: like a bank cheque that must be cashed at its own branch.
- The instructor said this came in **2008**.

## Part 10 — DNSSEC: securing DNS (theory)

- Because DNS holds the full inventory, it was "secured" with **DNSSEC** (DNS Security). In the DNS console it appears as **Trust Points**.
- The instructor's explanation: once you enable DNSSEC on a zone, its resource records become **encrypted**, so a hacker who breaks into the DNS server only gets encrypted records. (DNSSEC actually **signs** records instead of encrypting them; see *Points to double-check*.)
- He described "three layers":
  - **ZSK** — Zone Signing Key
  - **KSK** — Key Signing Key
  - **NSEC** — he said this is Microsoft's own layer, as a safety net if you forget your keys. (Not correct; NSEC/NSEC3 means "Next Secure" and is part of the open standard.)
- **"Thousands of years to crack"?** Vendors claim that, but automated tools work much faster. Don't think "1,000 years = totally safe". DNSSEC just makes an attack take much longer.

## Part 11 — Before you install DNS: requirements

The instructor showed `services.msc` on his Windows 11 PC: there is a **DNS Client** service, but **no DNS Server** service. So you need:

1. **A server OS.** You can't install the DNS Server role on Windows 11. (On Linux you need a Linux server OS.)
2. **Admin access** on that server.
3. **A domain name.** In the lab: anything. For public use: a purchased name. Our lab name: **asnetworkzone.com**.
4. **A static IP address.** We use the same IPs as Day 4.

### Tip: a different admin account

Everyone (hackers included) knows Windows has an **Administrator** account. In companies:

1. Open Computer Management → Local Users and Groups → Users → a user (he used *Vergank*) → **Properties → Member Of → Add → Advanced → Find Now** → choose **Administrators** → OK → Apply.
2. Sign out, sign in as that user, and in Computer Management open **Administrator → Properties** and tick **Account is disabled**.
3. Companies don't promote a person's account; they create a **new admin account** with a naming convention used on all servers. (In class we kept using Administrator.)

## Part 12 — Lab: install the DNS Server role (primary on Server 2019)

### The lab plan

| Server | IP | Preferred DNS | Alternate DNS | DNS role |
| --- | --- | --- | --- | --- |
| Server 2019 (WinSrvAsNZ01) | 192.168.0.**101** | 192.168.0.101 (itself) | – | **Primary** |
| Server 2022 (WinSrvAsNZ02) | 192.168.0.**102** | 192.168.0.102 (itself) | 192.168.0.101 | **Secondary** |
| Server 2025 (WinSrvAsNZ03) | 192.168.0.**103** | 192.168.0.103 (itself) | 192.168.0.101 | **Stub** |

Lab domain/zone: **asnetworkzone.com**. Subnet mask 255.255.255.0 and gateway 192.168.0.1, as on Day 4.

### Steps on Server 2019

1. Check the version with **`winver`** (his showed 1809).
2. **Set DNS to itself:** `ncpa.cpl` → LAN card → Properties → IPv4 → **Preferred DNS server = 192.168.0.101** (yesterday we left it empty or used the gateway; now this server *is* the DNS server) → OK → Close.
3. Check you're logged in as an **admin**.
4. **Start → Server Manager** (wait for it to finish loading).
5. **Add Roles and Features → Next.**
6. **Role-based or feature-based installation → Next.** (The other option is for **Remote Desktop Services**; we'll study it later.)
7. **Select the server.** Check the name is unique with **no special characters**, and that the **IP shows**. If the IP is missing, close and reopen/refresh Server Manager.
8. Tick **DNS Server → Add Features → Next** through Features.
9. Optional: tick **Restart the destination server automatically if required**. DNS doesn't normally need a reboot, but it can if you patched the server and haven't restarted.
10. **Install**, wait, then **Close**.
11. Refresh `services.msc`: a new **DNS Server** service is now listed.

### Open the DNS console

- **Start → Windows Administrative Tools → DNS**, or
- **Win+R → `dnsmgmt.msc`**

Expand the server. You'll see four folders: **Forward Lookup Zones, Reverse Lookup Zones, Trust Points, Conditional Forwarders**. Usual order of setup: forward first, then reverse, then Trust Points (DNSSEC) or Conditional Forwarders if needed.

## Part 13 — Lab: forward and reverse lookup zones

### Forward lookup zone

1. Right-click **Forward Lookup Zones → New Zone… → Next**.
2. **Zone type: Primary zone.** The checkbox **Store the zone in Active Directory** is **greyed out** because there's no AD yet. (We'll discuss AD-integrated zones later.)
3. **Zone name:** the domain you bought; in the lab **asnetworkzone.com** → Next.
4. **Zone file:** *Create a new file with this file name*: `asnetworkzone.com.dns`, saved in **`C:\Windows\System32\dns`**. This file is the zone's database; you can copy it as a **backup**. (If you already have a zone file, choose *Use this existing file* and put the file in that folder first.)
5. **Dynamic Update** (very important):
   - **Allow only secure dynamic updates:** greyed out. It becomes available only when Active Directory exists and the zone is AD-integrated. If this DNS server stays in a workgroup forever, it stays greyed out.
   - **Allow both nonsecure and secure dynamic updates:** the wizard shows a **warning**; it's a security risk. Fine for a LAN lab.
   - **Do not allow dynamic updates:** you control everything yourself.
   - The instructor chose the **second** option for the lab (private DNS, LAN only).
6. **Next → Finish.**

**Private vs public DNS:** our DNS is **private**; it only works inside our LAN. To make it public you'd need a **public IP** on your router (gateway) with **NAT** enabled, plus an **A record for that public IP** at your registrar (GoDaddy/Hostinger), so internet queries are sent to you.

### Reverse lookup zone

1. Right-click **Reverse Lookup Zones → New Zone → Next → Primary zone → Next**.
2. **IPv4 Reverse Lookup Zone → Next.**
3. **Network ID:** `192.168.0` → Next. (Windows names the zone `0.168.192.in-addr.arpa`.)
4. Accept the new zone file name → Next.
5. Dynamic update: second option again → Next → **Finish**.

Now you have two zones and two database files: one forward, one reverse.

## Part 14 — Lab: records, DNS suffix, nslookup and zone transfers

### Create A (host) records

1. Right-click **asnetworkzone.com** (the forward zone) → **New Host (A or AAAA)…** (the same dialog works for IPv4 and IPv6).
2. **Name:** the server's name, e.g. `WinSrvAsNZ01`. **IP address:** `192.168.0.101`.
3. Tick **Create associated pointer (PTR) record**, so the reverse entry is made automatically → **Add Host → OK → Done**.
4. Repeat for `WinSrvAsNZ02` → 192.168.0.102 and `WinSrvAsNZ03` → 192.168.0.103.
5. Refresh the **reverse** zone: the PTR records are there (IP first, then name).

**Real-life tip:** whenever a new server is built (Windows, Linux, database, anything), the **first request goes to the DNS admin** to create its record. When a server is **decommissioned**, the first request is to **delete** its record.

### DNS suffix (for servers that stay in a workgroup)

- **Later, with a domain:** This PC → Properties → Change settings → **Change…** → choose **Domain**, type `asnetworkzone.com`, give credentials.
- **If this server stays in a workgroup:** This PC → Properties → Change settings → **Change… → More…** → **Primary DNS suffix of this computer:** `asnetworkzone.com` → OK → OK → Close → **restart**.

This is called a **DNS suffix entry**. Interviewers may ask "Have you ever done a DNS suffix entry for a server? Why?" Answer: to use domain-style names (FQDNs) for servers that stay in a workgroup.

### Test with nslookup

1. After the restart, close Server Manager and open `dnsmgmt.msc` to check.
2. Press **Win+X** → open **PowerShell (Admin)** or Command Prompt (Admin).
3. Type `nslookup WinSrvAsNZ01` (with only a forward zone you must use names; with a reverse zone you can use names or IPs).
4. Reading the output:
   - **First lines** (Server / Address): **which DNS server** answered.
   - **Next lines** (Name / Address): the **FQDN and IP** you asked about.
5. Try another server's name, and an IP: `nslookup 192.168.0.103`. (The instructor typed 192.**169**… by mistake at first; check your typing!)
6. No error = DNS is working.

### Allow zone transfers (on the primary)

Before a secondary or stub can copy the zone, the primary must allow it:

1. Right-click the zone **asnetworkzone.com → Properties → Zone Transfers** tab.
2. Tick **Allow zone transfers → Only to the following servers → Edit…** → add `192.168.0.102` and `192.168.0.103` → OK. (A red X next to an IP is OK at this point if DNS isn't installed on it yet.)
3. Click **Notify… → The following servers** → add 102 and 103 → OK.
4. **Apply → OK.**
5. Do the **same for the reverse zone.**

Rule from class: every time you add a new DNS server, **list it here first**, then build the secondary/stub. (The instructor tied this to the dynamic-update choice; it's actually separate. See *Points to double-check*.)

## Part 15 — Lab: secondary on 2022, stub on 2025, and DNSSEC

### Secondary DNS on Server 2022

1. Same requirements: server OS ✓, logged in as Administrator ✓.
2. **IP:** 192.168.0.102, **Preferred DNS** 192.168.0.102, **Alternate DNS** 192.168.0.101 (always give the primary's IP as alternate). You can add more DNS servers under **Advanced → DNS → Add**.
3. Server Manager → **Add Roles and Features** → check the server name/IP → **DNS Server** → no extra features → tick automatic restart → **Install**.
4. Open `dnsmgmt.msc`, expand the server → right-click **Forward Lookup Zones → New Zone → Secondary zone**.
5. Zone name: **asnetworkzone.com** (same as the primary).
6. **Master DNS server:** `192.168.0.101`. A **green tick** means it can reach the primary; a **red X** means ping isn't working or a **firewall** is blocking. Next → **Finish**.
7. Do the same for the **reverse zone** (Secondary, network ID 192.168.0, master 192.168.0.101).
8. Click the zones: the **records appear automatically**. You don't create records on a secondary; it's read-only.
9. If they don't appear, **don't panic**: the first replication can take a minute or two. Wait, or restart the server. (You can also right-click the zone → **Transfer from Master**.)

**About the firewall:** if a firewall is required in your company, you'd allow **port 53** for the DNS servers (in a domain, through **Group Policy**, which we'll learn later). For the lab, the instructor said to keep the firewall off. (See *Points to double-check* for the safer way.)

### How to tell primary from secondary

1. **Right-click the zone:** on a **secondary** there's **no option** to create a new record. On the primary there is.
2. **Zone → Properties → General:** **Type** shows *Primary* or *Secondary*.

### Stub DNS on Server 2025

1. IP **192.168.0.103**, preferred DNS 103, alternate **192.168.0.101**.
2. Install the DNS Server role the same way. It was **very slow** in VMware Workstation (see below).
3. New Zone → **Stub zone** → `asnetworkzone.com` → master **192.168.0.101** → Finish. It eventually completed in class.

**Server 2025 on VMware Workstation:** even with ~8.5 GB RAM it is slow and sometimes hangs after a shutdown/restart. It runs fine on **ESXi, Hyper-V or a physical server**, even better than 2022. The instructor compared it to a Haryana Roadways bus: stay well behind it or overtake it, never next to it!

### DNSSEC: sign the zone (on the primary)

You can right-click **Trust Points → Add** a DNS key, but the instructor finds that harder. Best practice from class: sign the zone directly.

1. Right-click the zone **asnetworkzone.com → DNSSEC → Sign the Zone… → Next**.
2. Choose **Customize zone signing parameters** (the other options: use the settings of an existing zone, or use Microsoft's **default settings**) → Next.
3. **Key Signing Key (KSK) → Add…**
   - **Cryptographic algorithm:** e.g. **RSA/SHA-256** or RSA/SHA-512.
   - **Key length (bits):** longer = stronger. Your **security team** tells you what to use.
   - **Key storage provider:** all options are Microsoft's.
   - **Key rollover:** how many days before the key is replaced automatically. Again the security team decides.
   - OK → Next.
4. **Zone Signing Key (ZSK):** same kind of choices; he left the defaults → Next.
5. **Next Secure (NSEC/NSEC3):** no changes → Next → Next → Next → **Finish**.
6. Refresh the console: new DNSSEC records appear next to your normal records. When the zone replicates, the signed records go to the secondaries.
7. **To change something:** right-click the zone → DNSSEC → **Properties** → edit KSK/ZSK. Some values (like key length) can't be edited. Then: **DNSSEC → Unsign the Zone → Next → Finish**, and sign it again with new settings.

## Career and life asides

- **AI and search:** Google gives you links you have to open one by one; **YouTube** recordings show you how to deploy; **AI tools** (Copilot, which comes built into Windows, ChatGPT, Gemini) give pros/cons and steps on one page.
- **Our memory:** with landlines we remembered numbers because we typed them; with smartphones we search names. We save reels and screenshots "for later" and never find them. Phones now come with 128–256 GB, and apps like WhatsApp grew from KBs to 60–80 MB. Windows XP and Server 2003 installed in about 1.5 GB; a phone OS now takes about 20 GB.
- **Interviews:** when the instructor was a fresher he also mixed up forward and reverse zones. Deep practice and lots of labs fixed that.

## Points to double-check (exam vs class)

A few statements in class were simplified or don't match how DNS and Windows actually work. Learn the correct version. These come from my own knowledge, not a fresh lookup, so verify them against Microsoft Learn or the RFCs.

| Said in class | What's actually the case |
| --- | --- |
| DNS was invented/launched in the year 2000 | DNS was designed in **1983** (Paul Mockapetris, RFC 882/883; today's standard is RFC 1034/1035 from 1987). Microsoft shipped a DNS server in **Windows NT 4.0**. **Windows 2000** is when DNS became essential on Windows, because **Active Directory** depends on it. |
| DNS is an open-source service (also in the outline) | DNS is an **open standard** (the teacher's own slides use this term) (anyone can implement it from the RFCs). **BIND** is open-source software. **Microsoft's DNS Server is not open source.** |
| BIND = "Berkeley Internet Naming Domain"; BIND and WINS aren't useful today | **BIND = Berkeley Internet Name Domain.** BIND *is* a DNS server, and it is still the **most widely used DNS server software** on Linux/Unix today. **WINS** is legacy: it resolves old NetBIOS names and is rarely needed now. |
| WINS used a hosts file called the "LN host" / "LAN manager" file | The file is **LMHOSTS** (LAN Manager hosts), for NetBIOS names. WINS itself is a **dynamic** database: computers register their own names automatically. |
| TLDs were introduced in 2007; the 7th original TLD is ".ecc"/".ac" | The first TLDs came in **1985**. The seven originals are **.com, .org, .net, .edu, .gov, .mil, .int**. **.ac** is used *under* country codes (ac.in, ac.uk) for academic institutions (and .ac alone is Ascension Island's country code). |
| NGOs use .gov; .net is for "networking sites" | Non-profits/NGOs traditionally use **.org**. .gov is for government only. **.net** was meant for network providers but is now open to anyone. |
| .ai and .io are categories for AI and startups | They are **country-code TLDs** (.ai = Anguilla, .io = British Indian Ocean Territory) that tech companies like to use. |
| ICANN is the parent of "INIA" and manages IPv6 | It's **IANA**, a function run by **ICANN**. IANA manages the **root zone** (all TLDs) and gives **IPv4 and IPv6** blocks to five regional registries (India's is **APNIC**). |
| A record for IPv6 is "four-time A" | The IPv6 record is **AAAA**, read "quad-A". |
| CN = computer name | In DNS the first part of an FQDN is the **host name**. ("CN" in Active Directory means *Common Name*.) FQDN = host name + domain name is correct. |
| The SOA record stores all the 1,000 records of the zone | **SOA (Start of Authority)** holds the zone's **settings**: primary server, admin email, **serial number** and refresh/retry/expire timers. The records themselves are separate entries in the zone file. |
| Stub zone exists to resolve queries faster by keeping only 2 records | A stub zone keeps only **SOA, NS and glue A records** so a DNS server always knows **which servers are authoritative** for another zone (often a child domain or a partner company), even when those servers change. It's about **knowing where to ask**, not about searching fewer records. |
| Primary/secondary/stub are "sub zones" | They are **zone types**. A *subdomain* or *child zone* (b.a.com) is a different idea. |
| Conditional forwarders came in Windows Server 2008 | Conditional forwarders (and stub zones) both arrived in **Windows Server 2003**. |
| DNSSEC came in 2012 and **encrypts** records | DNSSEC **digitally signs** records (RRSIG records) so clients can check they're **genuine and unchanged**. It does **not** encrypt or hide them; anyone can still read them. Windows Server **2008 R2** had first DNSSEC support; **2012** added online signing and the Sign the Zone wizard. (Encrypting DNS traffic is a different thing: DNS over HTTPS/TLS.) |
| Three encryption layers: ZSK, KSK and NSEC, where NSEC is Microsoft's own ("Max Secure") | **KSK** signs the zone's keys (DNSKEY records). **ZSK** signs the zone's records. **NSEC/NSEC3** ("Next Secure") records prove that a name **does not exist**. All three are part of the open DNSSEC standard (RFC 4033–4035, 5155), not Microsoft-only. |
| Microsoft can decrypt your zone if you forget the password | There is nothing to decrypt and no password. The private keys live in a **key storage provider**. If keys are lost, you **unsign and re-sign** the zone. |
| Trust Points = DNSSEC | The **Trust Points** folder holds **trust anchors**: public keys of signed zones your server trusts when validating answers. It's related to DNSSEC, but signing your own zone is done with *Sign the Zone*. |
| Dynamic update option 3 = "I'll define a list of servers that get updates"; a hacker could build a secondary because of option 2 | **Dynamic updates** let computers **register their own A/PTR records** automatically. Option 3 just means you create every record by hand. Copying the whole zone to another server is a **zone transfer**, controlled on the **Zone Transfers** tab, not by the dynamic-update choice. |
| The Zone Transfers setting is only needed if you chose option 3 | Zone-transfer permission is **separate** from dynamic updates. Always set **Only to the following servers** (your secondaries/stubs) so strangers can't download your whole zone. |
| Best practice: keep the firewall disabled for DNS | Fine for a quick lab, but not best practice. Installing the DNS role **adds the firewall rules automatically**. Between DNS servers allow **UDP and TCP port 53** (zone transfers use **TCP 53**). |
| You can't edit the hosts file in place; copy it out first | You can edit it in place if you open **Notepad as Administrator**. The copy-and-rename method also works, and keeping a backup (`hosts_old`) is good practice. |
| Service Pack 2 R2 / R2 came after a service pack | **R2** is a separate release with new features (2003 R2, 2008 R2, 2012 R2), not part of a service pack. NT 4.0 had SP1–SP6 and Windows 2000 SP1–SP4. Today Windows uses monthly **cumulative updates**. |
| Google came in 2004; Hotmail was built in Kolkata | **Google** was founded in **1998** (2004 was its IPO and Gmail). **Hotmail** launched in **1996** in the **USA**, co-founded by **Sabeer Bhatia** (born in India) and Jack Smith; Microsoft bought it in 1997. |

| SRV record is "used for chat server" (slides) | SRV records locate **any** service (server name + port). Chat/VoIP (SIP, XMPP) is one use; in Windows, **Active Directory** relies on SRV records so clients can find domain controllers. |
| "Alias record" and "CNAME" are two different records (outline/slides) | They're the **same record**: CNAME = canonical name = alias. |
| DNS "supports all types of OS" (slides) | Correct: DNS is an open standard, so Windows, Linux, macOS, phones and network devices all use it. |

**Extra detail:** the DNS port is **53** (UDP for normal queries, TCP for zone transfers and large replies). Calling the AWS service "Route 53" because of this port is correct.

## Summary

Day 5 was the start of DNS, the core server of every network.

- **Why DNS:** needed for websites, AD logins, other roles, VMware/Linux and cloud (AWS Route 53, port 53). The DNS admin is the first person asked when things break.
- **Before DNS:** the **hosts file** (`C:\Windows\System32\drivers\etc\hosts`, "IP Tab name", # = comment) had to be updated by hand on every PC. **BIND** (Unix) and **WINS** (Windows) centralized it per site but didn't talk across sites.
- **DNS:** **Domain Name System**. System = method, server = the machine, service = what runs on it. Companies run version N-1 and test new things in a POC/test environment first.
- **Organization:** size = number of **sites**. **Primary** = read/write, **secondary** = read-only, replication one way. Add as many DNS servers as you need.
- **Names:** TLDs (.com, .org, .net, .edu, .gov, .mil, .int; plus .in, .co.in, .ai, .io…). Buy public domains from registrars; check owners with whois.
- **Zones & records:** forward = name → IP, reverse = IP → name. FQDN = host + domain. A, AAAA, PTR, CNAME (= alias), MX, SRV, NS, SOA. AD-integrated zones store DNS inside Active Directory.
- **Zone types:** primary, secondary, **stub** (SOA + NS + A), and **conditional forwarders** (send queries for another domain to its own DNS). Child domains carry the parent's name (b.a.com).
- **Lab:** requirements = server OS, admin, domain name, static IP. Add Roles and Features → DNS Server. `dnsmgmt.msc`. Forward + reverse primary zones for **asnetworkzone.com**, A records with PTR ticked, DNS suffix for workgroup servers, `nslookup` to test, **Zone Transfers + Notify** to 102 and 103, **secondary** on 2022, **stub** on 2025.
- **DNSSEC:** DNSSEC → Sign the Zone → KSK + ZSK + NSEC3. It **signs** records (doesn't encrypt). Unsign to change settings.

## Flashcards

Cover the Answer column and test yourself. Answers use the exam-correct values.

| # | Question | Answer |
| --- | --- | --- |
| 1 | What does DNS stand for? | Domain Name System |
| 2 | Which port does DNS use? | Port 53 (UDP for normal queries, TCP for zone transfers) |
| 3 | Why is AWS's DNS service called Route 53? | Because DNS works on port 53 |
| 4 | Where is the hosts file on Windows? | `C:\Windows\System32\drivers\etc\hosts` |
| 5 | What does # mean at the start of a hosts file line? | It's a comment; Windows ignores that line |
| 6 | What is the format of a hosts file entry? | IP address, Tab (or space), name, e.g. `192.168.0.12  system02` |
| 7 | Biggest problem with the hosts file? | No centralized management; every computer must be updated by hand |
| 8 | What does BIND stand for and where does it run? | Berkeley Internet Name Domain; Unix/Linux |
| 9 | What does WINS stand for? | Windows Internet Name Service (old NetBIOS name resolver) |
| 10 | Why were WINS/BIND hard for multi-site companies? | Each site needed its own server and admins, and the servers didn't talk to each other |
| 11 | DNS system vs server vs service? | System = the naming method; server = the computer running it; service = what runs on that server |
| 12 | What does a forward lookup zone resolve? | Name → IP |
| 13 | What does a reverse lookup zone resolve? | IP → name |
| 14 | What is an FQDN? | Host name + domain name, e.g. `winsrvasnz01.asnetworkzone.com` |
| 15 | Which record maps a name to an IPv4 address? | A record |
| 16 | Which record maps a name to an IPv6 address? | AAAA ("quad-A") record |
| 17 | Which record maps an IP to a name? | PTR (pointer) record, in the reverse lookup zone |
| 18 | Which record gives a host a second name (alias)? | CNAME record |
| 19 | Which record points to the mail server? | MX record |
| 20 | Which record advertises services (e.g. how clients find domain controllers)? | SRV record |
| 21 | Primary zone vs secondary zone? | Primary = read/write master copy; secondary = read-only copy replicated from the primary |
| 22 | Which records does a stub zone hold? | Only SOA, NS and the A (glue) records of the zone's DNS servers |
| 23 | What is a conditional forwarder? | A rule: "queries for domain X go to DNS server Y" |
| 24 | Name the seven original TLDs | .com .org .net .edu .gov .mil .int |
| 25 | Child domain "b" under a.com is called? | b.a.com |
| 26 | Run command to open DNS Manager? | `dnsmgmt.msc` |
| 27 | Four folders under the server in DNS Manager? | Forward Lookup Zones, Reverse Lookup Zones, Trust Points, Conditional Forwarders |
| 28 | Where is the zone file saved? | `C:\Windows\System32\dns\` (e.g. asnetworkzone.com.dns) |
| 29 | Why is "Allow only secure dynamic updates" greyed out in our lab? | It needs an Active Directory-integrated zone; we have no AD yet |
| 30 | Reverse zone name for the 192.168.0.x network? | 0.168.192.in-addr.arpa |
| 31 | Which checkbox makes the PTR record for you? | "Create associated pointer (PTR) record" in New Host |
| 32 | Command to test DNS name resolution? | `nslookup WinSrvAsNZ01` or `nslookup 192.168.0.103` |
| 33 | In nslookup output, what do the first lines show? | Which DNS server answered (Server / Address) |
| 34 | What must you set on the primary before a secondary or stub can copy the zone? | Zone Transfers tab: Only to the following servers (and Notify) with their IPs |
| 35 | Two ways to tell a secondary zone? | No "New Host" option on right-click; Properties → General shows Type: Secondary |
| 36 | Where do you set the primary DNS suffix, and why? | System Properties → Computer Name → Change → More…; for servers that stay in a workgroup |
| 37 | What does DNSSEC do? | Digitally signs records so clients can check they're genuine; it doesn't encrypt them |
| 38 | KSK vs ZSK? | KSK signs the zone's keys (DNSKEY); ZSK signs the zone's records |
| 39 | Which port must be open between DNS servers? | TCP and UDP 53 (zone transfers use TCP 53) |
| 40 | Four things you need before installing DNS? | A server OS, admin access, a domain name and a static IP address |
| 41 | What is a name resolver? | A system/service that turns names into IP addresses (and IPs into names); taught types: BIND, WINS, DNS |
| 42 | What is an AD-integrated zone? | A DNS zone stored inside Active Directory instead of a .dns file; gets AD security, replication and fault tolerance, and allows secure dynamic updates |
| 43 | Two reasons to have a secondary zone? | Redundancy (works if the primary is down) and load balancing |
| 44 | Where and when was BIND made? | University of California, Berkeley, early 1980s; current version BIND 9 (since 2000) |

## Next class

- **DHCP** (Dynamic Host Configuration Protocol), the network's **second** server. The instructor will upload the **DHCP slides** by about **Tuesday**. There's no updated DHCP video on his channel yet, so use the slides.
- **DNS queries** (on the Name Resolver slides' agenda) haven't been covered yet; watch for them in a later class.
- **Homework:** build the DNS lab yourself: primary on 2019 (forward + reverse zones, A/PTR records, DNS suffix, nslookup, zone transfers), secondary on 2022, stub on 2025, and try signing and unsigning the zone with DNSSEC.
