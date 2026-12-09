# Lab: Apne teen servers ko static IP dein (aur unhein aapas mein baat karwayein)

**Zabaan (Language):** [English](../English/Lab-Static-IP-Three-Servers.md) | Roman Urdu

[← Saari labs](../../README.md) · Lab 02

## 🗺 Naqsha (poori lab ek page par)

![Lab 02 roadmap poster](../Lab-02-Roadmap-Poster-ur.png)

_Yeh bhi dekhein: [sab labs ka bara naqsha](../../Roman-Urdu/Labs-Big-Map-ur.png)._

> **Note:** Button aur menu ke naam English mein hi likhe gaye hain, kyun ke screen par aap ko English mein hi nazar aayenge.

Is lab mein aap apne har Windows Server VM (2019, 2022 aur 2025) ko apna **fixed (static) IP address** denge, teenon ko ek hi private VMware network par rakhenge, aur `ping` se sabit karenge ke woh aapas mein baat kar sakte hain. Yeh DHCP lab ([Lab-DHCP-Split-Scope-ur](../../../Day-06-DHCP-Installation-and-Configuration/Class-notes/Roman-Urdu/Lab-DHCP-Split-Scope-ur.md)) ki buniyaad hai, is liye pehle yeh karein. Aaram se karein; har step batata hai ke aap ko kya nazar aana chahiye.

> **Yeh lab 6 Dec 2026 ko asal mein ki gayi.** Neeche har screenshot meri apni lab ka hai, un do ghaltiyon samet jo main ne kin aur unhein kaise theek kiya. 🔧 **Asal ghalti** wale boxes dekhein.

## Server ko static IP kyun chahiye

IP address ko **ghar ka pata** samjhein. Aap ka laptop har kuch din baad ghar badal le to kisi ko farq nahi padta. Lekin **server** ek dukaan ki tarah hai: log (doosre computers) usay roz usi pate par dhoondte hain. Agar DNS ya DHCP server ka pata badal jaye to koi usay dhoond nahi payega.

- **Dynamic IP (DHCP):** ek DHCP server (ghar mein aap ka router) address deta hai. Yeh badal sakta hai.
- **Static IP:** aap address haath se likhte hain. Yeh kabhi nahi badalta. **Servers static IP use karte hain.**

## Aap kya banayenge

| VM | IP address | Subnet mask | Default gateway | Preferred DNS |
| --- | --- | --- | --- | --- |
| Windows Server 2019 | `192.168.0.101` | `255.255.255.0` | `192.168.0.1` | `192.168.0.1` |
| Windows Server 2022 | `192.168.0.102` | `255.255.255.0` | `192.168.0.1` | `192.168.0.1` |
| Windows Server 2025 | `192.168.0.103` | `255.255.255.0` | `192.168.0.1` | `192.168.0.1` |

Teenon network **`192.168.0.0/24`** par hain (`/24` mask `255.255.255.0` likhne ka chhota tareeqa hai).

### 192.168.0.0/24 hi kyun?

1. **Yeh private address range hai.** Kuch IP ranges private networks (ghar, office, lab) ke liye reserve hain. Koi bhi inhein apne network ke andar muft use kar sakta hai, aur yeh public internet par kabhi use nahi hotin. Yeh teen hain (**RFC 1918** naam ke standard se):

   | Private range | Chhota naam | Aam istemal |
   | --- | --- | --- |
   | `10.0.0.0` – `10.255.255.255` | `10.0.0.0/8` | Bari companies (aur mera ghar ka router: `10.0.0.x`) |
   | `172.16.0.0` – `172.31.255.255` | `172.16.0.0/12` | Darmiyane networks |
   | `192.168.0.0` – `192.168.255.255` | `192.168.0.0/16` | Ghar, chhote office, labs |

