# Wintel Day 05 — Class Notes (11/29/26)

Nov 29, 2026 · @khalid

**Lecture video:** abhi add nahi hui.

**Zabaan (Language):** [English](Wintel-day-05-11-29-26.md) | Roman Urdu

> **Note:** Button aur menu ke naam English mein hi likhe gaye hain, kyun ke screen par aap ko English mein hi nazar aayenge.

## Class ka overview

Day 5 mein hamara pehla asli server role shuru hua: **DNS (Domain Name System)**. Pehla hissa theory tha: DNS kyun zaroori hai, DNS se pehle computers ek doosre ko kaise dhoondte the (hosts file, BIND aur WINS), DNS Windows Server 2000 se aaj tak kaise badla, zones, resource records aur top-level domains. Doosra hissa teenon servers par lab thi: Server 2019 ko **primary** DNS server banaya, forward aur reverse lookup zones aur A/PTR records banaye, `nslookup` se test kiya, zone transfers allow kiye, Server 2022 ko **secondary** aur Server 2025 ko **stub** DNS server banaya, aur aakhir mein zone ko **DNSSEC** se secure kiya. Class Vergank Panchal ne Urdu/Hindi mein parhayi; yeh notes topic ke hisaab se tarteeb diye gaye hain.

**Instructor ki baat:** DNS **core server** hai. Kisi bhi company mein yeh sab se pehla server banta hai aur sab se aakhir mein hat-ta hai. Baqi har role is par depend karta hai, is liye apni CV mein "DNS mein achha hoon" zaroor likhein.

**Aasaan alfaaz mein:** DNS network ki phone book hai. Insaan **naam** yaad rakhte hain; computers **IP address** se baat karte hain. DNS ek ko doosre mein badalta hai.

## Teacher ka outline (class handout)

Instructor ne ek page ka outline (**DNS.txt**) aur slides (**Name Resolver.pdf**) share kiye. Yeh outline saaf karke neeche hai; har cheez agle parts mein samjhai gayi hai.

- **Purane servers ke updates:** SP1 → SP2 → "SP2 R2" (Part 4)
- **Name resolvers:** hosts file, BIND (Unix), WINS, phir DNS (Parts 2–4)
- **DNS ki tareekh:** Windows Server 2000 (WINS + DNS) → 2003 → 2008 → 2012 (Part 4)
- **DNS ke faide:** open standard*, centralized management, core server, top-level domains (.com, .co.in, .co.us, .edu, .org, .gov, .mil, .net, .ac*) (Parts 6–7)
- **Zones:** FLZ (forward lookup zone) = name → IP; RLZ (reverse lookup zone) = IP → name; conditional forwarders (2008*); DNS security / Trust Points: ZSK, KSK, NSEC (2012*) (Parts 8–10)
  - Name = CN (computer name), DN (domain name), FQDN = CN + DN, maslan `System01.ASNetworkZone.com`
- **"Sub zones" (zone types):** primary (read/write), secondary (read-only), stub (read-only; NS, SOA, A records; 2003), aur slides se **AD-integrated** (Part 9)
- **Resource records:** A (IPv4), AAAA (IPv6), PTR, Alias/CNAME, MX, SRV (Part 8)
- **DNS ki zarooriyat:** server OS, admin access, domain name (LAN par koi bhi naam), IP address (Part 11)

\* Star wali cheezein *Dobara check karne wali baatein* mein durust ki gayi hain. Outline mein "open source" likha hai; slides khud **open standard** kehti hain, jo sahi lafz hai.

**Name resolver kya hai?** (slides se) Ek system ya service jo insaan ke parhne wale **naamon** ko machine ke **addresses** mein badalti hai, aur ulta bhi: name → IP ya IP → name. Slides teen qismein batati hain: **BIND, WINS aur DNS** (hosts file in sab se pehle thi).

Slides ke agenda mein **"About DNS Query"** bhi hai, lekin woh slide PDF mein nahi thi aur aaj parhaya bhi nahi gaya. Agli kisi class mein aayega.

## Part 1 — DNS kyun zaroori hai

DNS ki zaroorat taqreeban har jagah hai:

- **Website kholna**, jaise google.com: aap ke computer ko pehle google.com ka IP dhoondna parta hai.
- **Active Directory (AD) mein login:** clients domain controllers ko DNS ke zariye dhoondte hain.
- **Doosre roles** jaise **DHCP** aur **WDS** (Windows Deployment Services), aur non-Microsoft systems jaise **VMware ESXi / vCenter** aur **Linux servers**, sab ko chalta hua DNS chahiye.
- **Cloud:** AWS par DNS service ka naam **Route 53** hai, kyun ke DNS **port 53** par kaam karta hai. Google aur Microsoft ke cloud ki apni DNS services hain.
- **Web hosting:** hosting companies (GoDaddy, Hostinger waghera) aap ko "name resolver" dikhati hain. Us ke peeche DNS hi hai.

**"DNS admin" kaun hai?** Woh banda jis ke paas log aate hain jab "website live karni hai", ya "application IP se chal rahi hai, naam se nahi". Jab network down hota hai to pehla sawal aksar yehi hota hai: "DNS theek hai?" DNS admin ki chhoti si ghalti poori company ko down kar sakti hai.

DNS server *chalane* ke liye aam tor par sirf **Windows Server** aur **Linux** use hote hain. Baqi sab (phones, printers, laptops) DNS ko sirf *use* karte hain.

Instructor ke mutabiq DNS is course ka sab se **aasaan** role hai samajhne aur lab mein banane ke liye, aur sab se dilchasp bhi.

## Part 2 — DNS se pehle: hosts file

Sab se pehla "name resolver" ek saada text file thi jis ka naam **hosts** hai. Yeh aaj bhi har OS mein hai: Windows, Linux, phones, yahan tak ke hypervisors mein bhi.

### Kahan hai? (interview ka sawal!)

`C:\Windows\System32\drivers\etc\hosts`

Interview mein yeh path aksar poocha jaata hai, aur **SAM file** ka path bhi jo hum ne users banate waqt dekha tha (`C:\Windows\System32\config\SAM`). Dono apni notebook mein likhein aur un ke gird box bana dein taake jaldi mil jayen.

### Andar kya hai

- Yeh saada Notepad file hai. Jo line **#** se shuru ho woh **comment** hai (insaanon ke liye note; Windows usay ignore karta hai).
- Har entry aisi hoti hai: **IP address**, phir **Tab**, phir **computer ka naam**. Maslan:

```
192.168.0.12    system02
192.168.0.13    system03
```

### Admins isay kaise use karte the (2000 se pehle)

1. Normal rights ke saath `etc` folder mein seedha save nahi hota, is liye instructor ne file ko Desktop par **copy** kiya, wahan edit kiya aur save kiya.
2. Har computer par **purani file ka naam badal kar** `hosts_old` karo (purani file kabhi delete mat karo!) aur nayi file us ki jagah paste karo.
3. Yeh company ke **har** computer par karo: servers aur clients dono.
4. Purane zamane mein ISPs bhi saari websites ki ek bari hosts file dete the. Admins usay (aahista dial-up par) download karte, apni entries merge karte, aur taqreeban har **15–20 din** baad saare computers par copy karte. Offices ke darmiyan files **floppy** par courier hoti thin.

### Masla

