# Lab 05: aap ke VMware servers par DHCP (pehle ek server, phir do servers ke saath 80/20)

**Zabaan (Language):** [English](../English/Lab-DHCP-Split-Scope.md) | Roman Urdu

> **Note:** Button aur menu ke naam English mein hi likhe gaye hain, kyun ke screen par aap ko English mein hi nazar aayenge.

Yeh lab Day 06 ki class wala kaam dohrati hai, phir homework karti hai: do DHCP servers jo **80/20 rule** ke saath ek network share karte hain, aur ek test jis mein ek server band ho jata hai. Aaram se karein; har step batata hai ke aap ko kya nazar aana chahiye.

[← Sab labs](../../README.md) · Lab 05 · Class notes: [Day 06](../../../Day-06-DHCP-Installation-and-Configuration/Class-notes/Roman-Urdu/Wintel-day-06-12-05-26-ur.md)

> 🔄 **Jari hai** (Dec 9, 2026 ko shuru). Aap ke apne screenshots aur jo ghaltiyan hon, woh har step mein saath saath daal di jayengi.

## 🗺 Naqsha (poori lab ek page par)

![Lab 05 roadmap poster](../Lab-05-Roadmap-Poster-ur.png)

## ✅ Meri progress

- [ ] Shuru se pehle: teenon VMs ka snapshot `before-DHCP`, aur 2025 ki settings likh lein (static `192.168.0.103`, mask `255.255.255.0`, gateway `192.168.0.1`, DNS `192.168.0.1`)
- [x] Step 1: VMnet1 par VMware ka DHCP band
- [x] Step 2: 2019 (.101) par DHCP role install
- [x] Step 3: Scope **ASNZ-Lab** bana aur active (.121–.200)
- [ ] Step 4: Client 2025 ko .101 se IP mila
- [ ] Step 5: Reservation, Deny filter, Backup aur Restore
- [ ] Step 6: Server 2022 (.102) .201–.220 deta hai
- [ ] Step 7: Disaster test pass (client ko .102 se IP mila)
- [ ] Safai: 2025 wapas static .103, 2019 par DHCP dobara start

## 🤔 Khud check karein (shuru se pehle)

**Sawal 1. VMware ka DHCP kyun band karte hain?**
Aap ka jawab: *"Do servers jawab dein = gharbar. Sirf hamara jawab de."* ✅ Bilkul sahi.

**Sawal 2. Dono servers ki ranges overlap kyun nahi honi chahiye?**
Aap ka jawab tha *"backup/restore"*. Yeh sahi nahi: backup aur restore alag cheez hai (Step 5).
Asal wajah: agar dono servers **ek hi address** de sakein, to server 01 PC-A ko `.150` de aur server 02 PC-B ko bhi `.150` de de. Do PCs, ek IP = **IP conflict**, aur dono ka network band. Exclusions ranges ko alag rakhti hain (.121–.200 aur .201–.220), is liye aisa kabhi nahi hota.

## Aap kya banayenge

| VM | IP (static) | Is lab mein kaam |
| --- | --- | --- |
| Windows Server 2019 | `192.168.0.101` | **DHCP Server 01** (80% addresses deta hai) + Day 05 wala hamara DNS server |
| Windows Server 2022 | `192.168.0.102` | **DHCP Server 02** (20% deta hai) |
| Windows Server 2025 (ya koi Windows 10/11 VM) | test ke liye **automatic** par | **Client** |

**Address plan** (network `192.168.0.0/24`, mask `255.255.255.0`):

| Range | Kis ke liye |
| --- | --- |
| `192.168.0.1` | Gateway (router) |
| `192.168.0.2 – .120` | Fixed IPs: hamare servers (.101–.103) aur aane wale servers ki jagah |
| `192.168.0.121 – .200` | **Server 01** deta hai (80 addresses = 80%) |
| `192.168.0.201 – .220` | **Server 02** deta hai (20 addresses = 20%) |
| `192.168.0.221 – .254` | Faaltu, koi nahi deta |