2. **`/24` parhne mein sab se aasaan size hai.** `/24` = mask `255.255.255.0`: pehle teen number (`192.168.0`) network hain, aakhri number computer. Is se **254 istemal ke qaabil addresses** milte hain (`.1` se `.254`). `.0` network ka apna naam (network address) hai aur `.255` "sab ke liye" address (broadcast) hai, is liye yeh do kisi computer ko nahi de sakte. Lab ke liye 254 kaafi hain.
3. **Yeh mere ghar ke network se nahi takrata.** Mera ghar ka router `10.0.0.x` use karta hai. Agar lab bhi wahi range use karti to do devices ka same IP ho sakta tha. Alag range lab ko alag rakhti hai.
4. **Gateway ke liye `.1` aur servers ke liye `.101–.103` kyun?** Aadat (convention) ke mutabiq router ko aam taur par pehla address `.1` milta hai. Servers ko `.101`, `.102`, `.103` diye taa ke yaad rakhna aasaan ho aur agli lab ke **DHCP scope** ke liye kaafi khaali addresses bachein.

### Chaar boxes, aasaan alfaaz mein

| Box | Matlab | Ghar wali misaal |
| --- | --- | --- |
| **IP address** | Is computer ka apna pata. Har computer par **alag** hona chahiye. | 0-Street par ghar number 101 |
| **Subnet mask** | Batata hai IP ka kaun sa hissa "gali" (network) hai aur kaun sa "ghar number" (host). `255.255.255.0` ka matlab: pehle teen number `192.168.0` gali hain. | Aap kis gali mein rehte hain |
| **Default gateway** | Router: **doosre** networks (jaise internet) tak jaane ka darwaza. | Mohalle ka main gate |
| **DNS server** | Naam (jaise `google.com`) ko IP address mein badalta hai. | Phone book |

> **Is lab ke baare mein zaroori baat:** `192.168.0.1` par **koi asli router nahi** hai. Hum usay likhte hain kyun ke Windows ko gateway pasand hai, aur DHCP lab isay "farzi" gateway ke taur par use karti hai. Is liye in servers par **internet nahi** hoga. Koi masla nahi: hamein sirf yeh chahiye ke woh **aapas mein** baat karein. Baad mein jab Server 2019 par DNS chalega (Day 05), aap DNS box ko `192.168.0.101` kar sakte hain.

### Teen sunehri usool

1. **Har IP alag, har mask same.** Pehle teen number (`192.168.0`) teenon servers par same hain; sirf aakhri number badalta hai (`101`, `102`, `103`).
2. **Teenon VMs ek hi VMware network par hon.** Is lab mein: **Host-only**.
3. **Firewall ON rahe, sirf ek rule ke saath jo ping allow kare.** Windows default mein ping ke jawab block karta hai.

## Shuru karne se pehle (5 minute)

1. Har VM ka **snapshot** lein: VMware → VM par right-click → **Snapshot → Take Snapshot** → naam `before-static-IP`. Kuch toot jaye to wapas ja sakte hain.
2. Har server par **Command Prompt** kholein aur `ipconfig /all` chalayein. Jo nazar aaye likh lein. Yeh "pehle" wali tasveer hai.

Yeh Server 2022 ki tabdeeli se **pehle** ki tasveer hai. **DHCP Enabled: Yes** aur IP **10.0.0.209** dekhein: is ne yeh address ghar ke router (DHCP Server `10.0.0.1`) se khud-ba-khud liya. Matlab VM **Bridged** networking par tha, aap ke ghar ka network share kar raha tha.

![Pehle: Server 2022 ghar ke router se 10.0.0.209 khud le raha hai](../screenshots/01-before-dhcp-address-10-0-0-209.png)

## Step 1 — Teenon VMs ko Host-only par karein (host PC par)

**Bridged ki jagah Host-only kyun?**

| VMware network | Kya hai | Is lab ke liye theek? |
| --- | --- | --- |
| **Bridged** (VMnet0) | VM aap ke **ghar** ke network par ek aur laptop ki tarah hota hai. | Nahi. Lab ka DHCP server ghar walon ke phones ko address de sakta hai aur ghar ke router se lad sakta hai. |
| **Host-only** (VMnet1) | Private network: sirf VMs (aur aap ka PC) is par hain. Internet nahi. | **Haan.** Mehfooz aur private. DHCP lab bhi yahi use karti hai. |
| **NAT** (VMnet8) | VMs aap ke PC ka internet share karte hain, VMware address deta hai. | Is lab ke liye nahi. |

**Har** VM (2019, 2022, 2025) ke liye:

