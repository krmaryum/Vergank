# Lab 06: DHCP ko Server 2019 se Server 2025 par muntaqil karna

**Zabaan (Language):** [English](../English/Lab-Move-DHCP-to-2025.md) | Roman Urdu

> **Note:** Button aur menu ke naam English mein hi likhe gaye hain, kyun ke screen par aap ko English mein hi nazar aayenge.

Lab 05 mein maine Server 2019 ko DHCP server banaya tha. Day 06 ki class mein mere teacher (Vergank Panchal) ne **Server 2025** ko DHCP server banaya. Is lab mein main 2019 se DHCP **hatata** hoon aur 2025 par **dobara banata** hoon, bilkul teacher wali settings ke saath.

[← Sab labs](../../README.md) · Lab 06 · Is se pehle: [Lab 05 (DHCP split scope)](../../Lab-05-DHCP-Split-Scope/Roman-Urdu/Lab-DHCP-Split-Scope-ur.md)

> 🔄 **Jari hai** (Dec 12, 2026 ko shuru). Mere screenshots aur ghaltiyan har step mein saath saath daali ja rahi hain.

## 🗺 Naqsha (poori lab ek page par)

![Lab 06 roadmap poster](../Lab-06-Roadmap-Poster-ur.png)

## ✅ Meri progress

- [x] Step 1: 2019 ka snapshot, phir DHCP role hatana (restart ho gaya)
- [x] Step 2: Check karna ke VMware ka apna DHCP abhi bhi band hai
- [x] Step 3: 2025 (.103) par DHCP install
- [x] Step 4: Complete DHCP configuration
- [ ] Step 5: Scope `ASNetworkZone Lab` banana
- [ ] Step 6: 2022 client se test (`ipconfig /release`, `/renew`)

## Is lab mein kya badalta hai

| VM | IP | Pehle (Lab 05) | Baad mein (Lab 06) |
| --- | --- | --- | --- |
| Windows Server 2019 | `192.168.0.101` (static) | DHCP server | **DHCP nahi**. Aam server |
| Windows Server 2022 | `192.168.0.102` (static) | Doosre DHCP ka plan | Test ke liye **client** |
| Windows Server 2025 | `192.168.0.103` (static) | Client | **DHCP server** |

> 💡 **DHCP server ka apna IP static kyun hona chahiye?** Yeh baaqi sab ko address deta hai. Agar iska apna address badal jaye to clients ise hamesha dhoond nahi payenge. Is liye DHCP server ka IP hamesha **fixed** hota hai.

**Teacher ka scope (Day 06 class), jo hum 2025 par banayenge:**

| Setting | Value |
| --- | --- |
| Scope name | `ASNetworkZone Lab` (description: tareekh) |
| Range | `192.168.0.1` – `192.168.0.254`, mask `255.255.255.0` (/24) |
| Exclusions | Teacher: `192.168.0.1` – `192.168.0.20` aur `192.168.0.103`. **Mere:** `192.168.0.1` – `192.168.0.20` aur `192.168.0.101` – `192.168.0.103` |
| Lease | 9 ghante (8 ghante ki shift + 1 ghanta) |
| Router (gateway) | `192.168.0.1` |
| Domain / DNS | `asnetworkzone.com` / Teacher: `192.168.0.103`. **Mere:** `192.168.0.101`, phir `192.168.0.102` (Lab 07 ke baad dono ke paas poora zone hai) |
| Activate | Haan |

> 💡 **Main .101 aur .102 bhi kyun exclude karta hoon?** Meri lab mein 2019 (`.101`) aur 2022 (`.102`) yeh addresses **static** IP ke taur par use karte hain. Agar DHCP `.101` kisi PC ko de de to 2019 se takrayega (IP conflict). Usool: range ke andar **har static IP exclude karein**.

## Step 1 — Server 2019 se DHCP hatana

**Kyun hatayen?** Agar do DHCP servers ek hi waqt mein ek hi range dein, to woh **ek IP do PCs ko** de sakte hain. Ise **IP conflict** kehte hain, aur dono PCs ka network chala jata hai. Is liye pehle purana server band karte hain, phir naya banate hain.

**1a. Pehle snapshot.** VMware mein 2019 VM par click → **VM → Snapshot → Take Snapshot** → naam `before-removing-DHCP`. Snapshot ek **save point** hai: kuch ghalat ho jaye to isi lamhe par wapas ja sakte hain.

**1b. Role hatayen:**

1. **Server Manager → Manage → Remove Roles and Features**.
2. **Before You Begin** → Next.
3. **Server Selection** → aap ka server pehle se select hai → Next.
4. **Server Roles** → **DHCP Server ka tick hatayen**. Popup **DHCP Server Tools** bhi hatane ka poochta hai → **Remove Features**. → Next.
5. **Features** → kuch na badlein → Next.
6. **Confirmation** → **Restart the destination server automatically if required** par tick → **Remove**.
7. Intezar karein. Server khud restart hoga.