Dono servers par **same scope** (`192.168.0.1 – 192.168.0.254`) hai. **Exclusions** tay karti hain ke har ek kaun sa hissa de, is liye dono kabhi same IP nahi dete.

## Shuru karne se pehle (5 minute)

1. Har VM ka **snapshot** lein: VMware → VM par right-click → **Snapshot → Take Snapshot** → naam `before-DHCP`. Kuch ghalat ho to wapas ja sakte hain.
2. Client VM (Server 2025) par `ipconfig /all` chalayein aur us ka IP, mask, gateway aur DNS **likh lein**. Aakhir mein wapas lagana hai, kyun ke yeh Day 05 wala aap ka stub DNS server hai.
3. Teenon VMs **Host-only** par hon: VM → **Settings → Network Adapter → Host-only**.

## Step 1 — VMware ka apna DHCP band karein (host PC par)

VMware ka Host-only network par apna chhota DHCP server hota hai. Chalu rahe to client ko Windows server ki jagah VMware se `192.168.126.128` jaisa address milta hai (class mein yahi hua).

1. VMware Workstation → **Edit → Virtual Network Editor**.
2. **Change Settings** par click (admin chahiye; Yes dabayein).
3. **VMnet1** (Host-only) chunein.
4. "Use local DHCP service to distribute IP address to VMs" ko **untick** karein.
5. **Apply → OK**.

> Yaad rakhein: VMnet0 = Bridged, VMnet1 = Host-only, VMnet8 = NAT.

### 📸 Maine kya kiya (Dec 9, 2026)

**1. Edit menu** VMware Workstation mein (meri VMs **labs** folder mein hain: WinSRV-2019, WinSRV-2025, Windows Server 2022).

![Edit menu](../screenshots/01-vmware-edit-menu.png)

**2. Virtual Network Editor** pehle sirf dekhne ke liye khulta hai. Sab grey hota hai jab tak **Change Settings** na dabayein (shield = admin).

![Change Settings](../screenshots/02-vne-change-settings.png)

**3. Pehle:** VMnet1 par DHCP **Enabled**, aur "Use local DHCP service..." wala box tick hai.

![VMnet1 DHCP enabled](../screenshots/03-vmnet1-dhcp-enabled.png)

**4. Box untick** karein. VMnet1 ka DHCP column **-** (band) ho jata hai. Phir **Apply**.

![Unticked](../screenshots/04-vmnet1-dhcp-unticked.png)

**5. Apply ke baad:** VMnet1 DHCP **-**. Ho gaya. ✅

![Done](../screenshots/05-vmnet1-dhcp-off-done.png)

> 💡 **Meri VMs kis VMnet par hain?** Maine teenon VMs check kin (screenshots Step 2 ke "pehle check" hisse mein): har Network Adapter par sirf **Host-only** likha hai, aur sirf Host-only ka matlab hamesha **VMnet1**. To VMnet1 hi band karna sahi tha. ✅
>
> Lekin VMnet1 ka subnet 192.168.**38**.0 hai aur mere servers 192.168.**0**.x use karte hain. Phir bhi kaam kyun karta hai? Kyun ke servers ke IPs **static** hain. VMnet ka subnet sirf VMware ke apne DHCP (aur host PC ke adapter) ke liye hota hai. Hamari VMs apne IP khud rakhti hain, is liye kisi bhi subnet par aapas mein baat kar sakti hain, bas sab ek hi subnet par hon. VMnet2 (192.168.0.0) ek alag, istemal na hone wala Host-only network hai, aur us ka DHCP bhi band hai.
>
> VMnet8 (NAT) abhi bhi Enabled hai. Koi baat nahi: hamari VMs NAT par nahi hain.

## Step 2 — Server 2019 (Server 01) par DHCP install karein

1. **Server Manager → Manage → Add Roles and Features**.
2. Next → **Role-based or feature-based installation** → Next → yahi server chunein → Next.
3. **DHCP Server** tick → **Add Features** → Next, Next, Next → **Install**. Restart nahi chahiye.
4. Khatam hone par Server Manager mein **peela flag** → **Complete DHCP configuration** → Next → **Commit** → Close. (Is se DHCP Administrators aur DHCP Users groups bante hain. Workgroup mein authorize karne ko kuch nahi.)
5. Console kholein: `Win + R` → **`dhcpmgmt.msc`**.

