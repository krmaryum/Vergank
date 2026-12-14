# Lab 06: DHCP ko Server 2019 se Server 2025 par muntaqil karna

**Zabaan (Language):** [English](../English/Lab-Move-DHCP-to-2025.md) | Roman Urdu

> **Note:** Button aur menu ke naam English mein hi likhe gaye hain, kyun ke screen par aap ko English mein hi nazar aayenge.

Lab 05 mein maine Server 2019 ko DHCP server banaya tha. Day 06 ki class mein mere teacher (Vergank Panchal) ne **Server 2025** ko DHCP server banaya. Is lab mein main 2019 se DHCP **hatata** hoon aur 2025 par **dobara banata** hoon, bilkul teacher wali settings ke saath.

[← Sab labs](../../README.md) · Lab 06 · Is se pehle: [Lab 05 (DHCP split scope)](../../Lab-05-DHCP-Split-Scope/Roman-Urdu/Lab-DHCP-Split-Scope-ur.md)

> ✅ **Mukammal** (Dec 12–13, 2026). Mere apne 46 screenshots, ghaltiyon aur unke hal ke saath.

## 🗺 Naqsha (poori lab ek page par)

![Lab 06 roadmap poster](../Lab-06-Roadmap-Poster-ur.png)

## ✅ Meri progress

- [x] Step 1: 2019 ka snapshot, phir DHCP role hatana (restart ho gaya)
- [x] Step 2: Check karna ke VMware ka apna DHCP abhi bhi band hai
- [x] Step 3: 2025 (.103) par DHCP install
- [x] Step 4: Complete DHCP configuration
- [x] Step 5: Scope `ASNetworkZone Lab` banana
- [x] Step 6: 2022 client se test (`ipconfig /release`, `/renew`)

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

**Scope kya hai?** **Scope** IP addresses ki woh list hai jo DHCP server ek network par de sakta hai, **aur** woh settings jo har PC ko IP ke saath milti hain (gateway, DNS, domain, lease ka waqt). Ek network = ek scope.

1. Pehle backup: snapshot `before-scope`, **ya** 2025 band kar ke uska folder copy karein (main copy use karta hoon). Copy Step 4 ke **baad** ki honi chahiye.
2. `Win + R` → **`dhcpmgmt.msc`**.
3. Server expand karein, phir **IPv4 expand** karein (Server Options, Policies, Filters nazar aate hain).
4. **IPv4** par right-click → **New Scope...** → Next.

| Wizard page | Kya likhein | Matlab |
| --- | --- | --- |
| Scope Name | Name `ASNetworkZone Lab` · Description: tareekh | Naam taake aage aane wale admins ko pata ho yeh scope kis liye hai. Company mein: department/VLAN ka naam aur CTASK number |
| IP Address Range | Start `192.168.0.1` · End `192.168.0.254` · Length `24` · Mask `255.255.255.0` | Is network ke addresses ka poora **"dabba"**. `/24` = pehle 24 bits (`192.168.0`) network, aakhri hissa (`1–254`) hosts ke liye |
| Add Exclusions | `192.168.0.1`–`192.168.0.20` aur `192.168.0.101`–`192.168.0.103` | **Dabbe ke andar** ke woh addresses jo DHCP **kabhi** na de: gateway, servers aur doosre static IPs |
| Lease Duration | 0 din, 9 ghante, 0 minute | PC kitni dair IP **udhaar** le sakta hai (8 ghante shift + 1 ghanta) |
| Configure DHCP Options | Yes, abhi configure karein | |
| Router (Default Gateway) | `192.168.0.1` | Option **003**: network se bahar ka darwaza |
| Domain Name and DNS Servers | `asnetworkzone.com` · `192.168.0.101`, `192.168.0.102` | Options **015** aur **006**: phone book servers |
| WINS Servers | khaali | WINS purana hai; aaj koi use nahi karta |
| Activate Scope | Yes, abhi activate | Inactive scope kuch nahi deta (laal neeche arrow) |

> 💡 **Range aur exclusions, aasaan alfaaz mein:** **range** 254 addresses ka dabba hai. **Exclusions** woh hain jo hum dabbe se nikaal dete hain kyun ke fixed devices pehle se use kar rahe hain. DHCP sirf baaqi dene: `.21–.100` aur `.104–.254`.

<details><summary>Yehi kaam PowerShell mein (seekhne ke liye)</summary>

```powershell
Add-DhcpServerv4Scope -Name "ASNetworkZone Lab" -StartRange 192.168.0.1 -EndRange 192.168.0.254 -SubnetMask 255.255.255.0 -LeaseDuration 0.09:00:00 -State Active
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.1   -EndRange 192.168.0.20
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.101 -EndRange 192.168.0.103
Set-DhcpServerv4OptionValue -ScopeId 192.168.0.0 -Router 192.168.0.1 -DnsServer 192.168.0.101,192.168.0.102 -DnsDomain asnetworkzone.com
```