**Aap ko yeh nazar aana chahiye:** restart ke baad Server Manager ke left menu se **DHCP** ghayab ho chuka hai.

> 💡 DHCP hatane se 2019 ka apna static IP (`192.168.0.101`) **nahi** badalta. Bas 2019 doosre computers ko IP dena band kar deta hai.

<details><summary>Yehi kaam PowerShell mein (optional)</summary>

```powershell
Uninstall-WindowsFeature DHCP -IncludeManagementTools -Restart
```
</details>

### 📸 Maine kya kiya (Dec 12, 2026)

**1. Aadat se maine Add Roles and Features khol liya.** Koi masla nahi: uske pehle page par link hai **"Start the Remove Roles and Features Wizard"**. Maine us par click kiya.

![Add wizard ke andar Remove link](../screenshots/01-add-wizard-remove-link.png)

**2. Remove wizard khul gaya.** Is ki checklist yaad dilati hai: role ka data save karein, settings doosre server par le jayen, users ko downtime ka batayen. Company mein yeh sab change ticket mein plan hota hai. → Next.

![Remove wizard: Before you begin](../screenshots/02-remove-wizard-before-you-begin.png)

**3. Server Selection:** **WINSRVASNZ01, 192.168.0.101, Windows Server 2019 Datacenter**. Sahi server. ✅ → Next.

![Server selection](../screenshots/03-server-selection-2019-101.png)

**4. Server Roles:** **DHCP Server** par tick hai, kyun ke yeh install hai.

![DHCP Server ticked](../screenshots/04-dhcp-server-ticked-before.png)

**5. Maine tick hataya.** Popup ne **DHCP Server Tools** (management console) hatane ka poocha. Maine **Remove Features** dabaya: ab 2019 DHCP manage nahi karega.

![DHCP tools popup](../screenshots/05-remove-dhcp-tools-popup.png)

**6. Ab DHCP Server par tick nahi hai.** → Next.

![DHCP Server unticked](../screenshots/06-dhcp-server-unticked.png)

**7. Features:** kuch nahi badla. → Next.

![Features page](../screenshots/07-features-no-change.png)

**8. Confirmation:** list mein **DHCP Server** aur **DHCP Server Tools** hain. Maine **Restart automatically if required** par tick kiya. → **Remove**.

![Confirm removal](../screenshots/08-confirm-removal-auto-restart.png)

**9. Removal chal raha hai.**

![Removal progress](../screenshots/09-removal-progress.png)

**10. 2019 ne removal mukammal karne ke liye khud restart kiya.** Yeh normal hai.

![Restarting](../screenshots/10-2019-restarting.png)

## Step 2 — Check karein ke VMware ka apna DHCP abhi bhi band hai (host PC)

VMware ki apni chhoti si DHCP service hoti hai. Agar woh on ho to client ko hamare Windows server ke bajaye VMware se ghalat IP milta hai, jaise `192.168.126.x`. Maine Lab 05 (Dec 9) mein ise band kar diya tha, is liye yeh sirf check hai.

1. VMware Workstation → **Edit → Virtual Network Editor**.
2. **Change Settings** (admin, Yes dabayen).
3. **VMnet1** (Host-only) par click.
4. **"Use local DHCP service to distribute IP address to VMs"** par tick **nahi** hona chahiye. Agar tick hai: hatayen → **Apply → OK**. Agar nahi: **Cancel**.

### 📸 Maine kya kiya (Dec 12, 2026)

**1. Editor pehle read-only khulta hai** (sab grey). **Change Settings** dabayen (shield = admin).

![Virtual Network Editor read-only](../screenshots/11-vne-read-only.png)

**2. VMnet1 select.** **DHCP** column mein VMnet1 aur VMnet2 ke saamne **"-"** hai (= band), aur box par tick nahi. ✅ Sirf VMnet8 (NAT) Enabled hai, jo theek hai kyun ke hamare servers NAT use nahi karte. Kuch badalna nahi tha, is liye maine **Cancel** dabaya.

![VMnet1 DHCP off](../screenshots/12-vne-vmnet1-dhcp-off.png)

## Step 3 — Server 2025 par DHCP install karna