1. VMware → VM select karein → **Edit virtual machine settings** (ya VM → **Settings**).
2. **Network Adapter** par click karein. List mein abhi **Bridged (Automatic)** likha hai.
3. Daayen taraf **Host-only: A private network shared with the host** chunein → **OK**.

![Server 2019: Network Adapter Bridged se Host-only kiya](../screenshots/05-2019-vmware-network-host-only.png)

**Aap ko yeh nazar aana chahiye:** VM ki **Devices** list mein **Network Adapter: Host-only**.

![Server 2019 devices list mein Host-only](../screenshots/06-2019-summary-host-only.png)

Server 2022 aur Server 2025 par bhi yahi karein:

![Server 2022: Host-only chunna](../screenshots/07-2022-vmware-network-host-only.png)

![Server 2022 devices list mein Host-only](../screenshots/08-2022-summary-host-only.png)

![Server 2025 devices list mein Host-only](../screenshots/09-2025-summary-host-only.png)

> **Tip: kya Library mein ek hi VM do baar nazar aa raha hai?** Meri lab mein **WinSRV-2019** do baar tha. Settings badalne se pehle neeche **Virtual Machine Details → Configuration file** dekhein (jaise `D:\VMs\WinSRV-2019\WinSRV-2019.vmx`) taa ke yaqeen ho ke aap wohi VM edit kar rahe hain jo aap chalate hain. Duplicate hatane ke liye us par right-click → **Remove** (yeh sirf list se hatata hai; koi file delete nahi hoti).

## Step 2 — Server 2019 par IPv4 settings kholein

1. `Win + R` dabayein, **`ncpa.cpl`** likhein, Enter dabayein. (Is se **Network Connections** seedha khul jata hai.)
   *Lamba raasta:* Control Panel → Network and Internet → Network and Sharing Center → **Change adapter settings**.
2. **Ethernet0** par right-click → **Properties**.
3. **Internet Protocol Version 4 (TCP/IPv4)** par click karein (isay untick na karein!) → **Properties**.

![Ethernet0 Properties: Internet Protocol Version 4 select karein](../screenshots/10-ethernet0-properties-ipv4.png)

## Step 3 — Static IP likhein

1. **Use the following IP address** chunein aur likhein:
   - IP address: `192.168.0.101`
   - Subnet mask: `255.255.255.0` (box par click karne se Windows khud bhar deta hai; check kar lein)
   - Default gateway: `192.168.0.1`
2. **Use the following DNS server addresses** chunein:
   - Preferred DNS server: `192.168.0.1`
   - Alternate DNS server: khaali chhor dein
3. **OK** dabayein, phir **Close**.

Yeh meri lab ka Server 2019 hai:

![Server 2019 IPv4 properties, 192.168.0.101 ke saath](../screenshots/02-ipv4-properties-static-101.png)

> **OK dabane se pehle har number check karein.** Bohat aam ghalti hai **192**.168 ki jagah **198**.168 likhna. Aisa ho to Windows yeh warning dikhata hai:
>
> ![Warning: default gateway same network segment par nahi hai](../screenshots/03-typo-198-gateway-warning.png)
>
> *"The default gateway is not on the same network segment (subnet)…"* ka matlab: aap ka IP kehta hai aap gali `198.168.0` mein rehte hain, lekin gateway gali `192.168.0` mein hai. Dono match nahi karte. **Hamesha No dabayein**, number theek karein, aur dobara OK dabayein.

Agar Windows poochhe **"Do you want to allow your PC to be discoverable by other PCs and devices on this network?"** to **Yes** dabayein (yeh aap ki private lab hai).

## Step 4 — Server 2019 par check karein ke kaam hua

**Tareeqa 1 (tasveer):** Network Connections mein **Ethernet0** par double-click → **Details…**

![Tabdeeli ke baad Details: DHCP Enabled No, IPv4 192.168.0.101](../screenshots/04-details-after-static-101.png)

**Aap ko yeh nazar aana chahiye:**

- **DHCP Enabled: No** (ab aap ne haath se likha hai)
- **IPv4 Address: 192.168.0.101**
- Subnet Mask `255.255.255.0`, Default Gateway `192.168.0.1`, DNS Server `192.168.0.1`