- `0.09:00:00` = 0 din, 09 ghante, 00 minute, 00 second.
- **ScopeId** `192.168.0.0` = network address, scope ki "ID".
- Agar wizard se scope bana chuke hain to yeh na chalayen: scope do dafa banega aur error aayega.
</details>

**Check karein (yeh chalayen):**

```powershell
Get-DhcpServerv4Scope
Get-DhcpServerv4ExclusionRange
Get-DhcpServerv4OptionValue -ScopeId 192.168.0.0
```

### 📸 Maine kya kiya (Dec 13, 2026)

**1. PowerShell se `dhcpmgmt.msc`** console kholta hai. Server **winsrvasz03.asnetworkzone.com** dikhta hai: Lab 07 wala DNS suffix kaam kar raha hai. Maine pehle **IPv4** expand kiya, is liye poora menu aaya → **New Scope...**

![New Scope menu](../screenshots/21-dhcpmgmt-ipv4-new-scope.png)

**2. Welcome** → Next.

![Welcome](../screenshots/22-new-scope-welcome.png)

**3. Scope Name:** `ASNetworkZone Lab`, description `14 Dec 2026`. → Next.

![Scope name](../screenshots/23-scope-name.png)

**4. IP Address Range:** `192.168.0.1` – `192.168.0.254`, length **24** → mask **255.255.255.0** khud aa gaya. ✅

![IP address range](../screenshots/24-ip-address-range.png)

**5. Add Exclusions and Delay:** maine `192.168.0.1 to 192.168.0.20` aur `192.168.0.101 to 192.168.0.103` add kiye. Dono list mein hain. ✅ Subnet delay **0** rehta hai.

![Exclusions](../screenshots/25-exclusions-two-ranges.png)

> 💡 **Subnet delay** = yeh server client ko jawab dene se pehle kitne millisecond intezar kare. Jab do DHCP servers ek network share karein aur aap chahein ke ek pehle jawab de, tab use hota hai. Ek server ho to **0** rakhein.

**6. Lease Duration:** 0 din, **9** ghante, 0 minute. ✅

![Lease 9 ghante](../screenshots/26-lease-9-hours.png)

**7. Configure DHCP Options:** **Yes, I want to configure these options now**. *Options* = woh extra settings jo har PC ko IP ke saath milti hain.

![Configure options](../screenshots/27-configure-options-yes.png)

**8. Router (Default Gateway):** `192.168.0.1` → Add. ✅ (option 003)

![Router](../screenshots/28-router-gateway-1.png)

**9. Domain Name and DNS Servers:** parent domain `asnetworkzone.com`. Maine **Server name** mein `winsrvasz02` likha aur **Resolve** dabaya: Windows ne khud uska IP dhoond liya. Is se sabit hota hai ke mera DNS (Lab 07) kaam kar raha hai. 🎉

![DNS list mein .103 pehle se](../screenshots/29-dns-list-103-prefilled.png)

> ❌ **Dhyan: `192.168.0.103` list mein sab se upar pehle se tha.** Maine nahi likha. Wizard **DHCP server ki apni network settings se DNS servers copy karta hai**, aur Lab 07 ke baad 2025 khud ko point karta hai (`.103`).
> 2025 ke paas sirf **stub** zone hai (sirf jaanta hai asal DNS kahan hai, phir `.101` se poochta hai). Clients ko seedha **poore** zone wale servers ke paas jana chahiye. PC hamesha **sab se upar** wale DNS server se pehle poochta hai, is liye tarteeb zaroori hai.
> **Hal:** `192.168.0.103` select → **Remove**.

**10. Theek karne ke baad:** `192.168.0.101` (upar, primary) aur `192.168.0.102` (secondary). ✅ (options 015 aur 006)

![DNS theek](../screenshots/30-dns-fixed-101-102.png)

**11. WINS Servers:** khaali → Next. *WINS DNS se pehle ka purana naam system hai. Aaj koi use nahi karta.*

![WINS khaali](../screenshots/31-wins-empty.png)

**12. Activate Scope:** **Yes, I want to activate this scope now**. *Inactive scope kuch nahi deta.*

![Activate](../screenshots/32-activate-scope-yes.png)

**13. Finish.** Aakhri page **failover** ka zikr karta hai (do DHCP servers ek scope share karein). Yeh baad ka topic hai.

![Finish](../screenshots/33-wizard-finish.png)

**14. Address Pool:** hari arrow wali line **distribution range** `192.168.0.1–.254` hai. Do **laal X** wali lines **exclusions** hain (`.1–.20` aur `.101–.103`). Laal X = "yeh kabhi mat do".

![Address pool](../screenshots/34-address-pool.png)

