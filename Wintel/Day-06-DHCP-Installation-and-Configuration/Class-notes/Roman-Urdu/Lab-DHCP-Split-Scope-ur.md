# Lab: aap ke VMware servers par DHCP (pehle ek server, phir do servers ke saath 80/20)

**Zabaan (Language):** [English](../English/Lab-DHCP-Split-Scope.md) | Roman Urdu

> **Note:** Button aur menu ke naam English mein hi likhe gaye hain, kyun ke screen par aap ko English mein hi nazar aayenge.

Yeh lab Day 06 ki class wala kaam dohrati hai, phir homework karti hai: do DHCP servers jo **80/20 rule** ke saath ek network share karte hain, aur ek test jis mein ek server band ho jata hai. Aaram se karein; har step batata hai ke aap ko kya nazar aana chahiye.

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

[← Day 06 notes](Wintel-day-06-12-05-26-ur.md)