- **Koi centralized management nahi.** Push karne ka koi script nahi tha; har PC tak paidal jana parta tha.
- 200–250 computers par taqreeban **ek hafta** lagta, aur jaise hi 5 naye computers aate, phir se shuru.

## Part 3 — BIND aur WINS: agla qadam

### BIND (Unix)

- **BIND** (Berkeley Internet Name Domain) **Unix** par chalta hai. Slides ke mutabiq yeh **University of California, Berkeley** mein **1980s** ke shuru mein design hua; aaj ka version **BIND 9** pehli baar **2000** mein aaya.
- Idea: updated hosts maloomat **ek BIND server** par rakho, aur har computer ko us server ka IP de do. Computers apni file rakhne ki bajaye BIND se poochte hain. Har PC tak jaane ki zaroorat khatam.
- Kharabi: **Unix administrators** chahiye jo kam milte the aur mehnge the. Teen shifts (chhutti ke backup samet) ke liye taqreeban 4–5 chahiye. Unix commands Linux se mushkil hain.

### WINS (Microsoft)

- **WINS** (Windows Internet Name Service) Microsoft ka muqabla tha: ek Windows server jis par WINS service chalti aur hosts jaisi file us ke saath lagi hoti. Instructor ne is file ko "LAN Manager" file kaha (asal naam **LMHOSTS** hai; *Dobara check karne wali baatein* dekhein). Slides bhi yehi kehti hain: WINS Windows par chalta hai aur **LMHOSTS** file se name → IP resolve karta hai.

### Dono ka bara masla: kai sites

Companies ko **triangle** se dikhate hain (organization/domain). Us ke andar **sites** hoti hain: mukhtalif jagahon par offices, maslan New Jersey mein head office aur branches.

- WINS ya BIND ke saath har site ko **apna server** aur **apne admins** chahiye the.
- Mukhtalif sites ke servers **aapas mein baat nahi karte** the. Har ek sirf apni site ke andar naam resolve karta tha.
- Ek site ka update doosri site tak bhejne ke liye file courier hoti thi (floppy par, jo kabhi kabhi doosre PC par chalti bhi nahi thi).

Instructor ne kaha ke WINS aur BIND aaj hamare kaam ke nahi, aur DNS ne in ki jagah le li. (Aadha sach hai; *Dobara check karne wali baatein* dekhein.)

## Part 4 — DNS aata hai: naam aur tareekh

### DNS ki full form

Log "Domain Naming Service", "Domain Naming Server" ya "Domain Naming System" kehte hain. Official naam **Domain Name System** hai. Instructor ke hisaab se teen alfaaz ka istemal:

- **System:** woh tareeqa/mechanism jo aap ke infrastructure ke liye naam resolve karta hai.
- **Server:** woh computer jis par aap ne DNS install kiya.
- **Service:** us server par chalne wali DNS service, jisay aap us ke console se manage karte ho.

Official tor par samjhate waqt **Domain Name System** kahein.

### Windows Server versions mein DNS (jaisa class mein bataya)

| Version | Instructor ke mutabiq naya kya tha |
| --- | --- |
| **Windows Server 2000** | DNS **WINS ke saath** aaya. Microsoft ne risk nahi liya: aap WINS chala sakte the aur usi server par DNS try kar sakte the. |
| **2003** | WINS aur DNS dono. Naya zone type: **stub zone**. |
| **2008** | Naya: **conditional forwarders**. |
| **2012** | Naya: **DNSSEC** (DNS security). |
| **2012 → 2025** | Sirf bug/vulnerability fixes. Agar 2012 par DNS bana sakte ho to 2022 ya 2025 par bhi bilkul waise hi. |

(In mein se kuch saal bilkul sahi nahi; *Dobara check karne wali baatein* dekhein.)

### Service packs, R2 aur builds

- Purane servers (NT, 2000) ko **Service Pack 1, 2, 3…** updates milte the.
- 2003 se Microsoft ne **R2** ("Release 2") versions bhi nikale jin mein naye features the (2003 R2, 2008 R2, 2012 R2).
- Aaj service packs nahi hote. Hum **versions/builds** ki baat karte hain. Dekhne ke liye **`winver`** (Win+R) likhein: instructor ke Windows 11 par **25H2** aaya; Server 2019 lab VM par **1809** (taqreeban 2018 ki ISO; purani hai lekin lab ke liye theek).

### Companies ek version peeche kyun rehti hain ("N-1")

- Bilkul naye version mein bugs ya security holes ho sakte hain, aur vendor ko theek karne mein hafte lag sakte hain. Is dauran nuqsaan company uthati hai.
- **Asli waqia:** network team ne firewalls upgrade kiye. Usi waqt Apple ne phone update bheja. Dono compatible nahi the: Apple devices company ke Wi-Fi se connect nahi ho rahe the. Firewall rollback se bhi faida nahi hua; phone sirf thore waqt ke andar rollback ho sakta hai. Apple ka fix aane mein taqreeban **15 din** lage.
- **Sabaq:** naye versions **test environment** mein seekho, lekin test kiye baghair **production** mein mat chalao.

### Companies nayi cheezein kaise test karti hain: POC

Koi product khareedne ya role deploy karne se pehle companies **POC (proof of concept)** karti hain: vendor/OEM usay install karke ek hafte se taqreeban do mahine tak demo deta hai, aksar **muft**. Agar sab theek chale to production mein aa jaata hai. Warna company mana kar deti hai aur vendor software uninstall kar deta hai (aur hardware bhi wapas le jaata hai).

## Part 5 — DNS aur security

- Company par zyada tar attacks (virus, hackers) **DNS** par hote hain. Security courses mein "DNS attacks" aam tor par **pehla chapter** hota hai.
- **Wajah:** DNS server mein company ki poori **inventory** hoti hai: har server ka naam aur IP. Attacker ko yeh mil jaye to passwords nahi milte, lekin pata chal jaata hai ke agla attack kahan karna hai.
- Isi liye DNS ko bohat security updates mile, aur isi liye hum lab mein apna zone secure karenge (DNSSEC, Part 15).

## Part 6 — DNS ki tarteeb

### Chhota vs bara environment

- DNS har size ke liye hai: **ek site** par 5, 500 ya 500,000 computers.
- **Bara environment** **sites** (geographic locations) ki tadaad se naapa jaata hai, devices ki tadaad se nahi. 500 devices jo kai shehron mein phaile hon, woh "bara" hai.
- Company ke **kai domains** bhi ho sakte hain, maslan group of companies (pharmacy, hotels, travel, IT), har ek ka apna domain.

### DNS ke khaas faide (class se)

1. **Open service** (neeche "open source" wali correction dekhein). Windows par aap source code nahi badal sakte; Microsoft ne aap ke liye customize kar diya. Linux (BIND) par source milta hai aur customize kar sakte ho.
2. **Centralized management.** Head office mein, jahan primary DNS server hai, ek **DNS admin** rakho. Doosri sites par bhi DNS servers hote hain, lekin wahan unhein install karne ke liye sirf aam **Windows admins** chahiye; saari changes markaz se hoti hain.
   - **DNS admin** sirf core DNS par kaam karta hai. **Windows admin** har role ka thora thora jaanta hai (AD, DHCP, VPN, RDP, DNS…). Jitne zyada roles mein mahir hoge, utni zyada naukri ke mauqe.