**Nazar aana chahiye:** aap ke server ka naam, neeche **IPv4** aur **IPv6**.

<details><summary>Yahi kaam PowerShell mein (optional)</summary>

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
```
</details>


### 📸 Maine kya kiya (Dec 9, 2026)

**Pehle check: teenon VMs Host-only par.** VM → **Settings → Network Adapter**. Teeno par **Host-only** (= VMnet1).

![2019 Host-only](../screenshots/06-2019-network-adapter-host-only.png)

![2022 Host-only](../screenshots/07-2022-network-adapter-host-only.png)

![2025 Host-only](../screenshots/08-2025-network-adapter-host-only.png)

**2019 par extra adapter.** WinSRV-2019 par ek purana **Network Adapter 2** tha. Maine **Connected** untick kiya taake gharbar na kare.

![2019 Network Adapter 2 disconnected](../screenshots/09-2019-adapter2-disconnected.png)

> ⚠️ **Ghalti theek karein:** Network Adapter 2 par "**Connect at power on**" abhi tick hai. Matlab VM agli baar start ho to yeh wapas jud jayega. Isay bhi untick karein (ya zaroorat na ho to **Remove**).

**1. Before You Begin** → Next. (Yaad dilata hai: mazboot admin password aur **static IP**. Dono hamare paas hain.)

![Before you begin](../screenshots/10-wizard-before-you-begin.png)

**2. Role-based or feature-based installation** → Next.

![Role-based](../screenshots/11-wizard-role-based.png)

**3. Server chunein:** WINSRVASNZ01, 192.168.0.101, Windows Server 2019 → Next.

![Select server](../screenshots/12-wizard-select-server.png)

**4. DHCP Server tick.**

![Tick DHCP Server](../screenshots/13-wizard-tick-dhcp-server.png)

**5. Add Features** (DHCP ke management tools saath aate hain).

![Add Features](../screenshots/14-wizard-add-features.png)

**6. Features page:** kuch extra tick nahi → Next (aur DHCP Server info page par bhi Next).

![Features](../screenshots/15-wizard-features-next.png)

**7. Confirm → Install.**

![Confirm](../screenshots/16-wizard-confirm-install.png)

> 💡 Maine **"Restart the destination server automatically if required"** tick kiya. Lab mein theek hai (DHCP ko restart chahiye bhi nahi). Company mein ijazat ke baghair kabhi nahi: live server ka achanak restart sab ka kaam rok deta hai.

**8. Install ho raha hai...**

![Installing](../screenshots/17-wizard-installing.png)

**9. "Configuration required. Installation succeeded on WINSRVASNZ01."** Agla: **Complete DHCP configuration** par click (upar sub-step 4).

![Installation succeeded](../screenshots/18-install-succeeded.png)

## Step 3 — Server 01 par scope banayein

**IPv4 → New Scope** par right-click → Next.

| Wizard page | Kya likhna hai |
| --- | --- |
| Scope Name | Name: `ASNZ-Lab` · Description: aaj ki tareekh (company mein: CTASK number) |
| IP Address Range | Start `192.168.0.1` · End `192.168.0.254` · Length `24` · Mask `255.255.255.0` |
| Add Exclusions | `192.168.0.1` – `192.168.0.120` → **Add**, phir `192.168.0.201` – `192.168.0.254` → **Add** |
| Lease Duration | 0 din, **9** ghante, 0 minute |
| Configure DHCP Options | **Yes, I want to configure these options now** |
| Router (Default Gateway) | `192.168.0.1` → **Add** |
| Domain Name and DNS Servers | Parent domain `asnetworkzone.com` · IP address `192.168.0.101` → **Add** (naam se "Resolve" na chale to bas IP likh dein: hum workgroup mein hain) |
| WINS Servers | khaali chhor dein → Next |
| Activate Scope | **Yes, I want to activate this scope now** |

**Finish** dabayein.

**Nazar aana chahiye:** `Scope [192.168.0.0] ASNZ-Lab` bina laal arrow ke. **Address Pool** kholein: range aur aap ki dono exclusions nazar aayengi.

<details><summary>Yahi kaam PowerShell mein (optional)</summary>

```powershell
Add-DhcpServerv4Scope -Name "ASNZ-Lab" -StartRange 192.168.0.1 -EndRange 192.168.0.254 -SubnetMask 255.255.255.0 -LeaseDuration 0.09:00:00 -State Active
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.1   -EndRange 192.168.0.120
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.201 -EndRange 192.168.0.254
Set-DhcpServerv4OptionValue -ScopeId 192.168.0.0 -Router 192.168.0.1 -DnsServer 192.168.0.101 -DnsDomain asnetworkzone.com -Force
```
</details>

### 📸 Maine kya kiya (Dec 9, 2026)

**1. DHCP console kholein** (`dhcpmgmt.msc`). Pehle sirf server ka naam **winsrvasnz01** dikhta hai.

![DHCP console](../screenshots/19-dhcp-console-opened.png)

**2. Isay kholein (expand):** **IPv4** aur **IPv6** aate hain (hara tick = service chal rahi hai).

![IPv4 and IPv6](../screenshots/20-console-ipv4-ipv6.png)

**3. IPv4 par jaldi right-click:** menu chhota hai aur **New Scope** grey hai.

![New Scope greyed](../screenshots/21-new-scope-greyed.png)

> 💡 **Grey kyun?** Console abhi IPv4 load kar raha tha. Pehle arrow se **IPv4 expand** karein (Server Options, Policies, Filters nazar aate hain), phir dobara right-click.

![IPv4 expanded](../screenshots/22-ipv4-expanded.png)

**4. Ab IPv4 par right-click → New Scope...** (poora menu aata hai).

![New Scope](../screenshots/23-ipv4-new-scope.png)

**5. Welcome** → Next.

![Welcome](../screenshots/24-new-scope-welcome.png)

**6. Scope Name:** `ASNZ-Lab`, description = tareekh → Next.

![Scope name](../screenshots/25-scope-name-asnz-lab.png)

**7. IP Address Range:** ⚠️ yahan meri ghalti, neeche box dekhein.

![Range typo](../screenshots/26-mistake-range-typo.png)

![Error](../screenshots/27-mistake-range-error.png)

> ❌ **Meri ghalti: IP range mein typo.** Maine Start **198**.168.0.1 aur End **191**.168.0.254 likha. Windows ne kaha: *"The starting address is not valid for this range. Make sure that the host ID is not 0."*
>
> **Kyun:** mask /24 mein pehle 3 numbers **network** hissa hain, aur Start aur End mein ek jaise hone chahiye. 198.168.0 aur 191.168.0 do alag networks hain, is liye Windows in se ek range nahi bana sakta. ("Host ID" wali baat bas aam message hai.)
>
> **Hal:** OK dabayein, aur Start `192.168.0.1` aur End `192.168.0.254` likhein. Length **24**, mask **255.255.255.0** hi rahe.
>
> **Sabaq:** Next se pehle IPs dobara parh lein. Lab 02 mein bhi yahi typo hua tha (gateway mein 192 ki jagah 198), to 192 mera "do baar check" number hai. 😉

**8. Add Exclusions:** list mein `192.168.0.1 to 192.168.0.120` aur `192.168.0.201 to 192.168.0.254`. Delay **0** rahe (yeh Server 01 hai, pehle jawab de) → Next.

![Exclusions](../screenshots/28-exclusions-added.png)

**9. Lease Duration:** 0 din, **9** ghante, 0 minute → Next.

![Lease 9 hours](../screenshots/29-lease-9-hours.png)

**10. Configure DHCP Options:** **Yes, I want to configure these options now** → Next.

![Options yes](../screenshots/30-configure-options-yes.png)

**11. Router (Default Gateway):** `192.168.0.1` → **Add** → Next.

![Router](../screenshots/31-router-gateway.png)

**12. Domain Name and DNS Servers:** parent domain `asnetworkzone.com`, IP `192.168.0.101` → **Add**.

![DNS page](../screenshots/32-dns-page.png)

![Not a valid DNS address](../screenshots/33-dns-not-valid-warning.png)

> 💡 **Seekhne ki baat: DNS page par do hairaniyan**
>
> **a) `192.168.0.1` pehle se list mein tha.** Maine nahi likha. Wizard server ke apne network card se DNS copy karta hai, aur 2019 ke NIC par Lab 02 se DNS = .1 hai. Lekin **.1 gateway hai, DNS server nahi**. `192.168.0.1` select → **Remove**, taake clients ko sirf `192.168.0.101` mile.
>
> **b) "The IP Address 192.168.0.101 is not a valid DNS address, do you still want to add it?"** Add dabane par wizard us address se ek DNS sawal poochta hai. Kisi ne jawab nahi diya, kyun ke **2019 par DNS role nahi hai** (dashboard dekhein: *Roles: 2* = DHCP + File and Storage). **Yes** dabayein: is lab ke liye theek hai. Clients ko phir bhi DNS server .101 milega; bas jab tak wahan DNS install na ho, naam nahi dhoondega. (Company mein clients ko aisa DNS server dein jo sach mein kaam kare.)

**13. DNS page par doosri koshish:** maine `192.168.0.1` dobara add karne ki koshish ki aur wahi warning aayi. Is baar **No** dabaya (gateway DNS server nahi hai).

![Gateway warning, No](../screenshots/34-readd-gateway-warning-no.png)

**14. Meri DNS list:** ⚠️ ek aur typo, neeche box dekhein.

![DNS typo](../screenshots/35-mistake-dns-typo-198-162.png)

> ❌ **Meri ghalti: DNS address mein typo.** List mein **192.168**.0.101 ki jagah **198.162**.0.101 hai. Is baar do numbers ghalat! Clients aise DNS server se poochte jo hai hi nahi.
>
> **Behtareen hal (isi page par):** isay select → **Remove**, `192.168.0.101` likhein → **Add** (pehle ki tarah "not a valid DNS address" par **Yes**).
>
> **Wizard ke baad hal (jo maine kiya):** DHCP console → **IPv4 → Scope [192.168.0.0] ASNZ-Lab → Scope Options** → **006 DNS Servers** par double-click → `198.162.0.101` select → **Remove** → `192.168.0.101` likhein → **Add** (warning par Yes) → **OK**.
>
> PowerShell tareeqa: `Set-DhcpServerv4OptionValue -ScopeId 192.168.0.0 -DnsServer 192.168.0.101 -Force`
>
> **Sabaq:** yeh mera teesra 192 ki jagah 198 wala typo hai (Lab 02 gateway, Step 3 range, aur ab DNS). Har Next se pehle har IP zor se parhein: "one-nine-**two** dot one-six-**eight**".

**15. WINS Servers:** khali chhorein → Next. (WINS purana naam system hai; hum use nahi karte.)

![WINS empty](../screenshots/36-wins-empty.png)

**16. Activate Scope:** **Yes, I want to activate this scope now** → Next.

![Activate](../screenshots/37-activate-scope-yes.png)

**17. Finish.** (Text mein **failover** ka zikr hai. Yeh do servers mein scope share karne ka doosra tareeqa hai; hum 80/20 split use kar rahe hain.)

![Finish](../screenshots/38-wizard-finish.png)

**18. Scope console mein** IPv4 ke neeche aa gaya. ✅ Isay kholein aur **Address Pool** mein range aur dono exclusions dekhein, aur **Scope Options** mein check karein 003 Router = .1 aur 006 DNS = .101.

![Scope in console](../screenshots/39-scope-in-console.png)


**19. DNS typo theek karna.** Scope → **Scope Options** mein 3 options: **003 Router**, **006 DNS Servers** aur **015 DNS Domain Name** (jo asnetworkzone.com humne likha tha).

![Scope Options](../screenshots/40-scope-options-list.png)

![Delete on 006](../screenshots/41-mistake-delete-006.png)

> ❌ **Meri ghalti: Properties ki jagah Delete.** Maine **006 DNS Servers** par right-click kar ke **Delete** chuna. Is se ghalat IP nahi, **poora option** hat jata hai, aur clients ko **koi** DNS server nahi milta.
>
> **Yaad rakhein:** option **badalne** ke liye double-click (ya right-click → **Properties**). **Delete** = poori cheez phenk dena.
>
> **Wapas kaise laaya:** **Scope Options** par right-click → **Configure Options...** → **006 DNS Servers** tick → IP `192.168.0.101` → **Add** → warning par **Yes** → **OK**.

![Configure Options, tick 006](../screenshots/42-configure-options-tick-006.png)

![Add, Yes](../screenshots/43-006-add-yes.png)

**20. Aakhri Scope Options:** 003 Router, 006 DNS Servers, 015 DNS Domain Name. ✅ Step 3 mukammal!

![Final scope options](../screenshots/44-scope-options-final.png)


## Step 4 — Client se test karein

Client VM (Server 2025) par:

1. `Win + R` → `ncpa.cpl` → adapter par right-click → **Properties** → **Internet Protocol Version 4** → **Obtain an IP address automatically** aur **Obtain DNS server address automatically** → OK → Close.
2. **Command Prompt as administrator** kholein aur chalayein:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

**Nazar aana chahiye:**

- IPv4 Address `192.168.0.121` (exclusions ke baad pehla khaali address)
- DHCP Enabled: **Yes**
- DHCP Server: **192.168.0.101**
- Default Gateway `192.168.0.1`, DNS Servers `192.168.0.101`
- Lease Obtained / Lease Expires mein 9 ghante ka farq

Server 01 par **Address Leases** par click (F5 dabayein): client apne IP aur MAC address ke saath nazar aayega.

## Step 5 — Practice: reservation, filter, backup

**Reservation**

1. Address Leases → client par right-click → **Add to Reservation**. *Ya* Reservations → **New Reservation**: naam `Boss-PC`, IP `192.168.0.150`, MAC address (`ipconfig /all` ke "Physical Address" se copy; dashes theek hain), Supported types **Both** → Add.
2. Client par: `ipconfig /release` phir `ipconfig /renew` → ab reserved IP milta hai.

**Deny filter**

1. **Filters → Deny** → right-click → **Enable**.
2. Deny par right-click → **New Filter** → client ka MAC paste → Add.
3. Client par: `ipconfig /release` aur `ipconfig /renew` → **fail hota hai** (aur shayad `169.254.x.x` address dikhaye).
4. Filter delete karein aur Deny phir disable karein, phir renew: client ko IP wapas mil jata hai.

**Backup aur restore**

1. Server ke naam par right-click → **Backup** → `C:\Windows\System32\dhcp\backup` rehne dein → OK.
2. Banayi hui reservation delete karein.
3. Server par right-click → **Restore** → wahi folder → OK → **Yes** (DHCP service restart hoti hai).
4. Refresh karein: reservation wapas aa gayi.

## Step 6 — Server 2022 par Server 02 lagayein (20%)

1. Server 2022 par DHCP role bilkul **Step 2** ki tarah install karein.
2. **Step 3** jaisa **same** scope banayein (same naam, range `192.168.0.1 – .254`, `/24`, 9 ghante, same router aur DNS), lekin **exclusions** yeh lagayein:
   - `192.168.0.1` – `192.168.0.200`
   - `192.168.0.221` – `192.168.0.254`

   Yani Server 02 sirf `192.168.0.201 – .220` de sakta hai.

<details><summary>Server 02 ke liye PowerShell (optional)</summary>

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerv4Scope -Name "ASNZ-Lab" -StartRange 192.168.0.1 -EndRange 192.168.0.254 -SubnetMask 255.255.255.0 -LeaseDuration 0.09:00:00 -State Active
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.1   -EndRange 192.168.0.200
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.221 -EndRange 192.168.0.254
Set-DhcpServerv4OptionValue -ScopeId 192.168.0.0 -Router 192.168.0.1 -DnsServer 192.168.0.101 -DnsDomain asnetworkzone.com -Force
```
</details>