**Tareeqa 2 (command):** Command Prompt kholein aur chalayein:

```cmd
ipconfig /all
```

**Ethernet adapter Ethernet0** ke neeche yahi values dekhein.

> **"Unidentified network" aur network icon par peela ⚠?** Is lab mein yeh **normal** hai. Windows gateway aur internet tak pahunchne ki koshish karta hai, kuch nahi milta (`192.168.0.1` par asli router nahi), is liye "Unidentified network" aur "No internet" kehta hai. Aap ke servers phir bhi aapas mein baat kar sakte hain.
>
> ![Ethernet0 par Unidentified network: is lab mein normal](../screenshots/14-unidentified-network.png)

## Step 5 — Server 2022 aur Server 2025 par bhi yahi karein

Baaqi do servers par **Steps 2–4** dohrayein. **Sirf IP address badalta hai**:

| Server | IP address | Baaqi sab |
| --- | --- | --- |
| 2022 | `192.168.0.102` | same mask, gateway aur DNS |
| 2025 | `192.168.0.103` | same mask, gateway aur DNS |

> 🔧 **Asal ghalti (Server 2022): teesra number 0 ki jagah 1 tha.**
>
> Main ne 192.168.0.102 ki jagah **192.168.1.102** likh diya:
>
> ![Ghalti: IP 192.168.1.102 likha](../screenshots/11-2022-mistake-192-168-1-102.png)
>
> Windows ne warning di ke gateway same network par nahi hai:
>
> ![192.168.1.102 ke liye gateway warning](../screenshots/12-2022-mistake-gateway-warning.png)
>
> Main ne **Yes** daba diya, is liye Windows ne **ghalat address save kar liya**. Details window mein yahi nazar aaya:
>
> ![Details mein ghalat IP 192.168.1.102](../screenshots/13-2022-mistake-details-1-102.png)
>
> **Ghalat kyun hai:** mask `255.255.255.0` ke saath `192.168.1.x` aur `192.168.0.x` **alag galiyan** hain. Server 2022 baaqi do servers tak nahi pahunch saka.
>
> **Hal:** IPv4 properties dobara kholein, **1** ko **0** karein, aur OK dabayein:
>
> ![Theek kiya: 192.168.0.102](../screenshots/15-2022-fixed-ipv4-0-102.png)
>
> **Sabaq:** yeh warning aap ki dost hai. Nazar aaye to **No** dabayein aur number check karein.

**Server 2022, sahi nateeja:** DHCP Enabled **No**, IPv4 Address **192.168.0.102**.

![Server 2022 details: 192.168.0.102](../screenshots/16-2022-details-0-102.png)

**Server 2025:**

![Server 2025 IPv4 properties: 192.168.0.103](../screenshots/17-2025-ipv4-103.png)

![Server 2025 details: 192.168.0.103](../screenshots/18-2025-details-103.png)

Server 2025 par adapter ek minute ke liye **"Identifying…"** keh sakta hai. Phir "Unidentified network" ho jata hai. Yeh normal hai.

<details><summary>Yahi kaam PowerShell mein (optional, Administrator ke taur par chalayein)</summary>

Pehle `Get-NetAdapter` se adapter ka naam check karein (hamare VMs mein `Ethernet0` hai). Phir, misaal ke taur par Server 2022 par:

```powershell
New-NetIPAddress -InterfaceAlias "Ethernet0" -IPAddress 192.168.0.102 -PrefixLength 24 -DefaultGateway 192.168.0.1
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.0.1
```

`-PrefixLength 24` aur mask `255.255.255.0` ek hi cheez hain. Agar adapter par DHCP wala purana address abhi bhi hai, to pehle `Set-NetIPInterface -InterfaceAlias "Ethernet0" -Dhcp Disabled` chalayein.
</details>

## Step 6 — Firewall mein ping allow karein (teenon servers par)

`ping` ek chhota sa "kya tum ho?" message bhejta hai (isay **ICMP Echo Request** kehte hain). Windows Firewall isay default mein block karta hai, is liye network theek hone ke bawajood ping fail hota hai.