3. **Core server.** DNS ke baghair koi doosra server deploy nahi ho sakta, website bhi nahi chal sakti.

### Primary aur secondary servers

- **Pehla** DNS server **primary** hota hai (read **aur** write). Saari entries wahin banti hain.
- Baqi har DNS server **secondary** hai (**read-only**). Entries primary se secondaries par **replicate** (copy) hoti hain. Yeh **ek taraf** kaam karta hai: primary → secondary.
- Dar hai ke primary crash na ho jaye? Head office mein **do** DNS servers rakho. Jis site par load zyada ho wahan aur DNS servers lagao. **Koi limit nahi**; jitne traffic ("hits") ke liye chahiye utne lagao.

### Misaal: Google aur Amazon

- Saalon pehle Delhi se google.com ki query **US** tak jaati thi, jo aahista thi.
- Ab Google ke DNS aur web servers aap ke qareeb hain (maslan **Gurgaon** mein data center, aur ISPs ke andar DNS servers), is liye query jaldi jawab paati hai.
- Google **mulk ka version** kholta hai (India mein google.co.in, US mein google.co.us…), chahe address bar mein google.com hi dikhe.
- **amazon.com** US store kholta hai (US products, USD prices). **amazon.in** India store kholta hai (Indian flag, INR prices, cash on delivery ya UPI). DNS aur local servers se companies har mulk ke liye alag business banati hain.

## Part 7 — Naam: flat names, top-level domains aur domain khareedna

### Flat names vs hierarchy

Purane name resolvers sirf **name → IP** karte the, aur naam **flat** hote the (sirf "google", ".com" ke baghair). DNS ne **hierarchy** di, **top-level domains (TLDs)** ke saath: naam ka aakhri hissa, jaise `.com`.

### Asli saat TLDs (jaisa parhaya)

| TLD | Kis ke liye |
| --- | --- |
| **.com** | Commercial companies jo business chala kar kamaati hain |
| **.edu** | Taleem (instructor ki misaal: education board ki website) |
| **.org** | Organizations |
| **.net** | Network companies |
| **.gov** | Hukoomat (government) |
| **.mil** | Fauj (military) |
| 7th: instructor ne **.ac** kaha (academic, maslan colleges) | Asal mein 7th original **.int** hai (international organizations). *Dobara check karne wali baatein* dekhein. |

**Interview tip:** "Top-level domain kya hai?" DNS interview ka aam sawal hai. DNS samjhate hue khud iska zikr karein, warna interviewer zaroor poochega.

### Aaj ke TLDs

- Ab bohat zyada hain: **.info, .biz, .xyz, .ai** (AI companies), **.io** (startups/developers), **.tech** waghera.
- **Mulk** wale domains: `.in` (India), `.us`… aur **second-level** jaise **.co.in** = India mein commercial.
- Achhi poori lists: **Wikipedia**, ya behtar **IANA**, jisay **ICANN** chalata hai (internet ke naamon aur numbers wala idara). Hosting sites bhi available TLDs dikhati hain.

### Domain name khareedna

- **Sirf lab/LAN:** jo naam chaho rakho (google.com bhi); woh sirf aap ke network mein rehta hai.
- **Public/internet:** naam kisi registrar se **khareedna** parta hai, jaise **GoDaddy** ya **Hostinger**. Bari companies firm register karte hi domain bhi khareed leti hain.
- Registrar sites batati hain naam khali hai ya nahi aur doosre options deti hain (asnetworkzone.com le liya gaya tha, to .in, .online, .tech… dikhaye). Pehle saal domain bohat sasta ho sakta hai (maslan ₹99), aam tor par ₹200–1,000 saalana. Har saal renew karna parta hai (ya 3 ya 5 saal ka ek saath).
- Naam kisi ne le rakha ho to GoDaddy ka **broker** aap ke liye owner se baat kar sakta hai (instructor ne taqreeban **₹17,000** fees dekhi).
- **whois** sites (jaise who.is) batati hain domain kab register hua aur kab expire hoga. asnetworkzone.com: **3 March 2013** ko register, **3 March 2027** ko expire. Owner ki details ab aam tor par **privacy ke liye chhupi** hoti hain.
- **Domain squatting:** kuch brokers jaise hi kisi naam ki company register hoti hai, woh domain khareed lete hain, phir company ko bohat mehnga bechte hain. Instructor ka waqia: jiostar.com domain ek student ke paas tha jis ne badle mein Jio se apni parhai ka kharcha maanga.

## Part 8 — Zones, naam aur resource records

### Do lookup zones

DNS apne database ko hisson mein baant-ta hai. Naam resolve karne ke liye do main **zones** hain:

| Zone | Kya resolve karta hai | Yaad rakhne ka tareeqa |
| --- | --- | --- |
| **Forward lookup zone** | **Name → IP** | Console mein **naam pehle** aata hai |
| **Reverse lookup zone** | **IP → name** | Console mein **IP pehle** aata hai |

Instructor ne maana ke fresher ke taur par woh interviews mein in dono ko mila dete the. DNS console dekho: list mein jo pehle aaye, wahin se shuru hota hai.

### Yahan "naam" ka matlab

- **Computer/host name** (instructor ne isay **CN** kaha): maslan `system01` ya `pc01`.
- **Domain name (DN):** maslan `asnetworkzone.com`.
- **FQDN (Fully Qualified Domain Name)** = host name + domain name: `system01.asnetworkzone.com`.

### Resource records

Hosts file mein aap "IP Tab naam" likhte the. DNS mein us ki jagah **resource records** banate ho. "Resource" = woh cheez jise hum baar baar access karte hain (zyada tar servers); "record" = us ki entry. Yeh forward aur reverse dono zones mein banate ho.

| Record | Kis kaam ka |
| --- | --- |
| **A** | Name → **IPv4** address |
| **AAAA** ("quad-A") | Name → **IPv6** address |
| **PTR** (pointer) | IP → name (reverse zone mein) |
| **CNAME** (alias) | Host ka doosra, chhota naam (nickname). Outline mein "Alias" aur "CNAME" alag likhe hain, lekin dono **ek hi record** hain (Windows mein *Alias (CNAME)*). |
| **MX** | Company ka **mail** server |
| **SRV** | **Services**: kaun sa server kaun si service kis port par deta hai. Slides mein "chat server ke liye" likha hai (chat/SIP ek istemal hai); Windows mein sab se bara kaam yeh hai ke computers **domain controllers dhoondte** hain. |
| **NS** (name server) | Is zone ko kaun se DNS servers serve karte hain |
| **SOA** (start of authority) | Zone ki main settings: primary server, admin, serial number, timers |

**Naam kyun?** Phone contacts ki tarah: number yaad nahi rakhte, naam search karte ho. Agar chaar "Sarfraz" hain to naam ke saath company ya jagah likh dete ho. Servers ke saath bhi aisa hi.

**CNAME ki misaal:** "Jagdeep Singh" naam ka banda doston ke liye "Jaggi" aur ghar mein "Jaggu" hai. Banda ek, naam kai. Lambe server naam ko bhi isi tarah chhota alias de sakte ho.

## Part 9 — Zone types: primary, secondary, stub aur conditional forwarders

Forward aur reverse lookup zones "managers" hain. In ke andar aap zone ka **type** chunte ho:

