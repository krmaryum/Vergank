# Wintel Interview Questions (from Vergank Panchal's lectures)

**Language:** English | [Roman Urdu](../Roman-Urdu/Interview-Questions-ur.md)

These are only the questions the teacher himself said are asked in interviews. Nothing here is made up. Each answer is short so you can say it out loud in an interview.

How to use this file:
1. Read the question and try to answer it yourself first.
2. Then read the answer.
3. Where you see ⚠️, the teacher's words were a little different from the official answer. Learn the official one, but know what the teacher said too.

---

## Day 05: DNS (Domain Name System)

### 1. What is the full form of DNS?
**Answer:** DNS stands for **Domain Name System**.

⚠️ The teacher said "Domain Naming System". The official name is **Domain Name System**. He also said people sometimes say "Domain Name Server" or "Domain Name Services". The teacher's tip: when you explain DNS, say **System**.

*He called this "the first general question" about DNS at entry level.*

### 2. Where is the hosts file? (What is its default path?)
**Answer:** `C:\Windows\System32\drivers\etc\hosts`

The hosts file is the old way of matching computer names to IP addresses, written by hand on every computer. DNS replaced it.

*Teacher: "Trust me, you will be asked where the hosts file path is by default." He said to write it in your notebook and draw a box around it.*

### 3. Where is the SAM file? (What is its path?)
**Answer:** `C:\Windows\System32\config\SAM`

SAM (Security Account Manager) is the file where Windows keeps local user accounts and their passwords (stored in a protected, hashed form).

*Teacher: "The SAM file and the hosts file, their paths are often asked." He showed the SAM file on Day 04 when we created users.*

### 4. What is a Top-Level Domain (TLD)?
**Answer:** A Top-Level Domain is the **last part** of a domain name, the part after the last dot. Examples: `.com`, `.org`, `.net`, `.edu`, `.gov`. Country ones like `.in`, `.us`, `.pk` are also top-level domains.

When DNS started, there were **7** top-level domains. Today there are many more (like `.ai`, `.xyz`, `.info`).

*Teacher: "Whenever you give a DNS interview, they ask: what is a top-level domain? If you don't mention it yourself, the interviewer will ask it for sure."*

### 5. What is the difference between a Forward Lookup Zone and a Reverse Lookup Zone?
**Answer:**
- **Forward lookup zone:** turns a **name into an IP address** (name → IP).
- **Reverse lookup zone:** turns an **IP address into a name** (IP → name). It uses PTR (pointer) records.

**Memory trick from the teacher:** look at the DNS console. In the forward zone the **name comes first**, then the IP. In the reverse zone the **IP comes first**, then the name.

*The teacher said that as a fresher he mixed these two up in interviews, so learn this well.*

### 6. Have you ever done a DNS suffix entry for a server? Why do we do it?
**Answer:** Yes. We do a DNS suffix entry when a server stays in a **workgroup** (not joined to a domain) but we still want it to use the domain name, for example `server02.asnetworkzone.com`.

**Steps:** This PC → Properties → Change settings → **Change** → **More...** → type the domain name in "Primary DNS suffix" (for example `asnetworkzone.com`) → OK → OK → **restart** the server.

*Teacher: "Many times the interviewer asks: have you done any DNS suffix entry for any server? Or why do we do it?"*

---

## Day 06: DHCP (Dynamic Host Configuration Protocol)

### 7. What is the DHCP version in Windows Server 2025?
**Teacher's answer:** From Windows Server 2008 to 2025, it is "DHCP version 6 (6.0)". Before 2008 the DHCP console had only IPv4. From 2008, it supports both IPv4 and IPv6.

⚠️ **Better answer to say:** There is no product called "DHCP 6.0". From Windows Server 2008 onward, the DHCP Server role supports **two protocols: DHCPv4 (for IPv4) and DHCPv6 (for IPv6)**. That is why you see both IPv4 and IPv6 in the DHCP console.

*Teacher: "A very common question, mostly asked to freshers. Don't panic."*

### 8. What is a scope?
**Answer:** A scope is a **range of IP addresses** that the DHCP server can give out to computers on one network, with settings like subnet mask, gateway, DNS server and lease time.

*The teacher said interviews can ask the three together: "First, what is a scope? Second, what is a superscope? Third, what is a multicast scope?"*

### 9. What is a superscope?
**Answer:** A superscope is a **collection (group) of scopes**. When you have more than one IP range, you put them together in one group. This makes them easier to manage and find.

How to make it: right-click **IPv4** → **New Superscope** → give a name → hold **Ctrl** and click at least two scopes → Next → Finish.

*Extra (good to add):* the real technical use is when **two or more subnets run on the same physical network**, so one DHCP server can give addresses from both ranges.

*Teacher: "Many times in interviews they ask: what is a superscope?"*

### 10. What is a multicast scope?
**Answer:** A multicast scope gives out **Class D (multicast) IP addresses**, from `224.0.0.0` to `239.255.255.255`. It is used only when the company has devices or applications that use **multicasting** (one sender, many receivers at once). It is rarely used in companies.

---

## Said in class but not called an interview question

These came up in the lecture and are useful, but the teacher did **not** say they are interview questions:

- **DHCP ports (Day 06):** the DHCP **server** works on **UDP port 67**. The **client** (the computer that receives the IP) works on **UDP port 68**.

---

## Sources (what was checked)

| Day | File checked | Interview questions found |
|---|---|---|
| Day 04 (Users, groups, disks, NTFS) | uploaded transcript (Urdu script) | None |
| Day 05 (DNS) | uploaded transcript (Urdu script) | Questions 1 to 6 |
| Day 06 (DHCP) | `vergank-wintel-quizzes/Wintel/Day-06-.../Wintel-day-06.txt` | Questions 7 to 10 |
| VM clone/copy | `Tools/01-VMs-Clone-Copy/transcript/` | None |

Day 03 has no transcript in the project files, so it is not covered here. When you upload a new day's transcript, its questions can be added below the last day.
