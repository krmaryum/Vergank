# Wintel Day 04 — Class Notes (11/28/26)

Nov 28, 2026 · @khalid

**Lecture video:** [Wintel Day 04 YouTube par](https://youtu.be/-rVDVVBGieU) (https://youtu.be/-rVDVVBGieU)

**Zabaan (Language):** [English](../English/Wintel-day-04-11-28-26.md) | Roman Urdu

> **Note:** Button aur menu ke naam English mein hi likhe gaye hain, kyun ke screen par aap ko English mein hi nazar aayenge.

## Class ka overview

Day 4 "basic server administration" ka hands-on din tha. Hum ne teen lab servers (Windows Server 2019, 2022 aur 2025) tayyar kiye, lab VMs ko bachane ke do tareeqe seekhe (copy-paste aur snapshots), workgroup aur domain ka farq dekha, local users banaye aur manage kiye (GUI mein bhi aur `net user` se bhi), teenon servers ko ek network par jor kar aapas mein ping kiya, ek nayi disk volume banayi, aur aakhir mein folder permissions, groups aur ek shared folder doosre server se khola. Class Vergank Panchal ne Urdu/Hindi mein parhayi; yeh notes topic ke hisaab se tarteeb diye gaye hain.

**Instructor ki baat:** yeh woh roz marra ke kaam hain jo kisi bhi Windows server par admin ko milte hain: "disk bana do", "partition bana do", "resize kar do", "user bana do", "password reset kar do". Yeh kaam apni marzi se nahi karte. Yeh **email** ya ticketing tool mein **ticket / request item** ki shakal mein aate hain, aur aap ticket number apne kaam mein likhte ho (maslan user ki description mein).

**Teen versions kyun?** Pichli class ka homework tha ke 2022 ke saath 2019 aur 2025 bhi deploy karein. Har role teenon par karne se versions ka chhota chhota farq samajh aata hai, aur aap imaandari se keh sakte ho ke aap ne 2019 se 2025 tak Windows Server par kaam kiya hai.

**Aasaan alfaaz mein:** aaj hum ne seekha ke lab ko saaf kaise rakhna hai, users kaise manage karne hain, servers kaise jorne hain, nayi drive kaise banani hai aur kaun folder khol sakta hai yeh kaise control karna hai.

## Part 1 — Teenon servers par lab setup

Yeh settings **har** server (2019, 2022 aur 2025) par karein, OS aur VMware Tools install hone ke baad.

### VMware keyboard tips

- **Ctrl+Alt+Enter** se VM full screen ho jaati hai. **View** menu mein **Exclusive mode** bhi choose kar sakte ho.
- VMware VM ke andar Ctrl+Alt+Delete ki jagah **Ctrl+Alt+Insert** dabayen. Aap ka asli computer Ctrl+Alt+Delete khud pakar leta hai, is liye VMware VM ko bhejne ke liye Insert use karta hai.
- Instructor ke wallpapers unhon ne ChatGPT se 4K "data center" wale banwaye hain, taake har lab asli lage. Aap ka wallpaper mukhtalif ho sakta hai; koi masla nahi.

### Shuru se pehle: Internet Explorer aur Edge

- Server **2019** mein **Internet Explorer** aata hai. Instructor ne usay hata kar **Microsoft Edge** install kiya, kyun ke aane wali classes mein browser ki zaroorat paregi.
- Woh ek chhota sa **PowerShell script** share karenge jo Internet Explorer hata deta hai (usay **Run as administrator** se chalana hai). Pehle Edge install karo phir IE hatao, ya ulta, dono theek hai.
- Server **2022 aur 2025** mein Edge pehle se hota hai.

### Setting 1: date aur time zone

1. **Control Panel** kholein aur **View by** ko **Large icons** karein.
2. **Date and Time → Change time zone** kholein.
3. Apne mulk ka time zone chunein (instructor ne **UTC+05:30**, India liya) aur **OK** karein.

**Kyun?** Aage ki labs (khaas taur par domain labs) mein saare servers ka time sahi aur ek jaisa hona zaroori hai.

### Setting 2: User Account Control (sirf lab!)

1. Control Panel → **Security and Maintenance** → **Change User Account Control settings**.
2. Slider ko sab se neeche le jayen: **Never notify**. **OK** karein.

**Kyun?** Har dafa kuch install karne ya command chalane par "Do you want to allow this app…?" wala sawal nahi aayega.

**Khabardar:** yeh security ki kamzori hai. Yeh **sirf apni lab mein** karein, company server par kabhi nahi. Company mein default level rakhein.

### Setting 3: server ko naam dein

Ek naming convention chunein aur aane wali saari labs mein wohi rakhein. Instructor **WinSrvAsNZ-01** jaise naam use karte hain:

- **Win** = Windows, **Srv** = server, **AsNZ** = AS Network Zone (un ki company), **01** = pehla server.

Naam **This PC → Properties → Rename this PC** se (ya System Properties → Computer Name → Change se) badal sakte ho. Restart zaroori hai.

### Teenon versions ka muqabla

| | Server 2019 | Server 2022 | Server 2025 |
| --- | --- | --- | --- |
| Login screen | Purani wali | 2019 jaisi | Naya look (Ctrl+Alt+Del wala prompt mukhtalif) |
| Start menu / taskbar | Purana | Start menu thora sa badla | Start button **beech mein**, bilkul naya Start menu |
| Browser | Internet Explorer | Edge pehle se | Edge pehle se |
| Command line | cmd / PowerShell | cmd / PowerShell | **Terminal** (PowerShell kholta hai); `cmd` ab bhi chalta hai |
| VM mein speed | Halka | Halka | Bhaari; zyada resources chahiye |

- Aaj kal company production mein sab se zyada 2019 aur 2022 chalte hain. 2025 bhi production mein hai, lekin kam.
- Agar aap 2019 par kaam kar lete ho to 2016 aur 2012 par bhi aasani se kar loge. **2008** server bohat mukhtalif dikhta hai, aur **2003/2008 ko Microsoft ab support nahi karta**, phir bhi kuch projects mein ek aadh purana server mil sakta hai.
- Instructor ki share ki hui 2025 ki ISO mein **September** ke updates pehle se shamil hain.

## Part 2 — Sawal jawab: kya Windows Server sirf Active Directory ke liye hai?

Ek student ne poocha: "Kya Windows Server zyada tar sirf Active Directory ke liye use nahi hota?" Instructor ne kaha nahi, yeh aam ghalat fehmi hai.

- Windows Server bohat si services chala sakta hai: DNS, DHCP, file sharing, web services, backup waghera. Aap Windows par **Apache** bhi chala sakte ho. (Windows ka apna web server **IIS** bhi hai.)
- **Windows vs Linux:** koi kisi ko "hara" nahi raha. Dono ek jaisi services dete hain. Windows woh log pasand karte hain jo graphical tareeqe aur kam steps chahte hain; Linux woh jo command line par aaram se kaam karte hain.
- **Open source** (jaise Linux aur Android) customize karne ke liye behtareen hai. Isi liye instructor iOS ki jagah Android pasand karte hain.
- Microsoft ek hi company se **on-prem**, **virtualization** aur **cloud** deti hai. Linux mein mukhtalif companies mukhtalif hisse deti hain.
- **Cloud ne data centers khatam nahi kiye.** Cloud companies ne data centers *apni* buildings mein le liye, lekin woh ab bhi physical servers, routers aur switches par chalte hain. **Governance, security, billing** ya bohat bare workload ke liye bohat si companies critical servers ab bhi **on-prem** rakhti hain.
- **Government ka data** (maslan India ka Aadhaar): hukoomatein usay aam taur par **apne data centers** mein rakhti hain, aur qanoon (data regulations) control karte hain ke private companies aisa data kaise sambhal sakti hain.

## Part 3 — Lab VMs ko bachana: copy-paste aur snapshots

Yeh VMs aap baar baar use karoge, aur har dafa Windows dobara install nahi karna. Pehle teenon VMs **power off** karein.

### Extra VM files ko hide karna (optional)

Har VM folder (maslan `server-2019`, `server-2022`, `server-2025`) mein bohat si files hoti hain. Instructor **.vmx** ke ilawa sab hide kar dete hain. .vmx woh file hai jis par double-click karke VM khulti hai.

1. File Explorer mein **⋯ (teen dots) → Options → View** kholein.
2. **Hide extensions for known file types** ka tick hatayen → OK. Ab `.vmx`, `.vmdk` waghera nazar aayenge.
3. **Ctrl+A** se saari files select karein, phir **Ctrl+click** se `.vmx` file ko unselect karein.
4. **Alt+Enter** (Properties) dabayen, **Hidden** tick karein → OK.

**Faida:** aap ko (ya folder kholne wale kisi bhi shakhs ko) sirf ek file dikhti hai, to ghalti kam hoti hai. VM chal rahi ho to kuch extra files nazar aati hain; power off ke baad woh phir hide ho jaati hain. Yeh **asli security nahi**; koi bhi "show hidden files" on kar sakta hai.

### Tareeqa 1: VM folder copy karna ("desi jugaad")

1. VM power off karein aur VMware Workstation band karein.
2. Original VM folder copy karke nayi jagah paste karein, maslan `E:\winterlab` ya lab ke naam ka naya folder (`DNS`, `DHCP`…).
3. Copy wale folder mein `.vmx` kholein aur wahan lab karein.
4. Lab khatam ho to **copy ko delete karein**, original ko kabhi nahi.

Instructor ne isay "jugaad" (jaldi ka hal) kaha, lekin yeh bhi kaha ke yeh sab se mehfooz hai: Windows corrupt bhi ho jaye to aap ka original folder mehfooz rehta hai.

### Tareeqa 2: snapshots (professional tareeqa)

**Snapshot** kisi ek waqt par VM ki haalat save kar leta hai, taake baad mein us par wapas ja sako.

1. Server banate hi: **VM → Snapshot → Take Snapshot**. Naam dein, maslan **Fresh server 28-11-2026**.
2. Lab se pehle lab ke naam ka ek aur snapshot lein, maslan **DNS**. Ab aap DNS snapshot ke "upar" kaam kar rahe ho.
3. List **VM → Snapshot → Snapshot Manager** se kholein.
4. Lab ke baad saaf haalat par wapas jayen (neeche wali correction dekhein: pehle **"Fresh server" par Revert**, phir DNS snapshot delete).
5. Agli lab (DHCP, VPN…) ke liye us lab ke naam ka naya snapshot lein.

**Note:** snapshots aap ke computer par extra disk space lete hain. Ek student ne bataya ke woh snapshot ki jagah VM **backup** use karte hain aur sirf ek snapshot rakhte hain. Dono theek hain; jo aap ko behtar lage woh karein.

## Part 4 — Workgroup vs domain

Companies mein servers do mein se ek environment mein kaam karte hain. (Aap **prod**, **UAT** aur **test** environment bhi sunoge; woh alag cheez hai, project ke stage ke baare mein.)

| | Workgroup | Domain |
| --- | --- | --- |
| Size | Chhota | 4, 400, 4,000 ya 4 lakh machines |
| Management | **Individual**: har machine alag se manage | **Centralized**: ek jagah se sab manage |
| Kaun login kar sakta hai | Sirf us machine par bane **local accounts** | **Domain accounts** har joined machine par chalte hain |
| Kya chahiye | Kuch extra nahi | **DNS** aur **Active Directory** (woh "pillar" services jin par baaqi sab depend karta hai) |

Naya install hua Windows Server hamesha **workgroup** mein hota hai. Baad mein, DNS aur AD set hone ke baad, hum servers ko domain mein join/promote karenge.

### Zaroori desktop icons dikhayen

Agar desktop par **This PC** nahi hai: desktop par right-click → **Personalize → Themes → Desktop icon settings**, aur icons tick kar dein. 2019, 2022 aur 2025 mein ek jaisa hai.

Instructor ke mutabiq server desktop ka "basic attire" (jaise mauqe ke hisaab se sahi kapre pehente hain):

- **User's files** (Administrator folder): aap ki profile, Documents, Pictures, Downloads ke saath.
- **This PC**: drives kholne ke liye.
- **Network**: IP settings, firewall.
- **Recycle Bin**: files restore ya hamesha ke liye delete karna.
- **Control Panel**: bohat si configurations.

### Workgroup hai ya domain, kaise check karein

- **2019:** **This PC** par right-click **→ Properties**. System window mein **Workgroup** wali line nazar aati hai.
- **2022:** This PC → Properties, phir right side ka link (instructor ne **System protection** click kiya; **Domain or workgroup** / **Advanced system settings** link bhi chalta hai). **System Properties** dialog ke **Computer Name** tab mein workgroup nazar aata hai.
- **2025:** This PC → Properties, neeche scroll karke links (**Domain or workgroup**, **System protection**) se wohi dialog kholein.
- Har version par shortcut: **Win+R → `sysdm.cpl`**.

**Kisi bhi server par pehla usool:** check karo ke woh workgroup mein hai ya domain mein. Isi se pata chalta hai ke kaun se accounts login kar sakte hain.

## Part 5 — GUI mein local users (Computer Management)

### Computer Management kholna

- **Tareeqa 1:** **This PC** par right-click **→ Manage** (Server Manager khulta hai) → **Tools → Computer Management**.
- **Tareeqa 2:** **Win+R → `compmgmt.msc`**.

Instructor ki tip: har kaam karne ke kai tareeqe hote hain. Ratta lagane ki zaroorat nahi; itni practice karo ke shortcuts dimagh mein khud baith jayen.

### User banana

1. Computer Management → **Local Users and Groups → Users**. Naye server par sirf **Administrator** (aur built-in accounts) nazar aate hain.
2. Right-click → **New User**.
3. Bharein: **User name** (unhon ne *Vergank* likha), **Full name** (optional), **Description** (yahan **ticket / request number** likho, maslan *CH-23-18-940*), **Password** aur **Confirm password** (lab password jaise *India@123*).
4. Options chunein (neeche dekhein) → **Create** → **Close**.

### Chaar checkboxes

| Option | Kya karta hai | Kab use karein |
| --- | --- | --- |
| **User must change password at next logon** | User pehle login par apna password khud rakhta hai. | Asli users. Recommended, kyun ke pehla password admin ko pata hota hai. |
| **User cannot change password** | User password badal nahi sakta; "Change a password" ka option us ke liye grey ho jaata hai. | **Service accounts** |
| **Password never expires** | Password badalne par majboor nahi kiya jaata. By default Windows har **42 din** baad naya password maangta hai. | Woh **service accounts** jin ka password same rehna chahiye |
| **Account is disabled** | Is se koi login nahi kar sakta. | Naya employee jo Monday ko aayega; ya woh service account jis se kabhi login nahi karna |

**Service account:** aisa account jo kisi insaan ke liye nahi, kisi program ke liye banta hai. Misaal: **Task Scheduler** se chalne wala script, ya koi **backup tool** (jaise Veeam) jis ki service ko chalne ke liye account chahiye. In ke password har kuch hafton baad nahi badalte, is liye "cannot change" / "never expires" lagate hain.

**Misaal: naya employee.** HR kehta hai user Monday ko join karega. Aap account aaj **disabled** bana do taake koi us ka ghalat istemal na kare, aur Monday ko **enable** kar do.

### Disabled accounts, enable karna, aur password reset

- Disabled account ke icon par chhota sa **down arrow** hota hai (**View → Large icons** se aasani se dikhta hai).
- **Enable:** user par right-click → **Properties** → **Account is disabled** ka tick hatao → Apply → OK.
- **Bhoola hua password reset:** user par right-click → **Set Password… → Proceed** → naya password likho (unhon ne *Hello@123* diya) → OK. Phir user ko bata do.
- **Best practice:** reset ke baad **Properties** khol kar **User must change password at next logon** dobara tick karo, taake user apna password khud rakhe.
- Apna **khud ka** password badalna: Ctrl+Alt+Insert (VMware mein) → **Change a password**.

**Do qisam ke accounts:** zyada tar environments mein **administrators / super users** (bohat si permissions, doosron ki madad karte hain) aur **normal users** (sirf apna kaam kar sakte hain, masla ho to admin ke paas jaate hain) hote hain.

## Part 6 — Command line se local users (net user)

Kabhi kabhi server par Computer Management **block** hoti hai. Us ka mutabadil command line hai.

1. **Win+X** dabayen (ya **Start** par right-click) taake chhupa hua power-user menu khule.
2. **PowerShell** ya **Command Prompt** ko **Run as administrator** se kholein.

| Kaam | Command |
| --- | --- |
| Saare local users ki list | `net user` |
| User banana | `net user Irshad India@123 /add` |
| User disable karna | `net user Irshad /active:no` |
| User enable karna | `net user Irshad /active:yes` |
| Password reset (do dafa poochta hai, typing chhupi rehti hai) | `net user Irshad *` |
| User delete karna | `net user Irshad /delete` (ya `/del`) |

- Naye server par `net user` yeh dikhata hai: **Administrator, DefaultAccount, Guest, WDAGUtilityAccount** (aur jo users aap ne banaye).
- `/add` wali command mein password seedha likho to woh **screen par nazar aata hai**. `*` ke saath chhupa rehta hai.
- Agar "The passwords do not match" aaye, to dono dafa dhyan se dobara likho.

### Disabled vs locked

Ek student ne poocha: "Kya disable karna aur lock karna ek hi cheez hai?" Nahi.

- **Disabled:** admin ne account band kiya. User bilkul login nahi kar sakta.
- **Locked out:** account ab bhi enabled hai, lekin user ne **bohat dafa ghalat password** daala, is liye Windows ne kuch der ke liye rok diya (jaise banking app 24 ghante ke liye lock kar deti hai).

## Part 7 — Teenon servers ko network par jorna

Ab teenon servers ko jorte hain taake woh ek doosre ko "Hello" keh sakein. Instructor ne IP addressing dobara nahi parhayi (Azure class mein ho chuki thi); IP addressing ki slides woh **OneDrive** par share karenge.

### "Host" kya hai?

**Host** woh end machine hai jis ke baare mein aap parh rahe ho. Is class mein hosts **Windows servers** hain. Linux class mein yeh RHEL/Ubuntu machines hotin, aur VMware class mein ESXi hosts. **Routers aur switches** jaise network devices ko host nahi kehte.

### Sawal jawab: kya Windows mein SSH hai?

Ek student ne poocha ke kya Linux ki tarah doosri Windows machine mein "SSH" kar sakte hain. Instructor ne kaha: command line ke liye **Telnet**; graphical ke liye **RDP** (Remote Desktop), jaise Linux graphics ke liye **VNC** (maslan TigerVNC) use karta hai. (*Dobara check karne wali baatein* dekhein: naye Windows mein SSH maujood hai.)

### IP plan

Hum ek **class C** private network use karte hain (hamare 3 servers ke liye kaafi):

| Server | IP address | Subnet mask | Default gateway | DNS |
| --- | --- | --- | --- | --- |
| Server 2019 | 192.168.0.**101** | 255.255.255.0 | 192.168.0.1 | khali (ya 192.168.0.1) |
| Server 2022 | 192.168.0.**102** | 255.255.255.0 | 192.168.0.1 | khali (ya 192.168.0.1) |
| Server 2025 | 192.168.0.**103** | 255.255.255.0 | 192.168.0.1 | khali (ya 192.168.0.1) |

- Woh **.101** se shuru karte hain kyun ke un ke apne network mein **.1 se .100** doosre devices aur services (jaise DHCP pool) ke liye use ho rahe hain. Agar do machines ko **ek hi IP** mil jaye to **conflict** hota hai aur koi bhi theek se nahi chalti. Un ki misaal: agar pehle bachay ka naam "Chintu" hai to doosre ka naam Chintu nahi rakhte; "Pintu" rakhte hain.
- **Gateway** = aap ke router ka IP. Company mein IP, gateway aur DNS **network team** deti hai; aap sirf wohi daalte ho jo woh dein.
- **DNS** abhi **khali** chhor sakte ho, kyun ke abhi hamara apna DNS server nahi hai. Internet chahiye to un ke network mein gateway IP kaafi hai.

### Har server par steps

1. Network icon par right-click → **Open Network & Internet settings → Change adapter options** (ya **Win+R → `ncpa.cpl`**).
2. Un ki har VM mein **do network cards (LAN cards)** hain. Ek kaafi hai; unhon ne doosra **disable** kar diya. (Zyada cards baad mein **NLB** aur **clustering** ke liye chahiye honge.)
3. Optional check: **Status → Details** mein har card ka **MAC address** (physical address) nazar aata hai. Har card ka alag hota hai (un ke ek ka aakhir …25 aur doosre ka …2F tha).
4. Active card par right-click → **Properties** → **Internet Protocol Version 4 (TCP/IPv4)** select karo (abhi IPv6 use nahi kar rahe) → **Properties**.
5. **Use the following IP address** chuno, IP likho. **Tab** dabane par **subnet mask** khud aa jaata hai. Gateway likho (aur chaho to DNS) → **OK → Close**.

### Firewall band karna (sirf lab)

Jab tak firewall ijazat na de, servers ek doosre ko jawab nahi dete. Lab ke liye instructor ne usay band kar diya:

1. Control Panel → **Windows Defender Firewall → Turn Windows Defender Firewall on or off**.
2. **Private** aur **Public** dono network settings ke liye **Turn off** chuno → **OK**.

Yeh teenon servers par karo. (Zyada mehfooz tareeqa *Dobara check karne wali baatein* mein hai.)

### Ping se test

1. Kisi bhi server par **cmd** kholo (2025 par *Terminal* likhne se PowerShell khulta hai; Command Prompt ke liye **cmd** likho).
2. `ping 192.168.0.101` likho (kisi padosi ka IP) → Enter.
3. **Reply from 192.168.0.101…** ka matlab servers baat kar rahe hain. Baaqi IPs bhi try karo.

**Aasaan alfaaz mein:** ek network + alag alag IPs + firewall ping ki ijazat de = servers Hello keh sakte hain.

## Part 8 — Nayi disk volume (partition) banana

Aam request: "Users ke liye D/E drive bana do." Hum users ko kehte hain ke **C: mein kabhi data na rakhein**.

- C: **system/admin drive** hai; Windows mein masla aaye to wahan ka data ja sakta hai.
- **Group Policy** se aap users ko C: kholne se bhi rok sakte ho ("you are not authorized").

### Steps (Disk Management)

1. **Computer Management → Storage → Disk Management** kholo.
2. Un ki disk **250 GB** thi: **100 GB** C: ke paas, **150 GB unallocated** (khali, abhi drive nahi bani).
3. **Unallocated** jagah par right-click → **New Simple Volume… → Next**.
4. **Size MB mein.** Windows **1 GB = 1024 MB** ginta hai, to 20 GB = 20 × 1024 = **20480** MB.
5. **Drive letter:** E (D: pehle se liya hua tha, aam taur par CD/DVD drive ke paas) → Next.
6. **File system:** NTFS (table dekho) → **Volume label:** *Data* → **Perform a quick format** tick karo → Next → **Finish**.
7. **This PC** mein check karo: nayi E: drive aa gayi.

**Unallocated jagah nahi hai?** Virtual server par hypervisor mein disk add/bari karo (virtualization class). Physical server par nayi hard disk lagao. Ek student ne poocha ke un ke laptop mein sirf C: drive hai, kya woh bhi yeh kar sakte hain: haan, agar khali jagah ho.

### Wizard mein file systems

| File system | Instructor ne kya kaha |
| --- | --- |
| **FAT (FAT32)** | Asli security nahi. Sirf data hide ya read-only kar sakte ho. User permissions nahi. |
| **NTFS** | Har **user ya group** ke hisaab se permissions laga sakte ho. **Compression** bhi milta hai. Aam choice; hum ne yahi chuna. |
| **ReFS** | "NTFS se bhi advanced". Unhon ne kaha data encrypted rehta hai aur BitLocker se muqabla kiya (neeche correction dekho). |

### Format ke options

- **Quick format:** tez. Naya, khali file system bana deta hai.
- **Full (aahista) format:** instructor ne isay "low-level / zero formatting" kaha jis mein tracks aur sectors dobara bante hain (correction dekho).
- **Enable file and folder compression:** sirf **NTFS** ke saath milta hai (FAT aur ReFS par grey). 1 GB ki file disk par shayad 900–950 MB le, data par depend karta hai. Unhon ne yeh off rakha.

## Part 9 — Folder permissions (Security tab, NTFS)

Demo ka setup: Server 2019 par ek folder **E:\Data**, aur do local users: **Khalid** aur **Vergank** (instructor ka naam).

### Pehla test: koi permission nahi lagi

- Workgroup mein login screen ki left side par **saare local users** nazar aate hain; ek chuno.
- **Khalid** se login: E: khol sake, *Khalid* naam ka folder aur *personal.txt* file ("Hello this is test file") bana sake.
- **Vergank** se login: woh bhi files bana sake. Koi extra security na ho to har koi sab kuch kar sakta hai.
- **Administrator** (full power) saare users ke folders aur files dekh sakta hai.
- Tip: normal user ke desktop par **Alt+F4** se sign-out/shut-down wala box aata hai. Dhyan rahe: VMware window mein ghalti se Alt+F4 server band kar sakta hai.

### Permissions lagana

Maqsad: **Khalid = sirf read**, **Vergank = koi access nahi**.

1. Folder (ya drive) par right-click → **Properties → Security → Edit… → Add…**
2. User ka naam (**Khalid**) likho → **Check Names** → OK.
3. Khalid ke liye **Allow: Read & execute** (aur Read, List folder contents) tick karo. Write ya Modify mat do.
4. Vergank ko **Add** karo aur Full control ke saamne **Deny** tick karo → **Apply** → Yes → OK.

### Test

- **Vergank** E: khol leta hai (drive par koi pabandi nahi thi) lekin **Data** kholne par **You don't have permission** aata hai. **Advanced** / **Auditing** / **Effective Access** mein bhi Windows **administrator credentials** maangta hai. User khud ko permission nahi de sakta.
- **Khalid** folder khol kar saari files parh sakta hai (Vergank ki purani file bhi), lekin badal ya delete nahi kar sakta. Agar woh Security tab par **Edit** dabaye to Windows **administrator ka password** maangta hai. Instructor ne mazaaq mein kaha: "administrator bhai se yaari dosti karni paregi."

## Part 10 — Groups (Local Users and Groups)

Har user ko alag alag permission dena yaad rakhna mushkil hai. Is ki jagah **groups** ko do.

1. Computer Management → Local Users and Groups → **Groups**. Kuch groups by default pehle se bane hote hain.
2. Right-click → **New Group**. Unhon ne **Security** (Khalid security team mein kaam karte hain) aur **network team** (Vergank network team mein) banaye. "Network" naam pehle se built-in tha, is liye "network team" rakha.
3. Members **Add** karo (Khalid → Security, Vergank → network team) → **Create**.
4. Folder ke **Security** tab se purani user permissions (Khalid aur Vergank) **remove** karo aur un ki jagah **groups** add karo.

**Faida:** network team mein naya banda aaye to bas usay group mein daal do. Group ka saara access usay khud ba khud mil jaata hai. Yaad nahi rakhna parta ke kis user ko kahan permission di thi.

## Part 11 — Folder ko network par share karna

Ab folder **doosre server** (2022 ya 2025) se kholte hain.

### Folder share karo (Server 2019 par)

1. Folder par right-click → **Properties → Sharing → Advanced Sharing…**
2. **Share this folder** tick karo (share name: *Data*) → **Permissions**.
3. Pehli koshish: **Everyone** hataya aur **Advanced → Find Now** aur Ctrl+click se Khalid (Read) aur Vergank (Deny) add kiye.
4. Workgroup mein yeh theek se nahi chala (credential ka sahi prompt nahi aaya). To unhon ne badal diya: share permissions = **Everyone** (allowed), aur asli control **Security** tab par **groups** ke saath rakha: **Security = Read & execute**, **network team = Deny**.

**Class ka usool:** **Security** tab machine par access control karta hai; **Advanced Sharing** network par access control karta hai. (Domain mein sirf sharing permissions bhi aaram se chal jaati hain.)

### Doosre server se share kholo

1. Server 2022/2025 par **Win+R** dabao aur **UNC path** likho: `\\192.168.0.101\Data` → Enter.
2. Masla: woh 2022/2025 ke **Administrator** se login the, jis ka 2019 ke accounts se koi lena dena nahi. Workgroup mein har machine ke apne accounts hote hain.
3. Hal: doosre server par **same user, same password** ke saath banao, phir us user se login karo:
   `net user Khalid India@123 /add`
4. Nateeja:
   - **Vergank** (network team, Deny) → access denied ka box.
   - **Khalid** (Security, Read) → folder khul jaata hai, files parh sakta hai; **delete** karne ki koshish nakaam, "Try again" bhi nakaam.

### Ek baat: audit policy

Aage hum ek Group Policy parhenge jis ka naam **audit policy** hai. Agar read-only permission wala user files delete karne ki koshish kare, to woh **koshishein log ho jaati hain**, aur admin unhein dekh sakta hai (aur user ko is baare mein email bhi kar sakta hai). Jaise ghar ke gate ke taale par ungliyon ke nishaan: pata chal jaata hai ke kisi ne chhuwa hai.

## Career ki baatein

- Admin ki zindagi: aam dinon mein kaam halka hota hai (coffee, gup shup, "increment nahi ho raha"). Lekin jab **escalation** aati hai ("bomb phat gaya", jaise jab Microsoft ke data center ki kharabi se services par asar para), to theek hone tak kaam karte ho, lunch ho ya dinner. Isi liye weekend ke baad Monday ki subah tension wali lag sakti hai.
- Saal ke zyada hisse mein servers aaram se chalte hain; build aur decommission ke kaam lehron mein aate hain. Project par depend karta hai.
- Instructor ka tareeqa: **theory + practical + aap ki apni lab practice** ka mel. In teenon mein se ek bhi kam ho to class utni achhi nahi chalti.

## Dobara check karne wali baatein (exam vs class)

Class ki kuch baatein aasaan karke kahi gayin ya Windows asal mein waise kaam nahi karta. Sahi version yaad karein. Yeh meri apni maloomat se hain, abhi taaza check nahi kiya, is liye Microsoft Learn se tasdeeq kar lein.

| Class mein kaha gaya | Asal mein kya hai |
| --- | --- |
| Lab snapshot (maslan "DNS") delete karo to lab ki changes mit jaati hain | VMware mein snapshot delete karne se aap ki **mojooda haalat rehti hai**, sirf restore point hat-ta hai (data merge ho jaata hai). Lab ki changes phenkne ke liye pehle "Fresh server" snapshot par **Revert to** karo, **phir** lab snapshot delete karo. |
| Snapshots VMs ko mehfooz rakhne ka tareeqa | Lab ke liye achha hai, lekin snapshot **backup nahi**. Yeh original disk files par depend karta hai; woh kho jayen ya corrupt ho jayen to snapshot bekaar hai. |
| VM files hide karne se unauthorized log unhein nahi dekh sakte | Hidden files dikhana aasaan hai (File Explorer mein "Hidden items"). Is se sirf ghalti kam hoti hai. |
| UAC ka default upar se teesri position hai | Default **doosri** position hai ("Notify me only when apps try to make changes to my computer"). Never notify sab se neeche hai. |
| `compmgmt.ms` chalao | Command **`compmgmt.msc`** hai (".msc" = Microsoft Management Console snap-in). |
| Windows mein Telnet hai, SSH nahi | Windows Server 2019+ mein **OpenSSH client** hota hai, aur **OpenSSH Server** optional feature hai. Telnet sab kuch, passwords samet, **plain text** mein bhejta hai; production mein use mat karo. RDP graphical remote tool hai. |
| Class C mein 255 hosts ho sakte hain | /24 mein 256 addresses hain lekin **254 usable** hosts (network aur broadcast address use nahi ho sakte). |
| Kuch jagah gateway/DNS IP .101 ya .103 bola gaya | Lab plan mein gateway router hai, **192.168.0.1**. Server apna ya padosi ka IP gateway nahi rakhta. |
| Ping ke liye firewall band karo | Jaldi ki lab ke liye theek hai. Zyada mehfooz tareeqa: firewall on rakho aur inbound rule **File and Printer Sharing (Echo Request - ICMPv4-In)** enable karo. Profiles bhi **teen** hain (Domain, Private, Public), do nahi. |
| ReFS data encrypt karta hai; BitLocker ReFS use karta hai | **ReFS = Resilient File System**. Yeh **reliability** ke liye hai (corruption pakarna aur theek karna, bohat bari volumes), encryption ke liye nahi. ReFS mein NTFS compression ya EFS encryption **nahi** hai. **BitLocker** poori drive encrypt karne ka alag feature hai, zyada tar NTFS volumes par. ("Razor file system" koi naam nahi.) |
| FAT sirf data read-only ya hide kar sakta hai | Sahi ke FAT mein **user/group permissions nahi**. Read-only aur hidden sirf file attributes hain. NTFS mein **EFS** file encryption bhi hai, FAT mein nahi. |
| Full format = low-level / zero formatting jo tracks aur sectors dobara banati hai | **Full format** poori volume mein **bad sectors** check karta hai (aur naye Windows mein zeros likhta hai), is liye aahista hai. Asli low-level formatting factory mein hoti hai, Windows nahi karta. |
| "Share" local ke liye, "Advanced Sharing" network ke liye | Dono **network share** banate hain. "Share…" aasaan wizard hai (NTFS permissions bhi lagata hai); **Advanced Sharing** se **share permissions** seedha control hoti hain. |
| Security tab = local, Sharing = network | Qareeb qareeb sahi. **NTFS (Security tab) permissions local aur network dono par lagti hain.** Share permissions sirf network par. Network par user ko dono mein se **zyada sakht** wali milti hai. **Deny, Allow se jeet-ta hai.** |
| Workgroup share ke liye dono servers par same user chahiye tha | Sahi, aur wajah yeh hai: workgroup mein accounts ki koi central list nahi, to Windows aap ka mojooda user name aur password file server par try karta hai ("pass-through"). Naam + password match ho to andar jaane deta hai. Poochne par file server ke credentials (`192.168.0.101\Khalid`) bhi likh sakte ho. |
| Audit ki koshishein "AD mein" log hoti hain | Workgroup mein yeh file server ke **Event Viewer ke Security log** mein jaati hain. Auditing on karni parti hai (audit policy) **aur** folder par set karni parti hai (Security → Advanced → Auditing). |
| "Lock" vs "disable" | Jaisa parhaya, sahi hai. Account lockout sirf tab hota hai jab **account lockout policy** set ho. |

**Ek aur baat:** 42 din wali maximum password age Windows ki default **local security policy** hai; company isay badal sakti hai.

## Khulasa (Summary)

Day 4 mein teen naye servers ek chhoti, chalti hui lab ban gaye aur Windows admin ke roz ke basics cover hue.

- **Lab setup:** 2019, 2022 aur 2025 par **time zone** set karo, **UAC ko Never notify (sirf lab)** karo, aur har server ko saaf **naam** do (WinSrvAsNZ-01). VMware ke andar Ctrl+Alt+Insert = Ctrl+Alt+Del. 2025 mein taskbar beech mein aur naya Start menu; 2022 aur 2025 mein Edge pehle se.
- **VMs bachao:** VM folder copy karke copy par kaam karo ("jugaad"), ya **Fresh server** snapshot aur har lab ka ek snapshot lo. Har lab ke baad Fresh server par Revert karo.
- **Workgroup vs domain:** workgroup = individual management aur sirf local accounts; domain = centralized, DNS + AD chahiye. This PC → Properties ya `sysdm.cpl` mein check karo.
- **Local users (GUI):** `compmgmt.msc` → Local Users and Groups. Chaar checkboxes yaad rakho: must change at next logon (asli users), cannot change aur never expires (service accounts), disabled (down arrow). Set Password se reset karo, phir "must change" dobara tick karo.
- **Local users (CLI):** `net user`, `/add`, `/active:no|yes`, reset ke liye `*`, `/delete`. Disabled ≠ locked.
- **Networking:** 192.168.0.101/102/103, mask 255.255.255.0, gateway 192.168.0.1. Firewall off (lab) ya ICMP allow. Test ke liye `ping`.
- **Disk:** Disk Management → unallocated jagah se New Simple Volume, size MB mein (×1024), NTFS, quick format. User ka data C: se door rakho.
- **Permissions:** Security tab = NTFS permissions (Read & execute, Deny). Users apni permissions khud nahi badal sakte. Permissions users ko nahi, **groups** ko do.
- **Sharing:** Advanced Sharing, `\\192.168.0.101\Data` se kholo. Workgroup mein dono machines par same user aur password hona chahiye. Audit policy mana ki gayi koshishein log karegi.

## Flashcards

Jawab wala column chhupao aur khud ko test karo. Jawab exam ke hisaab se sahi values par hain.

| # | Sawal | Jawab |
| --- | --- | --- |
| 1 | VMware VM ke andar Ctrl+Alt+Delete bhejne ke liye kaun si keys? | Ctrl+Alt+Insert |
| 2 | Har lab server par pehle kaun si teen settings karte hain? | Time zone, UAC ko Never notify (sirf lab), aur server ka naam |
| 3 | Kya company server par UAC ko Never notify karna chahiye? | Nahi. Sirf lab mein; production mein default level rakhein |
| 4 | Server ka naam WinSrvAsNZ-01 ka matlab? | Win = Windows, Srv = server, AsNZ = AS Network Zone, 01 = pehla server |
| 5 | Kis version mein Edge ki jagah Internet Explorer aata hai? | Windows Server 2019 (2022 aur 2025 mein Edge pehle se hai) |
| 6 | Server 2025 ke desktop par kya naya hai? | Beech mein Start button/taskbar, naya Start menu, nayi login screen, Terminal |
| 7 | VMware VM kholne ke liye kaun si file double-click karte hain? | .vmx file |
| 8 | .vmx ke ilawa saari VM files hide kyun karte hain? | Taake sirf ek file nazar aaye aur ghalti na ho. Yeh asli security nahi |
| 9 | Original VM saaf rakhne ka "jugaad" tareeqa? | VM folder naye path par copy karo, copy par lab karo, baad mein copy delete karo |
| 10 | Saaf VM rakhne ka professional tareeqa? | Snapshots: VM → Snapshot → Take Snapshot ("Fresh server"), phir har lab ka ek |
| 11 | Lab ke baad waqai saaf haalat mein wapas kaise jaate hain? | "Fresh server" snapshot par Revert karo, phir lab wala snapshot delete karo |
| 12 | Kya snapshot backup hai? | Nahi. Yeh original disk files par depend karta hai; asli backup bhi rakho |
| 13 | Windows servers kin do environments mein kaam karte hain? | Workgroup aur Domain |
| 14 | Workgroup vs domain management? | Workgroup = har machine alag se manage; domain = centralized management |
| 15 | Domain ko kaun si do "pillar" services chahiye? | DNS aur Active Directory |
| 16 | Server workgroup mein hai ya domain mein, kahan check karte hain? | This PC → Properties, ya Win+R → `sysdm.cpl` → Computer Name tab |
| 17 | Workgroup mein server par kaun se accounts login kar sakte hain? | Sirf woh local accounts jo usi server par bane hain |
| 18 | Computer Management kholne ki Run command? | `compmgmt.msc` |
| 19 | GUI mein local user kahan banate hain? | Computer Management → Local Users and Groups → Users → New User |
| 20 | "User must change password at next logon" kab tick karte hain? | Asli users ke liye, taake password sirf unhein pata ho |
| 21 | "Cannot change password" aur "never expires" kin accounts ke liye? | Service accounts (backup tools, scheduled-task scripts) |
| 22 | Windows mein password ki default maximum age? | 42 din |
| 23 | Computer Management mein disabled account kaise pehchante hain? | User ke icon par chhota sa down arrow |
| 24 | Disabled vs locked out? | Disabled = admin ne band kiya; Locked = bohat dafa ghalat password, account ab bhi enabled |
| 25 | Local users ki list dekhne ki command? | `net user` |
| 26 | User Irshad banane ki command? | `net user Irshad India@123 /add` |
| 27 | Command line se user disable / enable kaise karte hain? | `net user Irshad /active:no`  aur  `net user Irshad /active:yes` |
| 28 | Chhupi typing ke saath password reset? | `net user Irshad *` |
| 29 | Command line se local user delete karna? | `net user Irshad /delete` |
| 30 | Teen servers ka lab IP plan? | 192.168.0.101 / .102 / .103, mask 255.255.255.0, gateway 192.168.0.1 |
| 31 | Instructor ki lab mein .1 se .100 kyun nahi? | Woh pehle se use ho rahe hain; ek hi IP do dafa = IP conflict |
| 32 | Do servers aapas mein baat kar sakte hain, test karne ki command? | `ping 192.168.0.102` (kisi bhi padosi ka IP) |
| 33 | Shuru mein servers ek doosre ko ping kyun nahi kar paate? | Windows Firewall by default aane wala ping (ICMP echo) block karta hai |
| 34 | 20 GB volume ke liye kitna size likhna hai? | 20 x 1024 = 20480 MB |
| 35 | FAT vs NTFS vs ReFS, ek ek line mein? | FAT: permissions nahi; NTFS: permissions, compression, EFS; ReFS: Resilient File System, reliability ke liye |
| 36 | Quick format vs full format? | Quick = naya khali file system, tez; full = poori disk mein bad sectors bhi check, aahista |
| 37 | Allow aur Deny dono lagay hon to kaun jeet-ta hai? | Deny |
| 38 | Permissions users ki jagah groups ko kyun dete hain? | Naya member khud ba khud group ka saara access le leta hai; yaad kam rakhna parta hai |
| 39 | Security tab vs Advanced Sharing? | Security = NTFS permissions (local aur network); Advanced Sharing = share permissions (sirf network) |
| 40 | Share kaise kholte hain, aur workgroup mein kya zaroori hai? | `\\192.168.0.101\Data`; dono servers par same user name aur password hona chahiye |

## Agli class

- Pehla asli server role shuru: **DNS (Domain Name System)**, kisi bhi environment ka pehla server. Hum "server ops" ki taraf jayenge aur ek role configure karenge.
- Instructor DNS ki slides (aur IP addressing ki slides) **OneDrive** par upload karenge. Un ke channel par DNS ke recorded sessions bhi hain.
- **Homework:** aaj ke saare kaam **teenon** servers par khud practice karo: time zone, UAC, rename, snapshots, users (GUI aur `net user`), static IPs aur ping, nayi volume, groups ke saath NTFS permissions, aur doosre server se khola gaya shared folder.