> **Jaan lein:** reservation **ek** server par hoti hai. Company mein same reservation **dono** DHCP servers par banayein, taake ek server band ho tab bhi device ko apna fixed IP mile.

## Step 7 — Asli test: Server 01 band ho jaye

1. Pehle Server 01 se reservation hata dein (taake client phir aam client ho).
2. **Server 2019** par DHCP rokein: PowerShell as admin → `Stop-Service DHCPServer` (ya VM band kar dein).
3. **Client** par:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

**Nazar aana chahiye:** `192.168.0.201` aur `192.168.0.220` ke darmiyan address, aur **DHCP Server: 192.168.0.102**. Server 02 ne kaam sambhal liya. 🎉

4. Server 01 phir chalayein: `Start-Service DHCPServer`.

**Sochiye:** agar Server 01 band hone ke dauran 25 naye laptops aa jayein to? Sirf 20 ko address milega. Isi liye kuch companies 70/30 ya 60/40 chunti hain, ya **DHCP Failover** (Windows Server 2012+) use karti hain taake dono servers poori range share karein.

## Verification checklist

| Check | Kya aana chahiye |
| --- | --- |
| Client `ipconfig /all`, dono servers chalu | IP `.121 – .200` mein (ya `.201 – .220` agar Server 02 ne pehle jawab diya), DHCP Server = `.101` ya `.102` |
| Server 01 band | IP `.201 – .220` mein, DHCP Server = `192.168.0.102` |
| Har server par Address Leases | Client apne MAC aur lease expiry ke saath |
| VMware address nahi | Kabhi `192.168.126.x` nahi (VMnet1 DHCP band hai) |