**15. Scope Options:** **003 Router**, **006 DNS Servers**, **015 DNS Domain Name**. ✅

![Scope options](../screenshots/35-scope-options-003-006-015.png)

**16. PowerShell checks:** State **Active**, LeaseDuration **09:00:00**, dono exclusion ranges, aur options **3, 6, 15**. Option **51 Lease = 32400** bhi hai: lease **seconds** mein (9 × 60 × 60 = 32400). ✅

![PowerShell checks](../screenshots/36-powershell-checks.png)

## Step 6 — 2022 client se test

**Yahan kya hota hai?** Client poochta hai "Kya koi DHCP server hai?" (**broadcast**), aur 2025 jawab deta hai. Yeh **DORA** hai: **D**iscover → **O**ffer → **R**equest → **A**cknowledge.

1. 2022 par **pehle static settings likh lein**: `ipconfig /all` (Cleanup mein wapas lagayenge).
2. `ncpa.cpl` → adapter → Properties → **IPv4** → **Obtain an IP address automatically** **aur** **Obtain DNS server address automatically** → OK.
3. Admin PowerShell mein:

```powershell
ipconfig /release
ipconfig /renew
ipconfig /all
```

| Command | Kya karti hai |
| --- | --- |
| `ipconfig /release` | IP DHCP server ko wapas deti hai (thori dair PC ke paas IP nahi hota) |
| `ipconfig /renew` | Dobara IP maangti hai: DORA hota hai |
| `ipconfig /all` | Sab kuch dikhati hai, **DHCP Server** aur **Lease Obtained / Expires** samait |

4. 2025 par: DHCP console → Scope → **Address Leases**, ya:

```powershell
Get-DhcpServerv4Lease -ScopeId 192.168.0.0
```

**2022 par nazar aana chahiye:** DHCP Enabled **Yes**, IPv4 **192.168.0.21**, DHCP Server **192.168.0.103**, DNS Servers **192.168.0.101, 192.168.0.102**, lease **9 ghante**.

### 📸 Maine kya kiya (Dec 13, 2026)

**1. Pehle:** 2022 static hai: DHCP Enabled **No**, `192.168.0.102`, DNS `.102` aur `.101`. Baad mein wapas lagane ke liye save kiya.

![2022 pehle](../screenshots/37-2022-before-static-102.png)

![2022 IPv4 static pehle](../screenshots/38-2022-ipv4-static-before.png)

**2. Maine IP automatic kiya lekin DNS manual chhor diya** (pehli koshish).

![IP auto, DNS manual](../screenshots/39-2022-ipv4-auto-ip-dns-manual.png)

**3. Kaam kar gaya!** IPv4 **192.168.0.21** (excluded `.1–.20` ke baad pehla khaali IP), **DHCP Server 192.168.0.103** (2025 se ✅), lease 10:56 PM → 7:56 AM = **9 ghante**, Connection-specific DNS Suffix **asnetworkzone.com** (option 015 ✅). Lekin **DNS Servers** abhi bhi `.102`, `.101` the: jo maine haath se likhe, DHCP se nahi.

![.103 se .21 mila](../screenshots/40-2022-got-21-from-103.png)

> 💡 **Sabaq:** "Obtain an IP automatically" aur "Obtain DNS automatically" **do alag choices** hain. Agar DNS manual rahe to PC scope ka option 006 nazar-andaaz karta hai.

**4. Maine Obtain DNS server address automatically bhi chuna.**

![IP aur DNS auto](../screenshots/41-2022-ipv4-auto-ip-and-dns.png)

**5. Ab DNS Servers = 192.168.0.101, 192.168.0.102**, option 006 wali tarteeb mein. ✅ Sab kuch DHCP se aata hai.

![DHCP se DNS](../screenshots/42-2022-dns-from-dhcp-101-102.png)

**6. `/release` → `/renew` → `/all`:** release ke baad IP line khaali; renew ke baad **dobara 192.168.0.21** mila, naye Lease Obtained waqt (11:02 PM) ke saath.

![Release aur renew](../screenshots/43-2022-release-renew-all.png)

> 💡 **Wahi IP dobara kyun?** DHCP server har client ko uske **MAC address** (Physical Address `00-0C-29-48-59-C1`) se yaad rakhta hai. Agar woh IP abhi khaali ho to wahi PC usay wapas paata hai.

**7. 2025 par `Get-DhcpServerv4Lease`** dikhata hai `192.168.0.21`, MAC `00-0c-29-48-59-c1`, **WINSRVASZ02**, **Active**. ✅

![2025 par lease](../screenshots/44-2025-get-dhcpserverv4lease.png)

## Safai (Cleanup) — 2022 ko wapas static karna

2022 mera **secondary DNS server** hai, is liye uska IP dobara fixed hona chahiye.