> 🔧 **Asal ghalti (Server 2022): poori firewall band kar dena.**
>
> Ping chalane ke liye main ne pehle Private aur Public dono ke liye Windows Defender Firewall **band** kar di:
>
> ![Ghalti: Server 2022 par firewall band](../screenshots/19-2022-mistake-firewall-off.png)
>
> Is se ping chal jata hai, lekin **yeh ghalat hal hai**. Yeh aisa hai jaise ek mehmaan dastak na de sake to ghar ka darwaza hi utaar dein. Firewall ke baghair server har qisam ki traffic ke liye khula hai, sirf ping ke liye nahi. Company mein yeh security check mein fail hoga.
>
> **Hal:** firewall dobara **on** karein (Control Panel → Windows Defender Firewall → **Turn Windows Defender Firewall on or off** → dono ke liye **Turn on**) aur ek chhota rule lagayein jo **sirf ping** allow kare (neeche).
>
> ![Private aur Public ke liye firewall dobara on](../screenshots/20-2022-firewall-back-on.png)

Pehle check karein ke har server par firewall **on** hai (Server 2019 dikhaya gaya):

![Server 2019 par firewall on hai](../screenshots/21-2019-firewall-on.png)

Phir **har** server par **PowerShell as Administrator** kholein (Start par right-click → **Windows PowerShell (Admin)**, ya Server 2025 par **Terminal (Admin)**) aur chalayein:

```powershell
New-NetFirewallRule -DisplayName "Allow Ping" -Protocol ICMPv4 -IcmpType 8 -Action Allow
```

**Aap ko yeh nazar aana chahiye:** `DisplayName : Allow Ping`, `Enabled : True`, `Direction : Inbound`, `Action : Allow`, aur `Status : The rule was parsed successfully from the store.`

![Server 2019: Allow Ping rule ban gaya](../screenshots/22-2019-allow-ping-rule.png)

![Server 2022: Allow Ping rule ban gaya](../screenshots/23-2022-allow-ping-rule.png)

![Server 2025: Allow Ping rule ban gaya](../screenshots/24-2025-allow-ping-rule.png)

`-IcmpType 8` ka matlab "Echo Request" hai, yani ping ka message. `Profile : Any` ka matlab yeh rule har network type par chalta hai ("Unidentified network" samet, jisay Windows Public maanta hai). Yeh rule sirf ping allow karta hai; baaqi sab mehfooz rehta hai.

<details><summary>Yahi kaam mouse se (optional)</summary>

`Win + R` → **`wf.msc`** → **Inbound Rules** → **File and Printer Sharing (Echo Request - ICMPv4-In)** dhoondein → right-click → **Enable Rule** (is naam ki har line enable karein, har profile ki ek line hai).
</details>

## Step 7 — Test: ek doosre ko ping karein

**Server 2019** par:

```cmd
ping 192.168.0.102
ping 192.168.0.103
```

**Server 2022** par:

```cmd
ping 192.168.0.101
ping 192.168.0.103
```

**Server 2025** par:

```cmd
ping 192.168.0.101
ping 192.168.0.102
```

**Aap ko** aisi lines nazar aani chahiyein: `Reply from 192.168.0.102: bytes=32 time<1ms TTL=128` aur `Lost = 0 (0% loss)`. (Windows 4 ping bhejta hai. Agar aap pehle hi `Ctrl + C` daba dein, jaise main ne kiya, to jaldi ruk jata hai; koi baat nahi.)

**Mere asal nataij:**

**Server 2019** se → 2022 aur 2025:

![Server 2019 se ping: .102 aur .103 se replies](../screenshots/25-ping-from-2019.png)

**Server 2022** se → 2019 aur 2025:

![Server 2022 se ping: .101 aur .103 se replies](../screenshots/26-ping-from-2022.png)

**Server 2025** se → 2019 aur 2022:

![Server 2025 se ping: .101 aur .102 se replies](../screenshots/27-ping-from-2025.png)

🎉 Chhe ke chhe ping ko **0% loss** ke saath jawab mila. Teenon servers aapas mein baat kar sakte hain.

## Meri lab ke nataij (6 Dec 2026)