1. 2025 ka **snapshot**: `before-DHCP-install`.
2. **PowerShell as Administrator** kholein (Start par right-click → Terminal/PowerShell (Admin)).
3. Static IP check: `ipconfig /all` → **DHCP Enabled: No**, IPv4 `192.168.0.103`, mask `255.255.255.0`, gateway `192.168.0.1`.
4. Role install karein:

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Get-WindowsFeature DHCP*
```

- `-IncludeManagementTools` DHCP console (`dhcpmgmt.msc`) bhi install karta hai.
- `DHCP*` = har cheez jiska naam DHCP se shuru ho.

**Aap ko yeh nazar aana chahiye:** `Success True`, `Restart Needed No`, aur **[X] DHCP Server … Installed**.

### 📸 Maine kya kiya (Dec 12, 2026)

**1. 2025 par `ipconfig /all`.** Host name **WINSRVASZ03**, **DHCP Enabled: No** (static ✅), IPv4 `192.168.0.103`, mask `255.255.255.0`, gateway `192.168.0.1`. DNS `192.168.0.1` dikhata hai kyun ke maine abhi Day 05 ki DNS lab nahi ki.

![2025 par ipconfig](../screenshots/13-2025-ipconfig-static-103.png)

> 💡 Teacher ke 2025 ka naam **WinSrvAsNZ03** hai. Mera **WINSRVASZ03** hai (N nahi). Yeh DNS lab mein theek karunga, kyun ke DNS mein naam bilkul same hone chahiye.

**2. Install ho raha hai.** PowerShell mein "Collecting data…" aur progress bar. VMware par 2025 slow hai, sabar karein.

![Install progress](../screenshots/14-install-dhcp-progress.png)

**3. Mukammal:** Success **True**, Restart Needed **No**, aur `Get-WindowsFeature` mein **[X] DHCP Server, Installed**. ✅

![Install success](../screenshots/15-install-dhcp-success-installed.png)

## Step 4 — Complete DHCP configuration

```powershell
Add-DhcpServerSecurityGroup
Restart-Service DHCPServer
Get-Service DHCPServer
```

- `Add-DhcpServerSecurityGroup` local groups banata hai: **DHCP Administrators** (DHCP badal sakte hain) aur **DHCP Users** (sirf dekh sakte hain). Koi output nahi = normal.
- `Restart-Service DHCPServer` service restart karta hai taake naye groups use ho.
- `Get-Service DHCPServer` → **Running**.
- Phir Server Manager mein: peela **flag → Complete DHCP configuration → Commit → Close**, taake warning hat jaye.

> 💡 **Authorize?** Jis company mein **Active Directory** ho, wahan DHCP server ko IP dene se pehle AD mein **authorize** karna parta hai. Mere servers **workgroup** mein hain, is liye abhi authorize karne ko kuch nahi.

### 📸 Maine kya kiya (Dec 12, 2026)

**1. Teenon commands.** Peeli **"WARNING: Waiting for service … to start"** lines normal hain: Windows bas service ke wapas chalne ka intezar kar raha hai. Phir **Status: Running**. ✅

![Security groups aur service running](../screenshots/16-security-group-restart-running.png)

**2. Server Manager mein peela flag** ⚠️ (upar daayen) = "is role ki setup abhi baaqi hai".

![Peela flag](../screenshots/17-yellow-flag-warning.png)

**3. Flag par click:** *Post-deployment Configuration … Configuration required for DHCP Server at WINSRVASZ03* → **Complete DHCP configuration**.

![Complete DHCP configuration link](../screenshots/18-flag-complete-dhcp-configuration.png)

**4. Description page:** yeh **DHCP Administrators** aur **DHCP Users** banayega → **Commit**.

![Commit](../screenshots/19-post-install-wizard-commit.png)

**5. Summary:** *Creating security groups … Done* ✅ → **Close**. Yeh DHCP service restart karne ko kehta hai. Main `Restart-Service DHCPServer` pehle chala chuka tha, lekin ek dafa aur chalane mein koi harj nahi.

![Summary Done](../screenshots/20-post-install-summary-done.png)

## Step 5 — Scope banana

*(Agla step.)* `dhcpmgmt.msc` → IPv4 → **New Scope**, upar wali table ki settings ke saath.

## Step 6 — 2022 client se test

*(Agla step.)* 2022 par: IPv4 → **Obtain an IP address automatically** → `ipconfig /release` → `ipconfig /renew` → `ipconfig /all`. Use `192.168.0.21` milna chahiye aur **DHCP Server: 192.168.0.103** nazar aana chahiye.

## 🤔 Khud check karein

**Sawal 1. 2025 par banane se *pehle* 2019 se DHCP kyun hatate hain?**
Jawab: taake is range ko sirf **ek** DHCP server de. Ek hi range wale do servers ek IP do PCs ko de sakte hain (IP conflict).

**Sawal 2. DHCP role hatane se 2019 ka apna IP badalta hai?**
Jawab: nahi. 2019 ka static `192.168.0.101` wahi rehta hai.

**Sawal 3. Virtual Network Editor ke DHCP column mein "-" ka kya matlab hai?**
Jawab: us network par VMware ka apna DHCP **band** hai.

## Masle aur hal (Troubleshooting)

| Kya nazar aata hai | Kyun | Hal |
| --- | --- | --- |
| "Remove Roles" nahi mil raha | Aap ne Add wizard khola hai | Uske pehle page par **Start the Remove Roles and Features Wizard** link dabayen, ya Manage → Remove Roles and Features |
| Hatane ke baad bhi Server Manager mein DHCP hai | Abhi restart nahi hua | Server restart karein |
| Client ko `192.168.126.x` milta hai | VMware ka DHCP on hai | Virtual Network Editor → VMnet1 → "Use local DHCP service" ka tick hatayen |
| Kuch kharab ho gaya | — | Snapshot `before-removing-DHCP` par revert karein |