- **Primary zone:** **pehle** DNS server par banta hai. **Read aur write.** Saare records yahin bante hain.
- **Secondary zone:** har agle DNS server par. **Read-only** copy, primary se replicate hoti hai. Slides do wajahein batati hain: **redundancy** (primary band ho to bhi naam resolve hote rahein) aur **load balancing** (queries servers mein bant jaati hain).
- **Stub zone** (2003 mein naya): saare records copy karne ki bajaye sirf woh records rakhta hai jo batate hain ke zone **kin servers** ke paas hai. Stub par teen qisam ke records dikhte hain: **NS** (name servers), **SOA** (start of authority) aur DNS server(s) ka **A record**. Jawab na de sake to query primary ko bhej deta hai. Instructor ki daleel: 1,000 ki bajaye 2 records mein dhoondna tez hai, is liye stub speed ke liye bana. (Asal maqsad thora mukhtalif hai; *Dobara check karne wali baatein* dekhein.)
- **AD-integrated zone** (slides se): zone alag `.dns` file ki bajaye **Active Directory ke andar** store hota hai. Is ko AD ki **security, replication aur fault tolerance** milti hai, aur sirf isi mein **secure dynamic updates** milte hain. Isi liye hamari lab mein "Store the zone in Active Directory" greyed out tha: abhi AD nahi.
- Primary chhor nahi sakte: secondary aur stub read-only hain aur hamesha data primary se lete hain.
- Lambe faasle par replication (maslan primary Sydney mein, secondary India mein) mein waqt lagta hai, is liye replication ka schedule set karte ho. Ek minute pehle bana record shayad abhi secondary tak na pahuncha ho.

### Parent aur child domains

- Company ka **pehla** domain **root / parent** domain hota hai, maslan `a.com`.
- **Child** domain hamesha parent ka naam saath rakhta hai, surname ki tarah: `a.com` ke neeche child `b` = **`b.a.com`**; child `c` = **`c.a.com`**.
- Instructor ki misalein: Pandey khandan mein paida hone wale bachche ka surname Pandey hota hai. South Indian naamon mein aksar baap aur dada ka naam bhi hota hai (jaise *Shaktimaan* ka hero "Pandit Gangadhar Vidyadhar Mayadhar Omkarnath Shastri").
- Agar DNS par command hai to company ka **poora infrastructure** samajh sakte ho.

### Conditional forwarders

- `a.com`, `b.com` aur `c.com` ke apne apne DNS servers hain. `a.com` ki query `c.com` ke DNS server par aa jaati hai. Usay khud jawab dene ki koshish nahi karni chahiye; woh query `a.com` ke DNS server ko **redirect** kar deta hai.
- Misaal: AS Network Zone ke DNS par Systems SLA ke domain ki query aaye to mana nahi karte; systemsla.com ke DNS server ko forward kar dete hain.
- Ek student ki misaal: bank ka cheque jo apni hi branch se cash hota hai.
- Instructor ne kaha yeh **2008** mein aaya.

## Part 10 — DNSSEC: DNS ko secure karna (theory)

- Kyun ke DNS mein poori inventory hoti hai, is liye usay **DNSSEC** (DNS Security) se "secure" kiya gaya. DNS console mein yeh **Trust Points** ke naam se dikhta hai.
- Instructor ki wazahat: zone par DNSSEC on karne se resource records **encrypt** ho jaate hain, to DNS server hack karne wale ko sirf encrypted records milte hain. (DNSSEC asal mein records ko **sign** karta hai, encrypt nahi; *Dobara check karne wali baatein* dekhein.)
- Unhon ne "teen layers" bataye:
  - **ZSK** — Zone Signing Key
  - **KSK** — Key Signing Key
  - **NSEC** — unhon ne kaha yeh Microsoft ki apni layer hai, agar aap keys bhool jao to safety ke liye. (Sahi nahi; NSEC/NSEC3 ka matlab "Next Secure" hai aur yeh open standard ka hissa hai.)
- **"Torne mein hazaaron saal"?** Vendors yeh daawa karte hain, lekin automatic tools bohat tez kaam karte hain. "1,000 saal = bilkul mehfooz" mat samjho. DNSSEC sirf attack ko zyada lamba bana deta hai.

## Part 11 — DNS install karne se pehle: zarooriyat

Instructor ne apne Windows 11 PC par `services.msc` dikhaya: **DNS Client** service hai, lekin **DNS Server** service **nahi**. To aap ko chahiye:

1. **Server OS.** Windows 11 par DNS Server role install nahi ho sakta. (Linux par Linux server OS chahiye.)
2. Us server par **admin access**.
3. **Domain name.** Lab mein: kuch bhi. Public ke liye: khareeda hua naam. Hamari lab ka naam: **asnetworkzone.com**.
4. **Static IP address.** Day 4 wale IPs hi use karenge.

### Tip: alag admin account

Sab ko (hackers ko bhi) pata hai ke Windows mein **Administrator** account hota hai. Companies mein:

1. Computer Management → Local Users and Groups → Users → koi user (unhon ne *Vergank* liya) → **Properties → Member Of → Add → Advanced → Find Now** → **Administrators** chuno → OK → Apply.
2. Sign out karo, us user se sign in karo, aur Computer Management mein **Administrator → Properties** khol kar **Account is disabled** tick karo.
3. Companies kisi bande ka account promote nahi karti; woh naming convention ke saath ek **naya admin account** banati hain jo har server par same ho. (Class mein hum Administrator hi use karte rahe.)

## Part 12 — Lab: DNS Server role install karna (Server 2019 par primary)

### Lab plan

| Server | IP | Preferred DNS | Alternate DNS | DNS role |
| --- | --- | --- | --- | --- |
| Server 2019 (WinSrvAsNZ01) | 192.168.0.**101** | 192.168.0.101 (khud) | – | **Primary** |
| Server 2022 (WinSrvAsNZ02) | 192.168.0.**102** | 192.168.0.102 (khud) | 192.168.0.101 | **Secondary** |
| Server 2025 (WinSrvAsNZ03) | 192.168.0.**103** | 192.168.0.103 (khud) | 192.168.0.101 | **Stub** |

Lab domain/zone: **asnetworkzone.com**. Subnet mask 255.255.255.0 aur gateway 192.168.0.1, Day 4 jaise.

### Server 2019 par steps

1. **`winver`** se version check karo (un ka 1809 tha).
2. **DNS ko khud par set karo:** `ncpa.cpl` → LAN card → Properties → IPv4 → **Preferred DNS server = 192.168.0.101** (kal hum ne khali chhora tha ya gateway diya tha; ab yahi server DNS server *hai*) → OK → Close.
3. Check karo ke **admin** se logged in ho.
4. **Start → Server Manager** (poora load hone do).
5. **Add Roles and Features → Next.**
6. **Role-based or feature-based installation → Next.** (Doosra option **Remote Desktop Services** ke liye hai; baad mein parhenge.)
7. **Server select karo.** Check karo naam unique ho, **special characters na hon**, aur **IP nazar aaye**. IP na dikhe to Server Manager band karke dobara kholo/refresh karo.
8. **DNS Server** tick karo → **Add Features → Next** (Features par kuch nahi lena).
9. Optional: **Restart the destination server automatically if required** tick karo. DNS ko aam tor par reboot nahi chahiye, lekin agar server patch kiya aur restart nahi kiya to ho sakta hai.
10. **Install**, intezar karo, phir **Close**.
11. `services.msc` refresh karo: ab ek nayi **DNS Server** service nazar aayegi.