| Server | VMware network | IP / mask | Gateway / DNS | DHCP Enabled | Firewall | Allow Ping rule |
| --- | --- | --- | --- | --- | --- | --- |
| WinSRV-2019 | Host-only | 192.168.0.101 / 255.255.255.0 | 192.168.0.1 | No | On | Haan |
| Windows Server 2022 | Host-only | 192.168.0.102 / 255.255.255.0 | 192.168.0.1 | No | On (dobara on kiya) | Haan |
| WinSRV-2025 | Host-only | 192.168.0.103 / 255.255.255.0 | 192.168.0.1 | No | On | Haan |

| Ping | Nateeja |
| --- | --- |
| 2019 → 2022 (.102) | Replies, 0% loss |
| 2019 → 2025 (.103) | Replies, 0% loss |
| 2022 → 2019 (.101) | Replies, 0% loss |
| 2022 → 2025 (.103) | Replies, 0% loss |
| 2025 → 2019 (.101) | Replies, 0% loss |
| 2025 → 2022 (.102) | Replies, 0% loss |

## Verification checklist

Har line sach ho to tick karein.

| # | Check | Command / jagah | Expected |
| --- | --- | --- | --- |
| 1 | Teenon VMs same network par | VM → Settings → Network Adapter | Teenon par **Host-only** |
| 2 | 2019 ka static IP | 2019 par `ipconfig /all` | IPv4 `192.168.0.101`, DHCP Enabled **No** |
| 3 | 2022 ka static IP | 2022 par `ipconfig /all` | IPv4 `192.168.0.102`, DHCP Enabled **No** |
| 4 | 2025 ka static IP | 2025 par `ipconfig /all` | IPv4 `192.168.0.103`, DHCP Enabled **No** |
| 5 | Har jagah same mask | `ipconfig /all` | Teenon par `255.255.255.0` |
| 6 | Har jagah firewall ON | Control Panel → Windows Defender Firewall | Private aur Public par hari shields |
| 7 | Har server par ping rule | `Get-NetFirewallRule -DisplayName "Allow Ping"` | `Enabled : True` |
| 8 | 2019 ↔ 2022 | 2019 se `ping 192.168.0.102`, aur wapas | Replies, 0% loss |
| 9 | 2019 ↔ 2025 | 2019 se `ping 192.168.0.103`, aur wapas | Replies, 0% loss |
| 10 | 2022 ↔ 2025 | 2022 se `ping 192.168.0.103`, aur wapas | Replies, 0% loss |

## Troubleshooting

| Masla | Mumkina wajah aur hal |
| --- | --- |
| Warning: *"The default gateway is not on the same network segment"* | Pehle teen numbers mein typing ki ghalti: 192.168.0 ki jagah **198**.168.0 ya 192.168.**1** (dono meri lab mein hue), ya ghalat mask. **No** dabayein aur number theek karein. |
| Us warning par ghalti se **Yes** daba diya | Windows ne ghalat IP save kar liya. IPv4 properties dobara kholein, number theek karein, OK dabayein. Details ya `ipconfig /all` se check karein. |
| *"Unidentified network"*, peela ⚠, "No internet" | **Yahan normal hai.** `192.168.0.1` par asli router nahi. Servers ke darmiyan ping phir bhi chalta hai. |
| `Request timed out.` | 1) Jis server ko ping kar rahe hain us par **Allow Ping** rule nahi (Step 6). 2) VMs alag VMware networks par hain (Step 1). 3) Target VM band hai. |
| Ping sirf firewall band karne ke baad chalta hai | Ghalat hal. Firewall dobara **on** karein aur us ki jagah **Allow Ping** rule lagayein. |
| `Destination host unreachable.` | Dono servers ek gali mein nahi: dono par pehle teen number (`192.168.0`) aur mask check karein. Yeh bhi check karein ke dono **Host-only** par hain. |
| `General failure.` ya `PING: transmit failed` | Adapter disabled hai ya IP save nahi hua. `ipconfig` chalayein; agar Ethernet0 nazar na aaye to `ncpa.cpl` mein enable karein. |
| *"Windows has detected an IP address conflict"* | Do machines ka **same** IP hai. Har server ka aakhri number alag ho (101, 102, 103). |
| `ipconfig` mein `169.254.x.x` | Adapter abhi bhi **Obtain automatically** par hai aur koi DHCP server nahi mila. Step 3 dobara karein aur **Use the following IP address** chunein. |
| `ipconfig` mein abhi bhi `10.0.0.x` | VM abhi bhi **Bridged** par hai aur ghar ke router se address le raha hai. Step 1 karein, phir Steps 2–3. |
| Settings badli lekin kuch farq nahi pada | Shayad aap ne Library mein **duplicate** VM edit kiya. Virtual Machine Details mein **Configuration file** ka path check karein. |

