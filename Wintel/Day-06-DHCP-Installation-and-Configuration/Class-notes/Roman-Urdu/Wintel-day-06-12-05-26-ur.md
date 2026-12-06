# Wintel Day 06 — Class Notes (12/05/26)

Dec 5, 2026 · @khalid

**Lecture video:** [Day 06 ki class recording (YouTube)](https://youtu.be/PW9Vl5sCQ-8)

**Zabaan (Language):** [English](../English/Wintel-day-06-12-05-26.md) | Roman Urdu

> **Note:** Button aur menu ke naam English mein hi likhe gaye hain, kyun ke screen par aap ko English mein hi nazar aayenge.

## Class ka overview

Day 6 hamara doosra server role tha: **DHCP (Dynamic Host Configuration Protocol)**, yaani woh server jo computers ko khud-ba-khud IP address deta hai. Pehla hissa theory tha: communication ki chaar **qismein** (unicast, multicast, broadcast, anycast), DHCP **client** aur **server**, **scope** kya hai, companies **kai scopes** kyun banati hain, do DHCP servers ke liye **80/20 golden rule**, L2/L3 switches, DHCP banane se pehle ki **zarooriyat**, aur **lease period**. Doosra hissa Windows Server 2025 par lab thi (2019 aur 2022 par bhi steps same hain): DHCP role install karna, scope banana, client se test karna, VMware Workstation ka ek masla theek karna, **reservation**, **scope options**, **filters**, **backup aur restore**, aur **superscope**. Class Vergank Panchal ne Urdu/Hindi mein parhayi; yeh notes topic ke hisaab se tarteeb diye gaye hain.

**Aasaan alfaaz mein:** agar DNS network ki **phone book** hai, to DHCP network ka **front desk** hai. Naya device aata hai aur poochta hai, "Main kaun hoon aur kahan baithoon?" DHCP use IP address, gateway, DNS server aur kuch aur settings deta hai, ek muqarrar waqt ke liye.

**Instructor ki baat:** DNS ke baad DHCP agla core server hai. DHCP console naye admin ko company ke network design ka taqreeban **90%** bata deta hai: departments (scopes), VLANs, gateways aur DNS servers. Nayi company join karein to sab se pehle DHCP server dekhein.

## Teacher ka outline (class handout)

Yeh class ka outline hai (meri `Day06` notes file), saaf karke. Har cheez agle parts mein samjhai gayi hai.

- **"DHCP version 2008–2025 = 6.0"*** (Part 10)
- **Communication ki qismein:** unicast (single-cast) – IPv4; multicast – IPv4; broadcast – IPv4; anycast – IPv6* (Part 1)
- **DHCP:** client aur server. Server mein **scope** (IP range) hota hai, maslan IPv4 Class C, network ID 24 bits + host ID 8 bits = `192.168.0.0/24` (**CIDR**), yaani `192.168.0.0` + `255.255.255.0` (Parts 2–3)
- **Har department ka scope:** IT, Sales, HR (Part 4)
- **DHCP ki zarooriyat:** server OS (Windows) ya managed L2/L3 switch ya router; static IP (`192.168.0.103`); gateway `192.168.0.1`; DNS `192.168.0.103`; domain name `ASNetworkZone.com`; NTP (izafi); IP range (network team se); admin access; server reboot optional lekin approval le lein (Part 7)
- **Static** = permanent; **dynamic** = temporary (Part 8)
- **Lease period:** minimum, default (8 din), maximum* (Part 8)

Instructor ki slide (neeche) **80/20 golden rule** aur do DHCP servers dikhati hai jo ek `/23` network share karte hain (Part 5).

![Instructor ki slide: 80/20 golden rule aur Server01, Server02 par split scopes](../DHCP-80-20-split-scope-slide.png)

\* Star wali cheezein *Dobara check karne wali baatein* mein samjhai ya durust ki gayi hain. Lease table aur slide ki ranges Parts 5 aur 8 mein theek ki gayi hain.

## Part 1 — Communication ki chaar qismein

DHCP se pehle instructor ne poocha: network par devices kitne tareeqon se baat karte hain? (Students ne TCP/UDP, SSH, DORA aur ARP kaha. Yeh protocols hain, communication ki **qismein** nahi.) Chaar qismein hain:

| Qism | Matlab | Class ki misaal | IPv4 | IPv6 |
| --- | --- | --- | --- | --- |
| **Unicast** (single-cast) | Ek bhejne wala → **ek** lene wala | Instructor aur ek student ki phone/Teams call. Sirf woh do jaante hain kya baat hui. | Haan | Haan |
| **Multicast** | Ek bhejne wala → **chuna hua group** | Yeh class: trainer ek waqt mein kai students ko parhata hai, lekin sirf join karne walon ko. | Haan | Haan |
| **Broadcast** | Ek bhejne wala → network par **sab ko**, chahein ya na chahein | Gali mein loudspeaker, ya TV/FM radio. IT wale sunte hain; baqi ko shor lagta hai. | Haan | **Nahi** |
| **Anycast** | Ek bhejne wala → ek hi address share karne wale group mein **sab se qareeb** wala | Company ka helpline number: aap sab se qareeb khuli branch se jud jaate hain. | Standard address type nahi* | Haan |

**DHCP ke liye yeh kyun zaroori hai:** naye computer ke paas IP nahi hota aur use pata nahi DHCP server kaun hai, is liye woh **broadcast** karta hai: "Koi DHCP server hai yahan?" Switch yeh message **har active port** par bhejta hai. Zyada broadcast = network mein "shor", sab slow ho jaate hain.

**Device ko IP ke liye broadcast karne se rokne ke do tareeqe:**
1. Use **haath se** IP dein (static), ya
2. Network par **DHCP server** lagayein jo use jawab de.

## Part 2 — DHCP kya hai? Client aur server

**DHCP = Dynamic Host Configuration Protocol.** Asal kaam: computers aur doosre network devices ko **khud-ba-khud (dynamically)** IP address dena, **IPv4 ya IPv6** dono ke liye.

### DHCP client

- **DHCP Client** service **har** operating system mein pehle se hoti hai: Windows, Linux, phones, printers, jo bhi wired ya Wi-Fi network se jude. Isay install nahi karna parta.
- Windows par dekhein: `Win + R` → `services.msc` → **DHCP Client**.
- Is ka kaam: DHCP server dhoondna aur us se IP address **lena**. Is kaam ke liye yeh **sirf** DHCP server se baat karta hai (DNS, AD wagaira se nahi).
- Agar DHCP server **nahi** hai to yeh baar baar broadcast karta rehta hai. *(Izafi: is dauran Windows khud ko **APIPA** address de deta hai, `169.254.x.x`. Kisi PC par 169.254 dikhe to matlab: "DHCP server tak nahi pohncha.")*

### DHCP server

- **Server** wala hissa aap ko khud **deploy** karna parta hai (DHCP Server role).
- Yeh IP address deta hai, aur saath mein kuch aur settings jinhein **options** kehte hain:
  - Company ka **default gateway** (router)
  - **DNS server(s)**
  - **Domain name** (maslan `asnetworkzone.com`)
  - Chahein to **time server (NTP)**. NTP = **Network Time Protocol**, taake sab computers ka time server jaisa rahe.*
- **Ports (interview ka sawal):** DHCP **server** **UDP 67** par sunta hai; **client** **UDP 68** use karta hai.
- Raftaar: naya device chand seconds mein address le leta hai; instructor ne kaha poora process **taqreeban 15 seconds se kam** mein hota hai.

**Chhoti vs bari companies:** chhoti companies budget bachane ke liye DHCP aur NTP (aur bhi) **ek hi** server par chalati hain. Bari multinationals **DHCP aur NTP alag servers** par rakhti hain, taake DHCP server band ho to time service saath band na ho.

## Part 3 — Scope aur IP addressing ki buniyaad

**Scope = IP range** (ek "container") jo DHCP server baant-ta hai. DHCP banane se pehle pata hona chahiye kaun si range deni hai. Aam taur par **network team** yeh tay karti hai aur server team ko batati hai.

**Barhne ka plan rakhein:** 1,000 employees hain to theek 1,000 addresses na banayein. Laptops, Wi-Fi par phones, printers aur naye log, sab ko IP chahiye, aur company barhegi. Class mein taqreeban 200 users ki misaal li, is liye **Class C** network kaafi hai.

### Network ID aur host ID

IPv4 address ke do hisse hote hain:

- **Network ID** = kaun sa network (gali ka naam)
- **Host ID** = us network par kaun sa device (ghar ka number)

`192.168.0.0/24` jaise Class C network mein:

- pehle **24 bits** (`192.168.0`) **network ID** hain
- aakhri **8 bits** **host ID** hain
- 8 bits = 2⁸ = **256** numbers (0–255). Do khaas wale nikal dein, `.0` (khud network) aur `.255` (broadcast), to **254 usable hosts** bachte hain (`.1` se `.254`).*

### CIDR (slash) tareeqa

Ek hi network likhne ke do tareeqe:

| Lamba tareeqa | Chhota tareeqa (CIDR) |
| --- | --- |
| `192.168.0.0` aur mask `255.255.255.0` | `192.168.0.0/24` |
| `192.168.0.0` aur mask `255.255.254.0` | `192.168.0.0/23` |

`/24` ka matlab "pehle 24 bits network ka hissa hain". **CIDR = Classless Inter-Domain Routing.*** Bolne mein jaldi hai, aur network devices isi format mein kaam karte hain.

### Class ka IP plan

| IP | Kis ke liye |
| --- | --- |
| `192.168.0.1` | Default gateway (router) |
| `192.168.0.2`, `.3` … | Servers (static) |
| `192.168.0.101 / .102 / .103` | Day 04–05 ke hamare teen lab servers (2019 / 2022 / 2025) |
| Baqi | DHCP baantega |

## Part 4 — Kitne scopes? Broadcast, departments aur VLANs

Instructor ne poocha: "Hamare paas taqreeban 135 devices hain aur do saal tak barhenge nahi. Kya ek se zyada scope chahiye?"

- **Technically:** nahi. Agar sirf devices ko baat karwani hai to **ek scope kaafi hai**. (Sarfaraz ka jawab, aur chhote network ke liye sahi hai.)
- **Asli company mein:** server admin ko build se *pehle* management ko **kai scopes** ka mashwara dena chahiye aur wajah batani chahiye, kyun ke baad mein masla aaya to management poochegi "Kya aap ne plan nahi kiya tha?" Wajahein:
  1. **Servers ko users se alag rakhein.** Servers employees ke PCs se **alag IP range/subnet** mein hone chahiye (security aur stability ke liye).
  2. **Kam broadcast.** Ek bare flat network mein har naye device ka broadcast baqi ~134 devices tak jata hai. Zyada devices = zyada faltu shor. Bare network ko **chhote subnets** mein taqseem karein.
  3. **Har department ka scope:** maslan **IT**, **Sales**, **HR**. Manage karna aur baad mein samajhna aasaan.
  4. **Management aur employees ko alag karein** (Nadeem ki baat).

### VLANs (Sarfaraz ki baat)

**VLAN (Virtual LAN)** ek physical switch ko kai alag networks mein baant deta hai. **Network team** switches par VLAN banati hai (maslan VLAN 10 = Sales, VLAN 20 = HR). Phir **server team** har VLAN ke subnet ka DHCP **scope** banati hai, taake har department ko apni range se address mile. Har VLAN apna alag broadcast area hai, isi tarah broadcast chhota rakha jata hai.

## Part 5 — Redundancy: 80/20 golden rule aur split scopes

**Masla:** ek DHCP server **single point of failure** hai. OS corrupt ho, virus aaye, ya motherboard/CPU/RAM kharab ho, to naye devices ko address nahi milta aur broadcast barh jata hai.

**Hal:** **doosra DHCP server** lagayein. DNS ke ulat, DHCP mein **primary ya secondary nahi** hota: dono barabar hain.

Khalid ne dono servers ko **sync** karne ka mashwara diya. Instructor ne kaha sync ke liye **clustering** chahiye, jo course mein baad mein aayegi.* Clustering ke baghair Microsoft ka purana jawab **80/20 rule** hai:

### 80/20 "golden rule"

- Addresses ka **80%** **DHCP Server 01** par aur baqi **20%** **Server 02** par rakhein.
- Dono **ek hi network** ko serve karte hain, lekin ranges **overlap nahi** karti, is liye dono kabhi same IP nahi dete.
- Server 01 band ho to Server 02 ke paas naye devices ke liye 20% addresses hain. Network poori tarah band nahi hota.
- Rule **fixed nahi**: 70/30, 60/40, balke 50/50 bhi theek hai. Yeh dekh kar chunein ke ek server band ho to kitne khaali addresses chahiye.

**Misaal (meri apni, `/24` ke liye):** taqreeban 100 client addresses chahiye.

| Server | Kaun si range deta hai | Hissa |
| --- | --- | --- |
| Server 01 | `192.168.0.21` – `192.168.0.100` | 80 addresses (80%) |
| Server 02 | `192.168.0.201` – `192.168.0.220` | 20 addresses (20%) |

Windows mein yeh aise hota hai: **dono** servers par **same scope** (`192.168.0.0/24`) banayein aur **exclusions** se har server sirf apna hissa de.

### Ek server band ho jaye to kya hota hai?

Misaal: shift 10:00 baje shuru hoti hai aur Server 01 11:30 par crash ho jata hai.

- 11:30 tak zyada tar devices IP **lease** le chuke hote hain (din bhar ya zyada ke liye). Woh chalte rehte hain; un ka IP **nahi** badalta.
- Sirf crash ke **baad** aane wale devices (der se aane wale) ko naya IP chahiye. Woh **Server 02** se le lete hain.
- Is dauran aap kharab server ko **restore** kar sakte hain.

### Instructor ke do "bilkul downtime nahi" designs

Phir instructor ne 80/20 se aage baat ki: **har server ko apni bari range** dein, taake akela koi bhi server sab ko serve kar sake.

1. **Do subnets + router:** Server 01 `192.168.0.0/24` aur Server 02 `192.168.1.0/24` serve kare, aur ek **router** dono networks ko jode. *(Durusti: broadcast router paar nahi karta, is liye router mein **DHCP relay agent** ("IP helper") chahiye jo DHCP requests doosre subnet ke server tak pohnchaye. Aur failure cover karne ke liye har server par **dono** subnets ka scope chahiye.)*
2. **Router ke baghair, bara subnet (/23):** dono servers par mask `/24` se **`/23`** (`255.255.254.0`) kar dein. Ab `192.168.0.x` **aur** `192.168.1.x` **ek hi network** hain aur router ke baghair baat kar sakte hain.

### Slide ki wazahat (aur durusti)

Slide design 2 dikhati hai:

| | Server01 | Server02 |
| --- | --- | --- |
| Server ka apna IP | `192.168.0.2/23` (`255.255.254.0`) | `192.168.1.2/23` (`255.255.254.0`) |
| Scope ranges | `192.168.0.1–100` aur `192.168.1.1–100` | `192.168.0.101–254` aur `192.168.1.101–254` |

Use karne se pehle yeh baatein theek karein:

1. **Ek network, ek scope.** `192.168.0.0/23` `192.168.0.0` se `192.168.1.255` tak hai (510 usable hosts). Windows DHCP mein yeh **ek scope** hai: `192.168.0.1 – 192.168.1.254`, mask `255.255.254.0`. Ek server par same network ID ke do scopes nahi ban sakte. Har server ki "do ranges" usi ek scope ke andar **exclusions** se banti hain.
2. **Fixed IPs exclude karein.** Server01 ki ranges `192.168.0.1` se shuru hoti hain, jo **gateway** hai, aur in mein `192.168.0.2` (**Server01 ka apna IP**) aur `192.168.1.2` (**Server02 ka IP**) bhi aate hain. Gateway, servers aur har static IP hamesha exclude karein.
3. **/23 ke andar `192.168.0.255` aur `192.168.1.0` aam usable addresses hain.** Sirf `192.168.0.0` (network) aur `192.168.1.255` (broadcast) khaas hain.
4. **Slide ki ranges 80/20 nahi, taqreeban 40/60 hain** (Server01 = 200 addresses, Server02 = 308). Koi baat nahi: rule lachakdaar hai, jaisa instructor ne kaha.

Durust version (slide wali taqseem rakhte hue):

| | Server01 (`192.168.0.2/23`) | Server02 (`192.168.1.2/23`) |
| --- | --- | --- |
| Scope (dono par same) | `192.168.0.1 – 192.168.1.254`, mask `255.255.254.0` | same |
| Exclude | `192.168.0.1 – 192.168.0.20` (gateway + servers), `192.168.0.101 – 192.168.1.20`, `192.168.1.101 – 192.168.1.254` | `192.168.0.1 – 192.168.0.100`, `192.168.1.0 – 192.168.1.20` (`.1.2` samet) |
| Deta hai | `.0.21–.0.100` aur `.1.21–.1.100` | `.0.101–.0.255` aur `.1.21–.1.254` |

### Failover (aage aayega)

DHCP **failover ke baghair** (jo aaj kiya) ya **failover ke saath** (high availability) set ho sakta hai. Failover clustering, clustering wale chapter mein dikhaya jayega.*

## Part 6 — L2 aur L3 switches; managed vs unmanaged

(Ek classmate ne poocha jin ka IT background nahi; Sarfaraz aur instructor ne samjhaya.)

**OSI model yaad karein** (7 layers; aaj pehli teen chahiye):

| Layer | Naam | Device | Kis cheez se kaam |
| --- | --- | --- | --- |
| 1 | Physical | Hub, cables, ports | Bits |
| 2 | Data Link | **Switch** (L2) | **MAC** addresses |
| 3 | Network | **Router**, **L3 switch** | **IP** addresses |

- **L2 switch:** **ek** network ke andar devices ko MAC address se jodta hai.
  - **Unmanaged:** khareedo (8/16/24 ports), bijli aur cables lagao, kaam khatam. Koi setting nahi.
  - **Managed:** configure kar sakte hain: **VLANs**, **port security** (maslan port 5 sirf ek khaas PC ke liye chale; koi aur laptop lagaye to band), **STP/RSTP** (loops rokta hai), wagaira.
- **L3 switch:** advanced switch (taqreeban 2008–2010 se aam) jo **switching + buniyaadi routing** karta hai. Company ko alag router ki zaroorat na pare. L3 switch hamesha **managed** hote hain.

**Managed** L2/L3 switch ya **router** bhi DHCP server ban sakta hai. Is course mein hum Windows Server use kar rahe hain.

## Part 7 — DHCP install se pehle zarooriyat

1. **Chalane ke liye device:** Windows (ya Linux) server OS, **managed** L2/L3 switch, ya router.
2. **DHCP server par khud static IP** (maslan hamare Server 2025 par `192.168.0.103`).
3. **Gateway IP** (maslan `192.168.0.1`).
4. **DNS server IP(s)**: ek, do ya sab (maslan `192.168.0.103`, ya `.101` aur `.102`).
5. **Domain name** (maslan `asnetworkzone.com`), taake clients ko domain bhi bataya jaye.
6. **NTP:** izafi, zaroori nahi.
7. **Baantne wali IP range**, jo network team deti hai. Yeh sab se ahem hai.
8. Server par **admin access**.
9. **Reboot approval.** DHCP install ko restart **nahi** chahiye, lekin agar server pehle **patch** hua aur reboot nahi hua, to woh restart maangega. Pehle se reboot approval le lein.

### Company mein kaam: changes, emails aur SLA

- Aisa kaam ticketing tool mein **change** (aur **CTASK** number) ki shakal mein aata hai, aam taur par 1–3 din pehle. Network team ne range, gateway wagaira us mein pehle se daal di honi chahiye.
- **Task milte hi parh lein.** Kuch missing ho to foran network team ko **email** karein (change number likhein), **woh email task mein attach** karein, aur deadline se pehle **follow-up** bhejein. Phone par baat theek hai, lekin baad mein email zaroor karein.
- Phir agar deadline (**SLA**) miss ho, to aap ki email saboot hai ke deri doosri team ki wajah se hui. Aakhri minute par email bhejna qabool nahi.
- Company mein aap ki **visibility** aap ki **emails aur task closures** se banti hai; appraisal mein manager yahi dekhte hain.
- **P1 / P2:** priority-1 incident = "bomb phat gaya" (critical outage). P2 = "bomb gira hai, abhi phata nahi". Checklist follow karein, update dete rahein, sab theek rahega.

## Part 8 — Static vs dynamic IP, aur lease period

| | Static | Dynamic |
| --- | --- | --- |
| Kaun set karta hai | Admin, haath se | DHCP server |
| Kitni der | **Permanent**, jab tak koi us machine par badle nahi | **Temporary**: ek muqarrar waqt ki **lease**, phir wapas DHCP pool mein |
| Kis ke liye | Servers, gateway, printers | Users ke PCs, laptops, phones |

**Lease period (pen ki misaal):** class mein kisi se pen udhaar lein to class khatam hone tak rakhte hain, phir wapas kar dete hain. DHCP lease bhi aisi hai: device ek muqarrar waqt ke liye IP **udhaar** leta hai.

### Windows DHCP mein lease ki had (durust table)

Meri raw notes mein numbers ghalat columns mein the. Saaf version:

| | Din | Ghante | Minute |
| --- | --- | --- | --- |
| **Minimum** | 0 | 0 | **1** |
| **Default** | **8** | 0 | 0 |
| **Maximum** | **999** | **23** | **59** |

Wizard ke boxes **999** din, **23** ghante ya **59** minute se upar nahi jaate. *(Izafi: scope ki Properties mein **Unlimited** ka option bhi hai. Clients ke liye use na karein.)*

- **1 minute:** mumkin hai, lekin asal mein use nahi hota. Devices baar baar maangenge aur network DHCP traffic se bhar jayega.
- **Bohat chhoti (30 min – 1 ghanta):** **café** ya **sarkari daftar** jaisi jagahon ke liye jahan log thori der Wi-Fi use karte hain.
- **999 din (taqreeban 2.7 saal):** yeh bhi bura. Har device jo kabhi juda, saalon apna IP rakhega aur pool khatam ho jayega.
- **Instructor ki best practice:** lease ko **office shift** ke barabar rakhein, plus thora extra, kyun ke IT ki shift aksar lambi ho jati hai. 8 ghante ki shift ho to **9 ghante**. Aakhir mein task mein network team ki di hui value chalegi.
- *Izafi:* client lease khatam hone ka intezar nahi karta. Lease ke **50%** par **renew** ki koshish karta hai (phir 87.5% par), is liye chalte devices ka IP same rehta hai. Office ke wired network ke liye Microsoft ka default 8 din hai; chhoti lease zyada tar Wi-Fi/guest networks ke liye hai.

## Part 9 — Client address kaise leta hai: DORA (izafi, abhi parhaya nahi)

Ek student ne pehle "DORA" kaha tha. Yeh communication ki qism nahi, lekin **DHCP ka process** hai aur interview ka bara sawal, is liye abhi seekh lein:

1. **D**iscover — client broadcast karta hai: "Koi DHCP server hai?" (UDP 68 se UDP 67 ko)
2. **O**ffer — server: "Aap `192.168.0.21` le sakte hain."
3. **R**equest — client: "Theek hai, main `192.168.0.21` leta hoon." (broadcast, taake doosre servers ko bhi pata chale)
4. **A**cknowledge — server: "Pakka. 9 ghante ke liye aap ka, aur yeh rahe gateway aur DNS."

## Part 10 — Lab: DHCP Server role install karna

**Class ka lab setup:** instructor ke servers aaj **Host-only** par the (Bridged ki jagah). Tip: practice VMs **Host-only** par rakhein taake Windows updates download ho kar slow na karein; apni VM image ki ek saaf copy backup rakhein.

1. OS check karein: `Win + R` → `winver` (class: Windows Server 2025 Datacenter, 24H2).
2. Static IP check karein: `ncpa.cpl` → adapter → **Properties** → IPv4 (class: `192.168.0.103`).
3. Optional: `services.msc` → install se pehle sirf **DHCP Client** hai; **DHCP Server** role install hone ke baad aata hai.
4. **Server Manager** → **Manage** → **Add Roles and Features** → Next → Role-based → apna server chunein → **DHCP Server** tick → **Add Features** → Next … → **Install**. (Restart nahi chahiye; "Restart automatically if required" tabhi tick karein jab approval ho.) Server 2025 install mein slow tha; 2019 aur 2022 jaldi hote hain.
5. Console kholein: `Win + R` → **`dhcpmgmt.msc`**. (`.msc` = Microsoft **Management** Console snap-in.*) Ya: Start → "DHCP" search (2025), ya **Tools / Administrative Tools → DHCP** (2019/2022). Taskbar par pin kar sakte hain.
6. *(Izafi, mashwara)* Server Manager mein **flag** par click → **Complete DHCP configuration** → Commit. Is se local **DHCP Administrators** aur **DHCP Users** groups bante hain. Domain mein yeh server ko Active Directory mein **authorize** bhi karta hai.

Console mein server ke neeche **IPv4** aur **IPv6** nazar aayenge. IPv4 ke neeche: Server Options, Policies, Filters (aur scope banane ke baad Scopes).

**Interview ka sawal: "DHCP ka version kya hai?"** Instructor ka jawab: Windows Server 2008 se 2025 tak "DHCP version 6", kyun ke 2008 se pehle console mein sirf IPv4 tha, aur 2008 se **IPv4 aur IPv6 dono** support hain.* *(Durusti dekhein: sahi tareeqa yeh kehna hai ke Server 2008 aur baad wale **DHCPv4 aur DHCPv6** support karte hain.)*

## Part 11 — Lab: scope banana (New Scope Wizard)

**IPv4** par right-click → **New Scope** → Next.

1. **Name aur description.** Naam apni marzi se na rakhein: change task mein jo likha ho woh use karein, maslan department (**IT**, **Sales**), ya **VLAN number** (maslan `1573`). Class: **ASNetworkZone Lab**. **Description** mein CTASK number; ticketing tool na ho to build ki tareekh likhein (class: `5 Dec 2026`) taake aage aane wale admin ko pata chale kab bana.
2. **IP address range:** start `192.168.0.1`, end `192.168.0.254`. Length/mask `24` / `255.255.255.0` (tabhi badlein jab network team kahe, maslan `/23` = `255.255.254.0`).
3. **Add exclusions and delay:** woh IPs jo pehle se use mein hain aur DHCP **na** de. Class: `192.168.0.1 – 192.168.0.20` (gateway + aane wale servers) aur `192.168.0.103` (khud DHCP server; ek IP ke liye Start aur End mein same address).
4. **Lease duration:** class mein **9 ghante** (8 ghante ki shift + 1).
5. **Configure DHCP options:** **Yes, configure now**.
6. **Router (default gateway):** `192.168.0.1` → Add.
7. **Domain name and DNS servers:** parent domain `asnetworkzone.com`; DNS server add karein. Domain name se **Resolve** nahi hua kyun ke hum **workgroup** mein hain, is liye instructor ne **server ka naam** likh kar Resolve kiya, ya seedha IP (`192.168.0.103`) likh dein → Add.
8. **WINS servers:** chhor dein (aaj koi WINS use nahi karta).
9. **Activate scope:** **Yes, activate now** (ya baad mein, agar task mein aisa likha ho).
10. Finish. **Inactive** scope par **laal neeche wala arrow** hota hai; right-click → **Activate** se chalu karein.

## Part 12 — Lab: client se test (aur VMware ka masla)

1. Doosri VM par: `ncpa.cpl` → adapter → IPv4 → **Obtain an IP address automatically** (aur DNS bhi automatically) → OK.
2. Adapter par double-click → **Details**.

**Class mein masla:** client ko `192.168.126.128` mila, jo hamare scope se **nahi** tha. Yeh Host-only network par **VMware ke apne DHCP** se aaya.

**Hal (host PC par):** VMware Workstation → **Edit** → **Virtual Network Editor** → **Change Settings** (admin) → **VMnet1** (Host-only) chunein → **"Use local DHCP service to distribute IP address to VMs" untick** → Apply → OK.
(VMnet0 = Bridged, VMnet1 = Host-only, VMnet8 = NAT.)

3. Client par network adapter **disable phir enable** karein (ya `ipconfig /release` aur `ipconfig /renew`).
4. Ab Details mein `192.168.0.21` aata hai: excluded `.1–.20` ke baad pehla khaali address. Saath mein lease obtained/expires (9 ghante baad), gateway, **DHCP server** aur **DNS server** bhi.
5. Server par: scope → **Address Leases** mein har woh device hai jise IP mila (naam, IP, MAC, expiry).

### Kaam ki commands (CMD/PowerShell **as administrator**)

| Command | Kya karti hai |
| --- | --- |
| `ipconfig` | IP, mask, gateway dikhati hai |
| `ipconfig /all` | Poori tafseel: MAC, DHCP enabled, DHCP server, DNS, lease obtained/expires |
| `ipconfig /release` | Mojooda IP DHCP ko wapas karti hai |
| `ipconfig /renew` | DHCP se dobara IP maangti hai |

## Part 13 — Lab: reservations

**Reservation** = "yeh device (**MAC address** se) hamesha **yahi** IP le". Boss ke PC, printers, print servers, management devices ke liye. Inhein foran IP milta hai aur kabhi "larna" nahi parta, chahe pool bhar jaye.

- **Tareeqa 1:** Address Leases → device par right-click → **Add to Reservation** (mojooda IP hi reserve hota hai).
- **Tareeqa 2:** Reservations → **New Reservation** → naam (ya CTASK), IP (class: `192.168.0.35`), **MAC address** (lease ki Properties se copy karein), description → supported types **Both** (DHCP aur BOOTP; BOOTP 2000 se pehle ka DHCP ka purana roop hai) → Add.
- Bani hui reservation ka IP edit nahi hota: **delete** karke nayi banayein.
- Client par: `ipconfig /release` phir `ipconfig /renew` → ab `192.168.0.35` milta hai.

## Part 14 — Lab: scope options

Scope Options dikhate hain DHCP clients ko kya batata hai. Abhi: **003 Router** aur **006 DNS Servers** (aur domain mein aane par **015 DNS Domain Name**; hamare workgroup mein yeh nahi gaya).

Aur add karne ke liye: **Scope Options** par right-click → **Configure Options**. Class mein instructor ne **Time Server** option tick kiya aur server ka naam likh kar → Resolve → Add → OK kiya, taake clients ko pata chale time kahan se lena hai.*

- **Scope options** ek scope par lagte hain; **Server options** server ke **sab** scopes par.
- Aage Active Directory mein **Group Policy** time jaisi cheezein set karne ka behtar tareeqa hogi.

## Part 15 — Lab: filters (Allow aur Deny)

Filters **MAC address** se tay karte hain **kaun se devices** ko IP mile. (Misaal: aise rishtedar jinhein ghar bulana na chahein: inkaar nahi karte, bas bahane bana lete hain.)

- **Deny list:** **Deny** par right-click → **Enable**, phir **New Filter** → na-pasand device ka MAC add karein. Us device ko is server se IP **nahi** milega.*
- **Allow list:** **Allow** enable karein aur company ke **har** device ka MAC add karein (apni **asset inventory** se). Phir **sirf** unhi devices ko IP milega; kisi aur ko nahi.
- Waqt ki had wala koi "guest" filter nahi; guests ke liye chhoti lease wala alag scope banayein.
- *(Izafi: user phir bhi haath se static IP daal sakta hai, is liye filter ek control hai, poori security nahi. Asal hifazat switch port security / 802.1X se hoti hai.)*

## Part 16 — Lab: backup aur restore

- **Backup:** **server ke naam** par right-click → **Backup**. Default folder: `C:\Windows\System32\dhcp\backup`. Doosri drive (D:, E:) ya NAS/SAN path bhi chun sakte hain. *(Izafi: Windows har 60 minute mein usi folder mein DHCP database ka khud backup bhi leta hai.)*
- **Restore:** server par right-click → **Restore** → backup folder chunein. Windows batata hai ke **DHCP service ruk kar dobara chalegi**, is liye yeh risk tabhi lein jab mumkin ho (aur approval ke saath).
- Class ka demo: ek reservation aur ek scope option "ghalti se" delete kiye, phir **restore** kiya. Dono wapas aa gaye.

## Part 17 — Lab: superscope aur multicast scope

**Doosra scope:** class mein **ASNetworkZone Prod** banaya, range `192.168.1.1 – 192.168.1.254`, lease 9 ghante, koi options nahi.

**Superscope (interview ka sawal):** IPv4 par right-click → **New Superscope** → naam (class: `ASNetworkZone_IP`) → **Ctrl+click** se scopes chunein (kam az kam do) → Finish. Superscope **scopes ka group** hai; manage karna aasaan. *(Izafi: is ka asal technical istemal tab hai jab **ek physical network par do ya zyada subnets** chal rahe hon ("multinets"), taake ek DHCP server dono se address de sake.)*

**Multicast scope (interview ka sawal):** IPv4 par right-click → **New Multicast Scope**. Yeh multicasting use karne wali applications/devices ko **Class D** multicast addresses (`224.0.0.0 – 239.255.255.255`) deta hai. Companies mein kam hota hai; interview ke liye jaan lein. (Class mein banaya nahi.)

**Teen scope types yaad rakhein:** **scope**, **superscope**, **multicast scope**.

## Part 18 — Homework lab: do DHCP servers

- **Doosra server** lein, DHCP install karein, aur addresses Part 5 ki tarah baantein (80/20 ya slide ka /23 design).
- **Teen machines** chahiye: Server 01, Server 02 aur ek **client**.
- Ek server band karein (ya us ki DHCP service rokein); client par `ipconfig /release` + `/renew` chalayein (ya adapter disable/enable) aur dekhein ke ab **doosra** server IP de raha hai (`ipconfig /all` → **DHCP Server** wali line).
- Hamari VMs ke liye step-by-step guide: [Lab: aap ke VMware servers par DHCP](Lab-DHCP-Split-Scope-ur.md).

## Career aur kaam ki baatein

- **Parha kar seekhein:** instructor students (jaise Sarfaraz) se topics samjhwate hain: is se dosti barhti hai, aur koi cheez master karni ho to use parhayein. Woh khud ittefaq se trainer bane: classmates baar baar unhi se samjhne aate the.
- **Data center series:** instructor YouTube par data centers par series bana rahe hain (server room vs data center, Tier 1/2/3, cloud ka asar). Is hafte woh ek **Nutanix** project mein masroof the (Prism Central, AHV hosts ki patching, DR drill).
- **Question of the Day:** **ASNetworkZone** YouTube channel ke **Posts** section mein roz ka quiz hai (VMware, cloud, networking) wazahat ke saath. Kam az kam ek din chhor kar zaroor karein.
- **VM tip:** roz Bridged par chalne wali VMs updates kheenchti rehti hain; practice ke liye Host-only use karein aur saaf image ki copy rakhein.

## Dobara check karne wali baatein (exam vs class)

Class (ya meri raw notes) ki kuch baatein aasaan karke kahi gayi, ya zabaan phisal gayi. Sahi version seekhein. Yeh meri apni maloomat se hain, nayi talaash se nahi, is liye Microsoft Learn ya RFCs se tasdeeq kar lein.

| Class / raw notes mein | Asal mein |
| --- | --- |
| "DHCP version 2008–2025 = 6.0" | "DHCP 6.0" naam ka koi product version nahi. **Windows Server 2008** se DHCP Server role **do protocols** support karta hai: **DHCPv4 (IPv4 ke liye) aur DHCPv6 (IPv6 ke liye)**, isi liye console mein dono nazar aate hain. Achha interview jawab: "Windows Server 2008 aur baad wale DHCPv4 aur DHCPv6 support karte hain." |
| Anycast sirf IPv6 mein; IPv6 mein "shayad" broadcast bhi hai | **IPv6 mein broadcast bilkul nahi**; us ki jagah **multicast** hai. Anycast **IPv6** mein baqaida address type hai; IPv4 mein routing ke tareeqon se hota hai (maslan public DNS servers), alag address class nahi. |
| Anycast = baat ka bil-wasta pohnchna (trainer Sarfaraz ko bataye, woh sab ko) | Anycast = **kai devices ka ek hi address**; packet **sab se qareeb** wale ko jata hai. Behtar misaal: helpline number jo qareebi branch se jod de. "Baat aage pohnchana" wali misaal **relay** se zyada milti hai. |
| Lease table: Min 1 / 0 / 0; Default 8 din; Max 59 / 23 / 999 (aur ek baar "35 din") | Minimum **1 minute**; default **8 din**; maximum **999 din 23 ghante 59 minute** (Part 8 dekhein). "35" zabaan ka phisalna tha. |
| 1 minute lease = device har minute maangega | Qareeb qareeb: client lease ke **50%** par **renew** karta hai, to 1 minute par taqreeban har 30 second. Dono soorat mein: bohat zyada traffic. |
| 8 bits = taqreeban 255, minus 1 = 254 hosts | 8 bits = **256** values (0–255). Minus **2** (network `.0` aur broadcast `.255`) = **254** usable hosts. |
| CIDR = "Class slash Inter-Domain ID" | **CIDR = Classless Inter-Domain Routing.** |
| 200 users ke liye Class C best practice | `/24` (254 hosts) theek hai, lekin aaj networks **CIDR** se naape jaate hain, classes se nahi. Classes (A/B/C) purani hain; `192.168.x.x` bas ek **private** range hai. |
| /23 ka mask bola gaya: "255.255.255.254" | /23 ka mask **`255.255.254.0`** hai (slide sahi hai). |
| Slide: Server01 scope `192.168.0.1–100` + `192.168.1.1–100`; Server02 `0.101–254` + `1.101–254` | Windows mein yeh **ek /23 scope** (`192.168.0.1–192.168.1.254`) hai jo **exclusions** se baanta jata hai; aur `.0.1` (gateway), `.0.2` aur `.1.2` (servers ke apne IPs) **exclude** karna zaroori hai. Part 5 ka durust table dekhein. |
| Router se jude do subnets par do servers ek doosre ke clients ko serve karenge | Broadcast **router paar nahi karta**. Router mein DHCP servers ki taraf **DHCP relay agent / IP helper** chahiye, aur failure cover karne ke liye har server par doosre subnet ka scope bhi. |
| Do DHCP servers sync karne ke liye failover **cluster** chahiye | **Windows Server 2012** se **DHCP Failover** hai: do DHCP servers same scope share karte hain aur leases sync karte hain, **Load Balance** (maslan 50/50) ya **Hot Standby** mode mein, Windows Failover Clustering ke **baghair**. Clustering ek aur (purana, bhaari) tareeqa hai. Jab dono na hon to 80/20 split scope purana tareeqa hai. |
| NTP = "Network Tie Protocol"; DHCP clients ko time zone deta hai | **NTP = Network Time Protocol.** DHCP option sirf batata hai time server **kahan** hai (option **004 Time Server** / **042 NTP Servers**). Yeh **time zone** set nahi karta. Windows PCs aksar ise ignore karte hain: domain mein woh domain controllers se time lete hain. |
| Add Roles and Features ko "add VLAN feature" bola gaya | Sahi naam **Add Roles and Features** hai. |
| `dhcpmgmt.msc`: MSC = "Microsoft Services Console" | `.msc` = **Microsoft Management Console** snap-in. |
| Scope activate karna use "authorize" karta hai | **Activate** = scope IP dena shuru kare. **Authorize** alag hai: Active Directory domain mein DHCP **server** ko chalne se pehle **AD mein authorize** karna parta hai (rogue DHCP servers rokne ke liye). Workgroup mein authorization nahi chahiye. |
| Deny filter: "connect ho bhi jaye to DHCP IP de dega" | **Deny** list wale MAC ko IP **nahi** milega. (Zabaan phisli.) |
| VLAN number VLAN ka "port number" hai; default mein sab ports "VLAN 0" mein | Yeh **VLAN ID** (1–4094) hai, port number nahi. Zyada tar switches par shuru mein sab ports **VLAN 1** (default VLAN) mein hote hain. |
| Superscope bas management ke liye scopes ka group | Sahi, aur is ka asal technical maqsad **ek physical network par kai subnets** (multinets) serve karna hai. |
| Multicast range "224.0.0.0 se 239.254.200" (bola gaya) | Class D multicast **`224.0.0.0 – 239.255.255.255`** hai. |
| Console mein DHCP "IP version 4 aur IP address" | Server ke neeche **IPv4** aur **IPv6** hote hain. |

**Jo sahi parhaya gaya:** DHCP server = UDP **67**, client = UDP **68**; default lease **8 din**; scope = IP range; exclusions; reservation ke liye **MAC address**; backup path `C:\Windows\System32\dhcp\backup`; restore DHCP service restart karta hai; VMware VMnet0/1/8 = Bridged/Host-only/NAT.

## Summary

Day 6 DHCP par tha, woh server jo khud-ba-khud IP address deta hai.

- **Communication ki qismein:** unicast (ek se ek), multicast (ek se group), broadcast (ek se sab, sirf IPv4), anycast (ek se qareeb tareen, IPv6). Baghair IP wala device DHCP dhoondne ke liye **broadcast** karta hai.
- **DHCP:** Dynamic Host Configuration Protocol. **Client** service har OS mein hai; **server** role aap install karte hain. Server UDP **67**, client UDP **68**. IP + mask + gateway + DNS + domain name (+ chahein to time server) deta hai.
- **Scope:** IP range. `/24` = 254 usable hosts; CIDR = slash tareeqa. Broadcast kam karne aur servers ko users se alag rakhne ke liye **kai scopes** (har department/VLAN ka) banayein.
- **Redundancy:** ek hi network ki **overlap na karne wali** ranges ke saath do DHCP servers: **80/20 rule** (70/30, 60/40, 50/50 bhi theek), ya bare subnets (/23). Ek server mare to leases chalti rehti hain. DHCP Failover (2012+) ya clustering = high availability.
- **Switches:** L2 = MAC, L3 = IP + routing; managed switches VLAN aur port security dete hain.
- **Zarooriyat:** server OS/managed switch/router, static IP, gateway, DNS, domain name, IP range (network team), admin access, reboot approval. Info missing → network team ko email, task mein attach.
- **Lease:** static = permanent, dynamic = lease. Min 1 minute, default 8 din, max 999 d 23 h 59 m. Shift + thora extra (maslan 9 ghante).
- **Lab:** Add Roles and Features → DHCP Server → `dhcpmgmt.msc` → New Scope (naam/CTASK, range, exclusions, lease, router 003, DNS 006, activate). **VMnet1** par VMware ka DHCP band. `ipconfig /all`, `/release`, `/renew` se test. Phir reservations (MAC), scope options, Allow/Deny filters, backup/restore, superscope, multicast scope.

## Flashcards

Jawab wala column chhupa kar khud ko test karein. Jawab exam ke sahi hisaab se hain.

| # | Sawal | Jawab |
| --- | --- | --- |
| 1 | DHCP ki full form? | Dynamic Host Configuration Protocol |
| 2 | DHCP ka asal kaam kya hai? | Devices ko automatically IP address (aur gateway, DNS jaisi settings) dena |
| 3 | Communication ki chaar qismein batayein | Unicast, multicast, broadcast, anycast |
| 4 | Unicast ka matlab? | Ek bhejne wala, ek lene wala (one-to-one) |
| 5 | Multicast ka matlab? | Ek bhejne wala, ek chuna hua group (jaise class) |
| 6 | Broadcast ka matlab? | Ek bhejne wala, network par sab ko (jaise loudspeaker ya FM radio) |
| 7 | Anycast ka matlab? | Ek address kai devices ka; packet sab se qareeb wale ko jata hai |
| 8 | Kis IP version mein broadcast nahi hota? | IPv6 (us ki jagah multicast use hota hai) |
| 9 | Naya device network par broadcast kyun karta hai? | Us ke paas IP nahi aur use pata nahi DHCP server kaun hai |
| 10 | Device ka IP ke liye broadcast rokne ke do tareeqe? | Haath se static IP dein, ya network par DHCP server lagayein |
| 11 | DHCP Client service kahan hai, kya install karni parti hai? | Har OS mein built-in (`services.msc` → DHCP Client); install nahi karni |
| 12 | DHCP kaun se ports use karta hai? | Server UDP 67, client UDP 68 |
| 13 | DHCP jawab na de to Windows khud ko kaun sa address deta hai? | APIPA: `169.254.x.x` |
| 14 | IP ke ilawa DHCP clients ko kya deta hai? | Subnet mask, default gateway, DNS server(s), domain name (chahein to time server) |
| 15 | NTP ki full form? | Network Time Protocol |
| 16 | Scope kya hai? | IP addresses ki range jo DHCP server baant-ta hai |
| 17 | 192.168.0.0/24 mein network ID aur host ID kitne bits? | 24 bits network ID, 8 bits host ID |
| 18 | /24 mein kitne usable hosts, aur kyun? | 254: 256 mein se network (.0) aur broadcast (.255) nikal kar |
| 19 | CIDR ki full form? | Classless Inter-Domain Routing (slash wala tareeqa, jaise /24) |
| 20 | /24 aur /23 ka subnet mask? | /24 = 255.255.255.0; /23 = 255.255.254.0 |
| 21 | Company mein kai scopes kyun banate hain? | Kam broadcast, servers users se alag, har department/VLAN ka scope, aasaan management |
| 22 | VLAN kaun banata hai aur us ka DHCP scope kaun? | Network team switches par VLAN banati hai; server team har VLAN ke subnet ka scope banati hai |
| 23 | 80/20 golden rule kya hai? | Ek network ke addresses baantein: 80% Server 01 par, 20% Server 02 par, overlap ke baghair |
| 24 | Kya 80/20 fixed hai? | Nahi: 70/30, 60/40 ya 50/50 bhi theek hain |
| 25 | Windows mein do servers ek scope kaise baant-te hain? | Dono par same scope banayein aur exclusions se har ek sirf apna hissa de |
| 26 | DHCP server 11:30 par crash ho to kis par asar? | Sirf un devices par jinhein crash ke baad naya IP chahiye; lease wale chalte rehte hain |
| 27 | Subnets ke paar DHCP ke liye router ko kya chahiye? | DHCP relay agent (IP helper), kyun ke broadcast router paar nahi karta |
| 28 | Cluster ke baghair do DHCP servers ko kaun sa feature sync karta hai? | DHCP Failover (Windows Server 2012+): Load Balance ya Hot Standby |
| 29 | L2 aur L3 switch mein farq? | L2 ek network mein MAC address se switch karta hai; L3 IP se routing bhi karta hai |
| 30 | Managed aur unmanaged switch? | Unmanaged = lagao aur chalao, koi setting nahi; managed = configure ho sakta hai (VLAN, port security, STP) |
| 31 | Kaun se teen devices DHCP server ban sakte hain? | Server OS (Windows/Linux), managed L2/L3 switch, router |
| 32 | DHCP install se pehle zarooriyat? | Static IP, gateway, DNS IP(s), domain name, network team se IP range, admin access, reboot approval |
| 33 | Change task mein info missing ho to kya karein? | Foran network team ko email (change number ke saath), email task mein attach, phir follow-up |
| 34 | Static aur dynamic IP? | Static = haath se, permanent; dynamic = DHCP se, temporary (lease par) |
| 35 | Windows DHCP mein minimum, default aur maximum lease? | Min 1 minute; default 8 din; max 999 din 23 ghante 59 minute |
| 36 | Lease time ke liye instructor ki best practice? | Shift ke barabar plus thora extra, maslan 8 ghante ki shift ke liye 9 ghante |
| 37 | Client lease renew kab karta hai? | Lease ke 50% waqt par (phir 87.5% par) |
| 38 | DORA ke chaar steps? | Discover, Offer, Request, Acknowledge |
| 39 | DHCP console ki run command? | `dhcpmgmt.msc` |
| 40 | Windows Server 2008+ kaun se DHCP protocols support karta hai? | DHCPv4 aur DHCPv6 |
| 41 | Exclusions kya hain? | Scope ke andar woh IPs jo DHCP na de (gateway, servers, printers) |
| 42 | Scope activate aur server authorize mein farq? | Activate = scope IP dena shuru kare; authorize = Active Directory mein DHCP server ko ijazat (sirf domain mein) |
| 43 | VMware lab mein client ko 192.168.126.x mila. Kyun aur hal? | VMnet1 par VMware ka apna DHCP; Virtual Network Editor mein 'Use local DHCP service' untick karein |
| 44 | IP wapas dene aur naya lene ki commands? | `ipconfig /release`, phir `ipconfig /renew` |
| 45 | DHCP server aur lease ka waqt dekhne ki command? | `ipconfig /all` |
| 46 | Reservation kya hai aur kya chahiye? | Ek device ko hamesha same IP; device ka MAC address chahiye |
| 47 | Router, DNS aur domain name ke scope option numbers? | 003 Router, 006 DNS Servers, 015 DNS Domain Name |
| 48 | Deny aur Allow filter? | Deny = list wale MACs ko IP nahi; Allow = sirf list wale MACs ko IP |
| 49 | DHCP backup ka default folder? | `C:\Windows\System32\dhcp\backup` |
| 50 | DHCP restore ke dauran kya hota hai? | DHCP service ruk kar dobara start hoti hai |
| 51 | Superscope kya hai? | Scopes ka group jo saath manage ho (ek physical network par kai subnets ke liye) |
| 52 | Multicast scope kya hai aur kaun si range? | Multicast apps/devices ka scope; Class D 224.0.0.0 – 239.255.255.255 |
| 53 | VMware VMnet0, VMnet1, VMnet8? | Bridged, Host-only, NAT |

## Agli class

- Instructor kitaab dekh kar tay karenge aage kya hai; DHCP ke kuch aur buniyaadi topics baqi hain.
- **DHCP failover** **clustering** chapter ke saath aayega; **Active Directory** (sites, Group Policy) baad mein aayegi, aur tab domain mein DNS/DHCP dobara dekhe jayenge.
- **Homework:** DHCP lab khud karein (install, exclusions wala scope, client se test, reservation, filter, backup/restore, superscope), phir do servers wala test: [Lab: aap ke VMware servers par DHCP](Lab-DHCP-Split-Scope-ur.md).