1. `ipconfig /release` (`.21` tameez se wapas).
2. `ncpa.cpl` → IPv4 → **Use the following IP address**: `192.168.0.102` · `255.255.255.0` · gateway `192.168.0.1` · Preferred DNS `192.168.0.102` · Alternate DNS `192.168.0.101`.
3. Check: `ipconfig /all` → DHCP Enabled **No**, aur `nslookup winsrvasz01` → `192.168.0.101`.

<details><summary>DNS wala hissa PowerShell mein (optional)</summary>

```powershell
Set-DnsClientServerAddress -InterfaceAlias Ethernet0 -ServerAddresses 192.168.0.102,192.168.0.101
```
</details>

### 📸 Maine kya kiya (Dec 13, 2026)

![Typo 10.101](../screenshots/45-2022-mistake-dns-10-101.png)

> ❌ **Meri ghalti: Alternate DNS mein typo.** Maine `192.168.0.101` ke bajaye `192.168.**10**.101` likha. Yeh address **doosre network** ka hai jo meri lab mein hai hi nahi. Kuch nahi toota kyun ke `.102` pehle jawab deta hai, is liye aisa typo bohat dair chhupa reh sakta hai. Agar kabhi `.102` band ho to 2022 ko koi DNS server nahi milega.
> **Sabaq:** settings badalne ke baad hamesha `ipconfig /all` **line by line** parhein. (Lab 02 wale `198` typo jaisa sabaq.)

**Theek kiya:** DNS `192.168.0.102`, `192.168.0.101`, DHCP Enabled **No**, aur `nslookup winsrvasz01` **192.168.0.101** jawab deta hai (server WINSRVASZ02 se). ✅ Lab mukammal! 🏁

![Theek aur nslookup](../screenshots/46-2022-fixed-dns-nslookup.png)

## 🤔 Khud check karein

**Sawal 1. 2025 par banane se *pehle* 2019 se DHCP kyun hatate hain?**
Jawab: taake is range ko sirf **ek** DHCP server de. Ek hi range wale do servers ek IP do PCs ko de sakte hain (IP conflict).

**Sawal 2. DHCP role hatane se 2019 ka apna IP badalta hai?**
Jawab: nahi. 2019 ka static `192.168.0.101` wahi rehta hai.

**Sawal 3. Virtual Network Editor ke DHCP column mein "-" ka kya matlab hai?**
Jawab: us network par VMware ka apna DHCP **band** hai.

**Sawal 4. Teacher ne sirf .103 exclude kiya, hum .101 aur .102 kyun?**
Jawab: 2019 aur 2022 inhe static IP ke taur par use karte hain. Range ke andar **har** static IP exclude karein.

**Sawal 5. Wizard mein DNS list se .103 kyun hataya?**
Jawab: wizard ne 2025 ki apni settings se copy kiya. 2025 ke paas sirf **stub** zone hai. Clients ko poore zone wale servers (.101, .102) use karne chahiye, aur sab se upar wala pehle poocha jata hai.

**Sawal 6. Client ko IP DHCP se mila lekin DNS purana likha hua hai. Kyun?**
Jawab: "Obtain DNS server address automatically" nahi chuna tha. IP aur DNS do alag choices hain.

**Sawal 7. `ipconfig /all` ki kaunsi line batati hai lease kis server ne di?**
Jawab: **DHCP Server . . . : 192.168.0.103**.

## Masle aur hal (Troubleshooting)

| Kya nazar aata hai | Kyun | Hal |
| --- | --- | --- |
| "Remove Roles" nahi mil raha | Aap ne Add wizard khola hai | Uske pehle page par **Start the Remove Roles and Features Wizard** link dabayen, ya Manage → Remove Roles and Features |
| Hatane ke baad bhi Server Manager mein DHCP hai | Abhi restart nahi hua | Server restart karein |
| Client ko `192.168.126.x` milta hai | VMware ka DHCP on hai | Virtual Network Editor → VMnet1 → "Use local DHCP service" ka tick hatayen |
| Kuch kharab ho gaya | — | Snapshot `before-removing-DHCP` par revert karein |
| New Scope grey hai | IPv4 abhi load nahi hua | Pehle IPv4 expand, phir right-click |
| DNS list mein `.103` khud aa gaya | Wizard server ki apni DNS settings copy karta hai | Select → Remove; `.101` upar rakhein |
| Client ko `169.254.x.x` milta hai | Kisi DHCP server ne jawab nahi diya | Scope active? Service chal rahi (`Get-Service DHCPServer`)? Wahi VMnet? |
| Client ka DNS nahi badalta | DNS abhi bhi manual | IPv4 → Obtain DNS server address automatically |
| DNS chalta hai lekin server IP ajeeb | Typo (jaise `192.168.10.101`) | `ipconfig /all` line by line parhein aur theek karein |