### DNS console kholna

- **Start → Windows Administrative Tools → DNS**, ya
- **Win+R → `dnsmgmt.msc`**

Server ko expand karo. Chaar folders dikhenge: **Forward Lookup Zones, Reverse Lookup Zones, Trust Points, Conditional Forwarders**. Aam tarteeb: pehle forward, phir reverse, phir zaroorat ho to Trust Points (DNSSEC) ya Conditional Forwarders.

## Part 13 — Lab: forward aur reverse lookup zones

### Forward lookup zone

1. **Forward Lookup Zones** par right-click → **New Zone… → Next**.
2. **Zone type: Primary zone.** **Store the zone in Active Directory** wala checkbox **greyed out** hai kyun ke abhi AD nahi. (AD-integrated zones ki baat baad mein.)
3. **Zone name:** jo domain khareeda; lab mein **asnetworkzone.com** → Next.
4. **Zone file:** *Create a new file with this file name*: `asnetworkzone.com.dns`, jo **`C:\Windows\System32\dns`** mein save hoti hai. Yeh file zone ka database hai; isay **backup** ke taur par copy kar sakte ho. (Agar pehle se zone file hai to *Use this existing file* chuno aur file pehle us folder mein rakho.)
5. **Dynamic Update** (bohat ahem):
   - **Allow only secure dynamic updates:** greyed out. Yeh sirf tab milta hai jab Active Directory ho aur zone AD-integrated ho. Agar yeh DNS server hamesha workgroup mein rahega to yeh hamesha greyed out rahega.
   - **Allow both nonsecure and secure dynamic updates:** wizard **warning** deta hai; security risk hai. LAN lab ke liye theek.
   - **Do not allow dynamic updates:** sab kuch aap khud control karte ho.
   - Instructor ne lab ke liye **doosra** option chuna (private DNS, sirf LAN).
6. **Next → Finish.**

**Private vs public DNS:** hamara DNS **private** hai; sirf hamare LAN mein chalta hai. Public banane ke liye router (gateway) par **public IP** aur **NAT** on chahiye, aur registrar (GoDaddy/Hostinger) par **us public IP ka A record**, taake internet ki queries aap tak aayen.

### Reverse lookup zone

1. **Reverse Lookup Zones** par right-click → **New Zone → Next → Primary zone → Next**.
2. **IPv4 Reverse Lookup Zone → Next.**
3. **Network ID:** `192.168.0` → Next. (Windows zone ka naam `0.168.192.in-addr.arpa` rakhta hai.)
4. Nayi zone file ka naam accept karo → Next.
5. Dynamic update: phir doosra option → Next → **Finish**.

Ab aap ke paas do zones aur do database files hain: ek forward, ek reverse.

## Part 14 — Lab: records, DNS suffix, nslookup aur zone transfers

### A (host) records banana

1. **asnetworkzone.com** (forward zone) par right-click → **New Host (A or AAAA)…** (yahi dialog IPv4 aur IPv6 dono ke liye).
2. **Name:** server ka naam, maslan `WinSrvAsNZ01`. **IP address:** `192.168.0.101`.
3. **Create associated pointer (PTR) record** tick karo, taake reverse entry khud ban jaye → **Add Host → OK → Done**.
4. `WinSrvAsNZ02` → 192.168.0.102 aur `WinSrvAsNZ03` → 192.168.0.103 ke liye dohrao.
5. **Reverse** zone refresh karo: PTR records maujood hain (pehle IP, phir naam).

**Asli zindagi ki tip:** jab bhi naya server banta hai (Windows, Linux, database, kuch bhi), **pehli request DNS admin ke paas** aati hai ke us ka record banao. Jab server **decommission** hota hai, pehli request yeh hoti hai ke us ka record **delete** karo.

### DNS suffix (un servers ke liye jo workgroup mein rahenge)

- **Baad mein, domain ke saath:** This PC → Properties → Change settings → **Change…** → **Domain** chuno, `asnetworkzone.com` likho, credentials do.
- **Agar yeh server workgroup mein hi rahega:** This PC → Properties → Change settings → **Change… → More…** → **Primary DNS suffix of this computer:** `asnetworkzone.com` → OK → OK → Close → **restart**.

Isay **DNS suffix entry** kehte hain. Interviewer pooch sakta hai "Kya aap ne kabhi kisi server ki DNS suffix entry ki hai? Kyun?" Jawab: workgroup mein rehne wale servers ke liye domain jaise naam (FQDNs) use karne ke liye.

### nslookup se test

1. Restart ke baad Server Manager band karo aur check karne ke liye `dnsmgmt.msc` kholo.
2. **Win+X** dabao → **PowerShell (Admin)** ya Command Prompt (Admin) kholo.
3. `nslookup WinSrvAsNZ01` likho (sirf forward zone ho to naam likhna parta hai; reverse zone bhi ho to naam ya IP dono).
4. Output parhna:
   - **Pehli lines** (Server / Address): **kaun se DNS server** ne jawab diya.
   - **Agli lines** (Name / Address): jis ke baare mein poocha us ka **FQDN aur IP**.
5. Doosre server ka naam aur ek IP try karo: `nslookup 192.168.0.103`. (Instructor ne pehle ghalti se 192.**169**… likh diya; typing check karo!)
6. Koi error nahi = DNS chal raha hai.

### Zone transfers allow karna (primary par)

Secondary ya stub zone copy kar sake, is se pehle primary ko ijazat deni hoti hai:

1. Zone **asnetworkzone.com** par right-click → **Properties → Zone Transfers** tab.
2. **Allow zone transfers → Only to the following servers → Edit…** tick karo → `192.168.0.102` aur `192.168.0.103` add karo → OK. (Agar un par abhi DNS install nahi to IP ke saath laal X aana theek hai.)
3. **Notify… → The following servers** → 102 aur 103 add karo → OK.
4. **Apply → OK.**
5. **Reverse zone ke liye bhi yahi** karo.

Class ka usool: jab bhi naya DNS server banao, **pehle usay yahan list karo**, phir secondary/stub banao. (Instructor ne isay dynamic-update wale option se joda; asal mein yeh alag cheez hai. *Dobara check karne wali baatein* dekhein.)

## Part 15 — Lab: 2022 par secondary, 2025 par stub, aur DNSSEC

### Server 2022 par secondary DNS

1. Wahi zarooriyat: server OS ✓, Administrator se logged in ✓.
2. **IP:** 192.168.0.102, **Preferred DNS** 192.168.0.102, **Alternate DNS** 192.168.0.101 (alternate mein hamesha primary ka IP do). Zyada DNS servers **Advanced → DNS → Add** se de sakte ho.
3. Server Manager → **Add Roles and Features** → server ka naam/IP check karo → **DNS Server** → koi extra feature nahi → automatic restart tick → **Install**.
4. `dnsmgmt.msc` kholo, server expand karo → **Forward Lookup Zones** par right-click → **New Zone → Secondary zone**.
5. Zone name: **asnetworkzone.com** (primary wala hi).
6. **Master DNS server:** `192.168.0.101`. **Hara tick** = primary tak pahunch raha hai; **laal X** = ping nahi ho raha ya **firewall** rok raha hai. Next → **Finish**.
7. **Reverse zone** ke liye bhi yahi karo (Secondary, network ID 192.168.0, master 192.168.0.101).
8. Zones par click karo: **records khud aa gaye**. Secondary par records nahi banate; yeh read-only hai.
9. Na aayen to **ghabrao mat**: pehli replication mein ek do minute lag sakte hain. Intezar karo ya server restart karo. (Zone par right-click → **Transfer from Master** bhi kar sakte ho.)