## Apni samajh check karein

Yeh lab wale din ke quick-check sawal hain, kuch aur sawalon ke saath. Jawab kholne se pehle khud jawab dene ki koshish karein.

1. Teenon servers par pehle teen number (`192.168.0`) same kyun hone chahiyein?
2. Servers DHCP ki jagah static IP kyun use karte hain?
3. 2019 se 2022 ko ping ho raha hai, lekin 2022 se 2019 ko nahi. Kis server ko theek karna hai, aur kaise?
4. Is lab mein Bridged ki jagah Host-only kyun use karte hain?
5. Aap ka server "Unidentified network" keh raha hai. Kya lab kharab hai?
6. Server 2022 par `192.168.1.102` laga tha. Woh `192.168.0.101` ko ping kyun nahi kar saka?
7. Ping chalane ke liye firewall band karna bura tareeqa kyun hai?
8. `ncpa.cpl` ka matlab kya hai, aur yeh kya kholta hai?

<details><summary>Jawab</summary>

1. Yeh teenon servers ko **ek hi network** (subnet) ka hissa banate hain. Mask `255.255.255.0` ke saath pehle teen number network ("gali") hain aur sirf aakhri number computer ("ghar") hai. Ek hi network ke computers seedha baat karte hain. Gali alag ho to router chahiye, aur hamare paas router nahi.
2. Doosre computers ko server hamesha usi pate par milna chahiye. Agar DNS ya DHCP server ka IP badal jaye to clients usay kho denge.
3. **Server 2019**, jo jawab nahi de raha. Jis server ko ping kiya ja raha hai usay **inbound** ping (ICMP Echo Request) allow karna hota hai. 2019 ki firewall isay block kar rahi hai, is liye 2019 par **Allow Ping** rule chalayein.
4. Host-only private network hai. Bridged par lab ka DHCP server ghar ke devices ko address de sakta hai aur ghar ke router se lad sakta hai.
5. Nahi. Is ka sirf matlab hai ke internet / asli gateway nahi. Servers ke darmiyan ping phir bhi chalta hai.
6. **Alag network** (lab wale din yeh mera apna jawab tha, aur bilkul sahi hai ✔). Mask `255.255.255.0` ke saath pehle teen number network hain. `192.168.1.x` aur `192.168.0.x` ka teesra number alag hai, is liye yeh alag networks (alag galiyan) hain. Darmiyan router ke baghair woh baat nahi kar sakte. Ishara Windows ki warning thi ke gateway "same network segment par nahi" hai.
7. Is se **saari** hifazat khatam ho jati hai: server har qisam ki traffic ke liye khul jata hai, sirf ping ke liye nahi. Sahi tareeqa: firewall on rakhein aur sirf zaroori cheez allow karein (ek ping rule).
8. **N**etwork **C**onnections **P**anel **A**pplet. `.cpl` wali files **Control Panel** ki files hoti hain, is liye `ncpa.cpl` seedha Network Connections kholta hai. Kuch aur kaam ki: `sysdm.cpl` (System Properties: computer ka naam, domain), `appwiz.cpl` (Programs and Features), `firewall.cpl` (Windows Defender Firewall), `timedate.cpl` (Date and Time).
</details>

## Safai (Cleanup)

Kuch saaf nahi karna: **yeh static IPs rakhein**, DHCP lab ko inki zaroorat hai. Agar kuch bohat ghalat ho gaya ho to `before-static-IP` snapshot par revert karein aur dobara shuru karein.

**Agla:** [Lab: aap ke VMware servers par DHCP](../../../Day-06-DHCP-Installation-and-Configuration/Class-notes/Roman-Urdu/Lab-DHCP-Split-Scope-ur.md).