## Troubleshooting

| Masla | Mumkin wajah aur hal |
| --- | --- |
| Client ko `192.168.126.x` milta hai | VMnet1 par VMware ka DHCP abhi chalu hai. **Step 1** karein, phir client ka adapter disable/enable. |
| Client ko `169.254.x.x` milta hai | Kisi DHCP server ne jawab nahi diya: scope **activate** nahi (laal arrow), DHCP service band, us ke MAC par **Deny** filter, ya VMs alag networks par (check karein sab **Host-only** par hain). |
| Scope par laal neeche wala arrow | Scope par right-click → **Activate**. |
| DNS page par "Resolve" `asnetworkzone.com` nahi dhoondta | Workgroup mein yeh aam hai. DNS server ka IP likhein aur **Add** dabayein. |
| Client ko IP mila lekin internet nahi | Theek hai: Host-only mein internet nahi, aur `192.168.0.1` is lab mein sirf farzi gateway hai. |
| `Set-DhcpServerv4OptionValue` DNS server par error deta hai | `-Force` lagayein (check chhor deta hai), ya dekhein ke `192.168.0.101` par DNS service chal rahi hai. |
| Restore kehta hai service ruk jayegi | Aam baat hai. DHCP ruk kar dobara chalti hai. Company mein sirf approval ke saath karein. |

## Safai (Cleanup)

1. Client par shuru mein likha hua **static** IP, mask, gateway aur DNS wapas lagayein.
2. Chahein to dono servers par DHCP role rehne dein (aage kaam aayega), ya **`before-DHCP` snapshot par wapas** chale jayein.
3. Doosri labs ke liye Bridged ya NAT use karni hon to VMnet1 ka DHCP wapas on kar sakte hain. Hamara Windows DHCP sirf usi network par kaam karta hai jahan us ke servers hain.

---

[← All labs](../../README.md) · [Day 06 notes](../../../Day-06-DHCP-Installation-and-Configuration/Class-notes/Roman-Urdu/Wintel-day-06-12-05-26-ur.md)