**Firewall ke baare mein:** agar company mein firewall zaroori hai to DNS servers ke liye **port 53** allow karna hoga (domain mein **Group Policy** se, jo baad mein seekhenge). Lab ke liye instructor ne firewall band rakhne ko kaha. (Mehfooz tareeqa *Dobara check karne wali baatein* mein dekhein.)

### Primary aur secondary ki pehchan

1. **Zone par right-click:** **secondary** par naya record banane ka **option hi nahi**. Primary par hai.
2. **Zone → Properties → General:** **Type** mein *Primary* ya *Secondary* likha hota hai.

### Server 2025 par stub DNS

1. IP **192.168.0.103**, preferred DNS 103, alternate **192.168.0.101**.
2. DNS Server role isi tarah install karo. VMware Workstation mein yeh **bohat aahista** tha (neeche dekhein).
3. New Zone → **Stub zone** → `asnetworkzone.com` → master **192.168.0.101** → Finish. Class mein aakhir kaar mukammal ho gaya.

**VMware Workstation par Server 2025:** taqreeban 8.5 GB RAM ke saath bhi aahista hai aur shutdown/restart ke baad kabhi kabhi atak jaata hai. **ESXi, Hyper-V ya physical server** par theek chalta hai, 2022 se bhi behtar. Instructor ne isay Haryana Roadways ki bus se milaya: ya bohat peeche raho ya aage nikal jao, saath kabhi mat chalo!

### DNSSEC: zone sign karna (primary par)

**Trust Points** par right-click → DNS key **Add** bhi kar sakte ho, lekin instructor ko yeh mushkil lagta hai. Class ki best practice: zone ko seedha sign karo.

1. Zone **asnetworkzone.com** par right-click → **DNSSEC → Sign the Zone… → Next**.
2. **Customize zone signing parameters** chuno (doosre options: kisi maujooda zone ki settings use karo, ya Microsoft ki **default settings**) → Next.
3. **Key Signing Key (KSK) → Add…**
   - **Cryptographic algorithm:** maslan **RSA/SHA-256** ya RSA/SHA-512.
   - **Key length (bits):** lambi = mazboot. Kitni rakhni hai yeh **security team** batati hai.
   - **Key storage provider:** saare options Microsoft ke hain.
   - **Key rollover:** kitne din baad key khud badal jaye. Yeh bhi security team tay karti hai.
   - OK → Next.
4. **Zone Signing Key (ZSK):** isi tarah ke options; unhon ne defaults rehne diye → Next.
5. **Next Secure (NSEC/NSEC3):** koi change nahi → Next → Next → Next → **Finish**.
6. Console refresh karo: aap ke normal records ke saath naye DNSSEC records aa jaate hain. Zone replicate hone par signed records secondaries par jaate hain.
7. **Kuch badalna ho:** zone par right-click → DNSSEC → **Properties** → KSK/ZSK edit karo. Kuch values (jaise key length) edit nahi hoti. Phir: **DNSSEC → Unsign the Zone → Next → Finish**, aur nayi settings ke saath dobara sign karo.

## Career aur zindagi ki baatein

- **AI aur search:** Google links deta hai jo ek ek karke kholne parte hain; **YouTube** recordings deploy karna dikhati hain; **AI tools** (Copilot, jo Windows mein built-in aata hai, ChatGPT, Gemini) ek hi page par faide/nuqsaan aur steps de dete hain.
- **Hamari yaaddasht:** landline ke zamane mein numbers yaad the kyun ke khud type karte the; smartphones mein naam search karte hain. Hum reels aur screenshots "baad ke liye" save karte hain aur kabhi nahi milte. Ab phones 128–256 GB ke aate hain, aur WhatsApp jaisi apps KBs se 60–80 MB tak pahunch gayin. Windows XP aur Server 2003 taqreeban 1.5 GB mein install hote the; ab phone ka OS taqreeban 20 GB leta hai.
- **Interviews:** fresher ke taur par instructor bhi forward aur reverse zones mila dete the. Gehri practice aur bohat si labs se yeh theek hua.

## Dobara check karne wali baatein (exam vs class)

Class ki kuch baatein aasaan karke kahi gayin ya DNS aur Windows asal mein waise kaam nahi karte. Sahi version yaad karein. Yeh meri apni maloomat se hain, abhi taaza check nahi kiya, is liye Microsoft Learn ya RFCs se tasdeeq kar lein.

| Class mein kaha gaya | Asal mein kya hai |
| --- | --- |
| DNS saal 2000 mein ijaad/launch hua | DNS **1983** mein design hua (Paul Mockapetris, RFC 882/883; aaj ka standard RFC 1034/1035, 1987). Microsoft ne DNS server **Windows NT 4.0** mein diya. **Windows 2000** se DNS Windows par lazmi bana, kyun ke **Active Directory** is par depend karti hai. |
| DNS open-source service hai (outline mein bhi) | DNS ek **open standard** hai (teacher ki apni slides yehi lafz use karti hain) (RFCs parh kar koi bhi bana sakta hai). **BIND** open-source software hai. **Microsoft ka DNS Server open source nahi.** |
| BIND = "Berkeley Internet Naming Domain"; BIND aur WINS aaj kaam ke nahi | **BIND = Berkeley Internet Name Domain.** BIND khud ek DNS server *hai*, aur aaj bhi Linux/Unix par **sab se zyada use hone wala DNS server software** hai. **WINS** purana hai: purane NetBIOS naam resolve karta hai aur ab kam hi chahiye hota hai. |
| WINS "LN host" / "LAN manager" file use karta tha | File ka naam **LMHOSTS** (LAN Manager hosts) hai, NetBIOS naamon ke liye. WINS khud **dynamic** database hai: computers apne naam khud register karte hain. |
| TLDs 2007 mein aaye; 7th original TLD ".ecc"/".ac" hai | Pehle TLDs **1985** mein aaye. Saat originals: **.com, .org, .net, .edu, .gov, .mil, .int**. **.ac** mulk ke code ke *neeche* academic idaron ke liye use hota hai (ac.in, ac.uk) (aur akela .ac Ascension Island ka country code hai). |
| NGOs .gov use karti hain; .net "networking sites" ke liye | Non-profits/NGOs rivaayati tor par **.org** use karti hain. .gov sirf hukoomat ke liye. **.net** network providers ke liye bana tha lekin ab koi bhi le sakta hai. |
| .ai aur .io AI aur startups ki categories hain | Yeh **country-code TLDs** hain (.ai = Anguilla, .io = British Indian Ocean Territory) jo tech companies ko pasand hain. |
| ICANN "INIA" ka parent hai aur IPv6 manage karta hai | Yeh **IANA** hai, jo **ICANN** chalata hai. IANA **root zone** (saare TLDs) manage karta hai aur **IPv4 aur IPv6** blocks paanch regional registries ko deta hai (India ki **APNIC**). |
| IPv6 ka record "four-time A" | IPv6 record **AAAA** hai, "quad-A" parhte hain. |
| CN = computer name | DNS mein FQDN ka pehla hissa **host name** hai. (Active Directory mein "CN" ka matlab *Common Name* hai.) FQDN = host name + domain name sahi hai. |
| SOA record zone ke saare 1,000 records rakhta hai | **SOA (Start of Authority)** zone ki **settings** rakhta hai: primary server, admin email, **serial number** aur refresh/retry/expire timers. Records khud zone file mein alag entries hain. |
| Stub zone 2 records rakh kar queries tez resolve karne ke liye hai | Stub zone sirf **SOA, NS aur glue A records** rakhta hai taake DNS server ko hamesha pata ho ke kisi doosre zone ke liye **authoritative servers kaun se hain** (aksar child domain ya partner company), chahe woh servers badal jayen. Yeh **kahan poochna hai** jaanne ke baare mein hai, kam records dhoondne ke baare mein nahi. |
| Primary/secondary/stub "sub zones" hain | Yeh **zone types** hain. *Subdomain* ya *child zone* (b.a.com) alag cheez hai. |
| Conditional forwarders Windows Server 2008 mein aaye | Conditional forwarders (aur stub zones) dono **Windows Server 2003** mein aaye. |
| DNSSEC 2012 mein aaya aur records **encrypt** karta hai | DNSSEC records ko **digitally sign** karta hai (RRSIG records) taake clients check kar sakein ke records **asli aur ba-hifazat** hain. Yeh unhein **encrypt ya chhupata nahi**; koi bhi parh sakta hai. Windows Server **2008 R2** mein pehli DNSSEC support thi; **2012** mein online signing aur Sign the Zone wizard aaya. (DNS traffic encrypt karna alag cheez hai: DNS over HTTPS/TLS.) |
| Teen encryption layers: ZSK, KSK aur NSEC, jahan NSEC Microsoft ka apna hai ("Max Secure") | **KSK** zone ki keys (DNSKEY records) sign karta hai. **ZSK** zone ke records sign karta hai. **NSEC/NSEC3** ("Next Secure") records saabit karte hain ke koi naam **maujood nahi**. Teenon open DNSSEC standard ka hissa hain (RFC 4033–4035, 5155), sirf Microsoft ke nahi. |
| Password bhool jao to Microsoft zone decrypt kar sakta hai | Decrypt karne ko kuch hai hi nahi aur koi password nahi. Private keys **key storage provider** mein hoti hain. Keys kho jayen to zone **unsign karke dobara sign** karo. |
| Trust Points = DNSSEC | **Trust Points** folder mein **trust anchors** hote hain: signed zones ki public keys jin par aap ka server jawab validate karte waqt bharosa karta hai. DNSSEC se juda hai, lekin apna zone sign karna *Sign the Zone* se hota hai. |
| Dynamic update option 3 = "main servers ki list banaunga jinhein updates jayengi"; option 2 ki wajah se hacker secondary bana sakta hai | **Dynamic updates** se computers apne A/PTR records **khud register** karte hain. Option 3 ka matlab sirf yeh ke har record aap haath se banao. Poora zone doosre server par copy hona **zone transfer** hai, jo **Zone Transfers** tab se control hota hai, dynamic-update option se nahi. |
| Zone Transfers setting sirf tab chahiye jab option 3 chuna ho | Zone-transfer ijazat dynamic updates se **alag** hai. Hamesha **Only to the following servers** (apne secondaries/stubs) set karo taake ajnabi poora zone download na kar sakein. |
| Best practice: DNS ke liye firewall band rakho | Jaldi ki lab ke liye theek, lekin best practice nahi. DNS role install karne se **firewall rules khud ban jaate hain**. DNS servers ke darmiyan **UDP aur TCP port 53** allow karo (zone transfers **TCP 53** use karte hain). |
| Hosts file ko usi jagah edit nahi kar sakte; pehle bahar copy karo | **Notepad ko Administrator** ke taur par kholo to usi jagah edit ho jaati hai. Copy aur rename wala tareeqa bhi chalta hai, aur backup (`hosts_old`) rakhna achhi aadat hai. |
| Service Pack 2 R2 / R2 service pack ke baad aata hai | **R2** naye features wali alag release hai (2003 R2, 2008 R2, 2012 R2), service pack ka hissa nahi. NT 4.0 mein SP1–SP6 aur Windows 2000 mein SP1–SP4 the. Aaj Windows mahana **cumulative updates** use karta hai. |
| Google 2004 mein aaya; Hotmail Kolkata mein bana | **Google** **1998** mein bana (2004 mein IPO aur Gmail aaye). **Hotmail** **1996** mein **USA** mein launch hua, **Sabeer Bhatia** (India mein paida hue) aur Jack Smith ne banaya; Microsoft ne 1997 mein khareeda. |

| SRV record "chat server ke liye" hai (slides) | SRV records **koi bhi** service dhoondte hain (server ka naam + port). Chat/VoIP (SIP, XMPP) ek istemal hai; Windows mein **Active Directory** SRV records par chalti hai taake clients domain controllers dhoond sakein. |
| "Alias record" aur "CNAME" do alag records hain (outline/slides) | Dono **ek hi record** hain: CNAME = canonical name = alias. |
| DNS "har qisam ke OS ko support karta hai" (slides) | Sahi: DNS open standard hai, is liye Windows, Linux, macOS, phones aur network devices sab isay use karte hain. |

**Mazeed tafseel:** DNS ka port **53** hai (aam queries ke liye UDP, zone transfers aur bare jawabon ke liye TCP). Is port ki wajah se AWS service ka naam "Route 53" hona sahi hai.

## Summary

Day 5 DNS ki shuruaat thi, har network ka core server.

- **DNS kyun:** websites, AD logins, doosre roles, VMware/Linux aur cloud (AWS Route 53, port 53) ke liye zaroori. Kuch toote to sab se pehle DNS admin se poocha jaata hai.
- **DNS se pehle:** **hosts file** (`C:\Windows\System32\drivers\etc\hosts`, "IP Tab naam", # = comment) har PC par haath se update karni parti thi. **BIND** (Unix) aur **WINS** (Windows) ne har site par isay markazi kiya lekin sites aapas mein baat nahi karti thin.
- **DNS:** **Domain Name System**. System = tareeqa, server = machine, service = us par chalne wali cheez. Companies N-1 version chalati hain aur nayi cheezein pehle POC/test environment mein test karti hain.
- **Tarteeb:** size = **sites** ki tadaad. **Primary** = read/write, **secondary** = read-only, replication ek taraf. Jitne chahiye utne DNS servers lagao.
- **Naam:** TLDs (.com, .org, .net, .edu, .gov, .mil, .int; aur .in, .co.in, .ai, .io…). Public domains registrars se khareedo; owners whois se dekho.
- **Zones aur records:** forward = name → IP, reverse = IP → name. FQDN = host + domain. A, AAAA, PTR, CNAME (= alias), MX, SRV, NS, SOA. AD-integrated zones DNS ko Active Directory ke andar rakhte hain.
- **Zone types:** primary, secondary, **stub** (SOA + NS + A), aur **conditional forwarders** (doosre domain ki queries us ke apne DNS ko bhejo). Child domains parent ka naam saath rakhte hain (b.a.com).
- **Lab:** zarooriyat = server OS, admin, domain name, static IP. Add Roles and Features → DNS Server. `dnsmgmt.msc`. **asnetworkzone.com** ke liye forward + reverse primary zones, PTR tick ke saath A records, workgroup servers ke liye DNS suffix, test ke liye `nslookup`, 102 aur 103 ke liye **Zone Transfers + Notify**, 2022 par **secondary**, 2025 par **stub**.
- **DNSSEC:** DNSSEC → Sign the Zone → KSK + ZSK + NSEC3. Yeh records **sign** karta hai (encrypt nahi). Settings badalni hon to unsign karo.

## Flashcards

Answer wala column dhaank kar khud ko test karein. Jawab exam ke sahi values ke mutabiq hain.

| # | Sawal | Jawab |
| --- | --- | --- |
| 1 | DNS ki full form? | Domain Name System |
| 2 | DNS kaun sa port use karta hai? | Port 53 (aam queries UDP, zone transfers TCP) |
| 3 | AWS ki DNS service ka naam Route 53 kyun hai? | Kyun ke DNS port 53 par kaam karta hai |
| 4 | Windows mein hosts file kahan hai? | `C:\Windows\System32\drivers\etc\hosts` |
| 5 | Hosts file mein line ke shuru mein # ka matlab? | Comment hai; Windows woh line ignore karta hai |
| 6 | Hosts file entry ka format? | IP address, Tab (ya space), naam, maslan `192.168.0.12  system02` |
| 7 | Hosts file ka sab se bara masla? | Centralized management nahi; har computer haath se update karna parta hai |
| 8 | BIND ki full form aur kahan chalta hai? | Berkeley Internet Name Domain; Unix/Linux |
| 9 | WINS ki full form? | Windows Internet Name Service (purana NetBIOS name resolver) |
| 10 | Kai sites wali companies ke liye WINS/BIND mushkil kyun the? | Har site ko apna server aur admins chahiye the, aur servers aapas mein baat nahi karte the |
| 11 | DNS system vs server vs service? | System = naam ka tareeqa; server = jis computer par chalta hai; service = us server par jo chalta hai |
| 12 | Forward lookup zone kya resolve karta hai? | Name → IP |
| 13 | Reverse lookup zone kya resolve karta hai? | IP → name |
| 14 | FQDN kya hai? | Host name + domain name, maslan `winsrvasnz01.asnetworkzone.com` |
| 15 | Naam ko IPv4 se kaun sa record jorta hai? | A record |
| 16 | Naam ko IPv6 se kaun sa record jorta hai? | AAAA ("quad-A") record |
| 17 | IP ko naam se kaun sa record jorta hai? | PTR (pointer) record, reverse lookup zone mein |
| 18 | Host ko doosra naam (alias) kaun sa record deta hai? | CNAME record |
| 19 | Mail server ki taraf kaun sa record ishara karta hai? | MX record |
| 20 | Services kaun sa record batata hai (maslan clients domain controllers kaise dhoondte hain)? | SRV record |
| 21 | Primary zone vs secondary zone? | Primary = read/write master copy; secondary = read-only copy jo primary se replicate hoti hai |
| 22 | Stub zone mein kaun se records hote hain? | Sirf SOA, NS aur zone ke DNS servers ke A (glue) records |
| 23 | Conditional forwarder kya hai? | Ek rule: "domain X ki queries DNS server Y ko bhejo" |
| 24 | Saat original TLDs ke naam? | .com .org .net .edu .gov .mil .int |
| 25 | a.com ke neeche child "b" ka naam? | b.a.com |
| 26 | DNS Manager kholne ki Run command? | `dnsmgmt.msc` |
| 27 | DNS Manager mein server ke neeche chaar folders? | Forward Lookup Zones, Reverse Lookup Zones, Trust Points, Conditional Forwarders |
| 28 | Zone file kahan save hoti hai? | `C:\Windows\System32\dns\` (maslan asnetworkzone.com.dns) |
| 29 | Hamari lab mein "Allow only secure dynamic updates" greyed out kyun hai? | Is ke liye Active Directory-integrated zone chahiye; abhi AD nahi |
| 30 | 192.168.0.x network ke reverse zone ka naam? | 0.168.192.in-addr.arpa |
| 31 | Kaun sa checkbox PTR record khud banata hai? | New Host mein "Create associated pointer (PTR) record" |
| 32 | DNS name resolution test karne ki command? | `nslookup WinSrvAsNZ01` ya `nslookup 192.168.0.103` |
| 33 | nslookup output ki pehli lines kya batati hain? | Kaun se DNS server ne jawab diya (Server / Address) |
| 34 | Secondary ya stub zone copy kar sake, is se pehle primary par kya set karna hai? | Zone Transfers tab: Only to the following servers (aur Notify) un ke IPs ke saath |
| 35 | Secondary zone pehchanne ke do tareeqe? | Right-click par "New Host" option nahi; Properties → General mein Type: Secondary |
| 36 | Primary DNS suffix kahan set karte hain, aur kyun? | System Properties → Computer Name → Change → More…; workgroup mein rehne wale servers ke liye |
| 37 | DNSSEC kya karta hai? | Records ko digitally sign karta hai taake clients check kar sakein ke asli hain; encrypt nahi karta |
| 38 | KSK vs ZSK? | KSK zone ki keys (DNSKEY) sign karta hai; ZSK zone ke records sign karta hai |
| 39 | DNS servers ke darmiyan kaun sa port khula hona chahiye? | TCP aur UDP 53 (zone transfers TCP 53 use karte hain) |
| 40 | DNS install karne se pehle kaun si chaar cheezein chahiye? | Server OS, admin access, domain name aur static IP address |
| 41 | Name resolver kya hai? | Ek system/service jo naamon ko IP addresses mein (aur IPs ko naamon mein) badalti hai; parhayi gayi qismein: BIND, WINS, DNS |
| 42 | AD-integrated zone kya hai? | DNS zone jo .dns file ki bajaye Active Directory ke andar store hota hai; AD ki security, replication aur fault tolerance milti hai, aur secure dynamic updates allow hote hain |
| 43 | Secondary zone rakhne ki do wajahein? | Redundancy (primary band ho to bhi chale) aur load balancing |
| 44 | BIND kahan aur kab bana? | University of California, Berkeley, 1980s ke shuru mein; aaj ka version BIND 9 (2000 se) |

## Agli class

- **DHCP** (Dynamic Host Configuration Protocol), network ka **doosra** server. Instructor taqreeban **Tuesday** tak **DHCP slides** upload karenge. Un ke channel par abhi DHCP ki updated video nahi, is liye slides dekhein.
- **DNS queries** (Name Resolver slides ke agenda mein) abhi nahi parhayi gayin; agli kisi class mein aayengi.
- **Homework:** DNS lab khud banayein: 2019 par primary (forward + reverse zones, A/PTR records, DNS suffix, nslookup, zone transfers), 2022 par secondary, 2025 par stub, aur DNSSEC se zone sign aur unsign kar ke dekhein.
