# Lab 01: Server 2019 par local users aur groups banana

**Zabaan:** [English](../English/Lab-Create-Users-Groups.md) | Roman Urdu

[← Saari labs](../../README.md) · Lab 01

## 🗺 Naqsha (poori lab ek page par)

![Lab 01 roadmap poster](../Lab-01-Roadmap-Poster-ur.png)

_Yeh bhi dekhein: [sab labs ka bara naqsha](../../Roman-Urdu/Labs-Big-Map-ur.png)._

Is lab mein aap Windows Server 2019 par **Local Users and Groups** console (`lusrmgr.msc`) se **local user accounts** aur **local groups** banate hain, phir har user ko ek group mein daalte hain. Yahi kaam `net` aur PowerShell commands se bhi seekhte hain. Yeh users aur groups **Lab 04** (NTFS permissions aur sharing) mein dobara kaam aayenge.

> **6 Dec 2026 ko asal mein kiya** apne Windows Server 2019 VM par (computer ka naam **WINSRVASNZ01**). Neeche har screenshot meri apni lab ka hai. Step 6 (command line par `net user`) 📝 **practice karni hai**.

## Pehle yeh alfaaz samjhein

| Lafz | Aasaan matlab |
| --- | --- |
| **User account** | Naam + password jis se ek banda sign in karta hai. Har bande ka apna hona chahiye. |
| **Group** | User accounts ki ek list. Permission group ko dete hain, aur har member ko mil jati hai. |
| **Local account** | Aisa account jo **sirf ek computer par** hota hai. Us computer ki apni account list mein save hota hai (jisay **SAM**, Security Account Manager kehte hain). |
| **Domain account** | **Domain controller** (Active Directory) par save account. Domain ke har computer par chalta hai. Yeh baad mein seekhenge. |
| **Workgroup** | Chhota network jis mein **domain controller nahi**. Har computer apne accounts khud sambhalta hai. Hamari lab abhi workgroup hai. |
| **Built-in accounts/groups** | Woh accounts aur groups jo Windows khud banata hai, jaise **Administrator**, **Guest**, **Administrators**, **Users**. |

### Workgroup mein local accounts: har server ki apni list

Har server ko ek alag **building** samjhein jis ka **apna guard aur apni guest list** hai. Building 2019 ki list mein naam hona building 2022 ke guard ke liye koi maani nahi rakhta.

```
WINSRVASNZ01 (2019)        Server 2022             Server 2025
  Administrator              Administrator           Administrator
  khalid                     (abhi khalid nahi)      (abhi khalid nahi)
  vergank
```

- Mere naye user ka poora naam **`WINSRVASNZ01\khalid`** hai: *computer ka naam* \ *user ka naam*. Yahi prefix batata hai ke yeh **local** account hai.
- **Lab 04 ke liye yeh kyun zaroori hai:** jab main Server 2022 se 2019 ka shared folder kholunga, to mujhe 2022 par bhi `khalid` naam ka user **usi password ke saath** banana padega, kyun ke 2022 ko 2019 ke accounts ka pata nahi. (Domain mein ek account har jagah chalta hai; companies domain isi liye use karti hain.)

### Permissions single users ke bajaye groups ko kyun dein?

Sochein network team mein 20 log hain aur 15 folders. Har bande ko har folder ki access ek ek kar ke dena = 300 settings yaad rakhni. Group ke saath:

1. **network team** group ko 15 folders ki access ek dafa dein.
2. Naya banda aaya? **Usay group mein daal dein.** Usay khud hi saare 15 folders mil jayenge.
3. Koi chala gaya? **Group se nikaal dein.** Bas.

> **Asaan usool (AGP):** **A**ccounts **G**roups mein jate hain, aur **P**ermissions groups ko di jati hain.

## Kya banayenge

| User name | Full name | Group |
| --- | --- | --- |
| `khalid` | khalid khan | **Security** (Khalid security team mein kaam karta hai) |
| `vergank` | Vergank Panchal | **network team** (Vergank network team mein kaam karta hai) |

> **"Network" ke bajaye "network team" kyun?** Windows mein pehle se **NETWORK** naam ki built-in identity hai (matlab "jo bhi network se connect ho"). Local group ka yahi naam nahi ho sakta, is liye Windows "Network" nahi manta. "network team" theek hai.

## Step 1 — Local Users and Groups kholein

1. Server 2019 par **Administrator** se sign in karein.
2. **Win + R** dabayein, **`lusrmgr.msc`** likhein, **Enter**. ("lusrmgr" = **L**ocal **Us**e**r** **M**ana**g**e**r**.)

   ![Run: lusrmgr.msc](../screenshots/01-run-lusrmgr.png)

3. Console mein do folders hain: **Users** aur **Groups**.

   ![Local Users and Groups console](../screenshots/02-lusrmgr-console.png)

> Isi cheez ko kholne ke aur tareeqe: **Server Manager → Tools → Computer Management → System Tools → Local Users and Groups**, ya Win + R → `compmgmt.msc`.

## Step 2 — User "khalid" banayein

1. **Users** par click karein. Built-in accounts nazar aate hain (**Administrator**, **DefaultAccount**, **Guest**, **WDAGUtilityAccount**) aur **vergank**, jo is lab ki meri pehli koshish se pehle hi bana hua tha.
2. Khaali jagah par right-click → **New User…**

   ![Users list, right-click → New User](../screenshots/03-users-new-user-menu.png)

3. **New User** box bharein:

   | Field | Main ne kya likha | Matlab |
   | --- | --- | --- |
   | User name | `khalid` | Sign-in naam (chhota, bina space behtar) |
   | Full name | `khalid khan` | Sign-in screen par nazar aata hai |
   | Description | (khaali) | Optional note, jaise kaam ya ticket number |
   | Password / Confirm | (mera apna password, yahan nahi likha) | Neeche diye rules poore kare |

   Aur chaar tick boxes:

   | Tick box | Kya karta hai | Lab ke liye |
   | --- | --- | --- |
   | **User must change password at next logon** | Default mein tick. User pehli dafa sign in par apna password chunta hai. | Asal zindagi mein achhi aadat |
   | User cannot change password | Sirf admin badal sakta hai | Shared/service accounts ke liye |
   | Password never expires | "Har 42 din password badlo" wala rule nahi lagta | Lab mein aasaan, asal mein nahi |
   | Account is disabled | Account hai lekin sign in nahi kar sakta | Jaise koi lambi chhutti par ho |

4. **Create**, phir **Close**. **khalid** (full name *khalid khan*) ab list mein hai.

   ![khalid ban gaya](../screenshots/04-users-khalid-created.png)

> **Windows Server par password rules (default):** kam az kam **7 characters**, in 4 mein se **3** zaroor: capital letters, small letters, numbers, symbols, aur password mein **user name nahi hona chahiye**. Misaal ka pattern: `Lab@2026x` (apna khud banayein; notes mein kabhi asli password na likhein).

## Step 3 — Group "Security" banayein aur khalid ko daalein

1. **Groups** par click karein. Bohat se built-in groups nazar aate hain (Administrators, Users, Guests, Remote Desktop Users, …). Khaali jagah par right-click → **New Group…**

   ![Groups list, right-click → New Group](../screenshots/05-groups-new-group-menu.png)

2. **Group name:** `Security` → members add karne ke liye **Add…**

   ![New Group: Security, Add dabayein](../screenshots/06-new-group-security-add.png)

3. **Select Users** mein upar ke do box check karein:
   - **Object types:** *Users or Built-in security principals* (hum users dhoond rahe hain).
   - **From this location:** **WINSRVASNZ01**, yani khud server (workgroup mein dhoondne ke liye domain nahi hota).

   Bare box mein **`khalid`** likhein.

   ![Select Users: khalid likhein](../screenshots/07-select-users-type-khalid.png)

4. **Check Names** dabayein. `khalid` badal kar **<u>WINSRVASNZ01\khalid</u>** (underline) ho jata hai. Underline = **Windows ko account mil gaya**. `WINSRVASNZ01\` wala hissa sabit karta hai ke yeh is server ka **local** account hai. **OK**.

   ![Check Names → WINSRVASNZ01\khalid](../screenshots/08-check-names-winsrvasnz01-khalid.png)

   > Agar naam underline **nahi** hota aur "Name Not Found" aata hai, to spelling ghalat hai ya user abhi bana hi nahi.

5. **khalid** ab **Members** list mein hai. **Create** dabayein.

   ![Security group, member khalid](../screenshots/09-security-member-khalid.png)

## Step 4 — Group "network team" banayein aur vergank ko daalein

Wahi steps, usi khuli New Group window mein (Create ke baad yeh khuli rehti hai, agle group ke liye tayyar):

1. **Group name:** `network team` → **Add…** → **`vergank`** likhein → **Check Names** → **WINSRVASNZ01\vergank** → **OK**.

   ![network team: Check Names → WINSRVASNZ01\vergank](../screenshots/10-network-team-check-names-vergank.png)

2. **vergank** Members list mein hai → **Create** → **Close**.

   ![network team, member vergank](../screenshots/11-network-team-member-vergank.png)

## Step 5 — Nateeja check karein

Dono naye groups Groups list ke **neeche** nazar aate hain: **network team** aur **Security**. (Built-in groups ki description hai; mere groups ki khaali hai kyun ke main ne likhi nahi.)

![Groups list: neeche network team aur Security](../screenshots/12-groups-created.png)

Members dekhne ke liye group par double-click karein, ya kisi **user** par right-click → **Properties** → **Member Of** tab se us ke groups dekhein. (khalid **Users** group mein bhi hai: har naya local user khud built-in **Users** group mein chala jata hai.)

<details><summary>Yahi kaam commands se (optional, Administrator ki tarah chalayein)</summary>

**`net` commands** (purani, Command Prompt aur PowerShell dono mein chalti hain):

```
net user khalid * /add /fullname:"khalid khan"
net localgroup "Security" /add
net localgroup "Security" khalid /add
net localgroup "network team" /add
net localgroup "network team" vergank /add

net user                      # saare local users ki list
net localgroup "Security"     # Security ke members
```

`*` ki wajah se Windows password **poochta** hai, is liye woh command history mein save nahi hota.

**PowerShell** (nayi, Server 2016 aur us ke baad):

```powershell
$pw = Read-Host "Password for khalid" -AsSecureString
New-LocalUser -Name "khalid" -FullName "khalid khan" -Password $pw
New-LocalGroup -Name "Security"
Add-LocalGroupMember -Group "Security" -Member "khalid"
New-LocalGroup -Name "network team"
Add-LocalGroupMember -Group "network team" -Member "vergank"

Get-LocalUser                          # users ki list
Get-LocalGroupMember -Group "Security" # members ki list
```

Note: GUI ke ulat, `net user` / `New-LocalUser` default mein "User must change password at next logon" tick **nahi** karte.

</details>

## Step 6 — Command line se users sambhalna (`net user`) 📝 Practice karni hai

Kabhi kabhi server par Computer Management / `lusrmgr.msc` band (blocked) hota hai. Command line hamesha chalti hai.

1. **Win + X** dabayein (ya **Start** par right-click) taake chhupa hua **power-user menu** khule.
2. **Windows PowerShell (Admin)** (ya Command Prompt (Admin)) par click karein. Yeh **Run as administrator** hona zaroori hai, warna commands "Access is denied" de kar fail hoti hain.

| Kaam | Command |
| --- | --- |
| Saare local users ki list | `net user` |
| User banana (password poochta hai, chhupa) | `net user testuser * /add` |
| User banana, password saath likh kar | `net user testuser Pa55-Example! /add` |
| User disable karna | `net user testuser /active:no` |
| User enable karna | `net user testuser /active:yes` |
| Password reset (do dafa poochta hai, chhupa) | `net user testuser *` |
| Ek user ki details | `net user testuser` |
| User delete karna | `net user testuser /delete` (ya `/del`) |

- Naye server par `net user` dikhata hai: **Administrator**, **DefaultAccount**, **Guest**, **WDAGUtilityAccount**, aur jo users aap ne banaye (mere liye: **khalid**, **vergank**).
- **`*` vs password likhna:** agar `/add` command ke andar password likh dein to woh **screen par nazar aata hai** (peeche khara banda, screenshot ya screen share dekh sakta hai) aur command history mein reh jata hai (↑ dabayein). `*` ke saath Windows poochta hai aur likhte waqt **kuch nazar nahi aata**. `*` behtar hai.
- **"The passwords do not match"**: `*` ke saath do dafa likhna hota hai aur nazar nahi aata. Bas command dobara chalayein aur dono dafa dhyan se likhein.
- `Pa55-Example!` sirf misaal hai. Notes mein kabhi asli password na likhein.

### Disabled vs locked out

Ek student ne poocha: "Kya disable karna aur lock hona ek hi cheez hai?" **Nahi.**

| | Kaun karta hai | Matlab | Wapas kaise |
| --- | --- | --- | --- |
| **Disabled** | **Admin**, jaan boojh kar | Account band hai. User bilkul sign in nahi kar sakta. | `net user name /active:yes`, ya **Account is disabled** untick |
| **Locked out** | **Windows**, khud | Account enabled hai, lekin kisi ne **bohat dafa ghalat password** likha, is liye Windows kuch der ke liye rok deta hai (jaise banking app zyada ghalat koshishon par lock kar deti hai). | Lockout ka waqt guzarne dein, ya admin user ki Properties mein **Account is locked out** untick kare |

> Lockout tab hi hota hai jab **account lockout policy** set ho (kitni ghalat koshishen, aur kitni der ke liye). Yeh security policy setting hai jo hum baad mein Group Policy ke saath dekhenge.

### Practice task (agli dafa, Server 2019 par)

- [ ] PowerShell admin ki tarah kholein (Win + X). `net user` chalayein aur list note karein.
- [ ] Test user banayein: `net user testuser * /add` (password do dafa).
- [ ] Dobara `net user`: **testuser** list mein hai. `net user testuser` mein "Account active: Yes".
- [ ] Disable karein: `net user testuser /active:no`. Sign out kar ke testuser se sign in ki koshish karein. Umeed: *"Your account has been disabled. Please see your system administrator."*
- [ ] Administrator se sign in, dobara enable: `net user testuser /active:yes`. testuser se sign in: chalta hai.
- [ ] Password reset: `net user testuser *`.
- [ ] Safai: `net user testuser /delete`, phir `net user` se check karein ke chala gaya.
- [ ] Har step ka screenshot le kar bhejein, main yahan add kar dunga.

## Verification checklist

| # | Check | Kaise | Kya nazar aana chahiye |
| --- | --- | --- | --- |
| 1 | User khalid hai | lusrmgr → Users, ya `net user` | **khalid**, full name *khalid khan* |
| 2 | User vergank hai | wahi | **vergank**, *Vergank Panchal* |
| 3 | Security mein khalid | **Security** par double-click, ya `net localgroup "Security"` | Member: **khalid** |
| 4 | network team mein vergank | **network team** par double-click | Member: **vergank** |
| 5 | Accounts local hain | Check Names ka nateeja | **WINSRVASNZ01\khalid** aur **WINSRVASNZ01\vergank** |
| 6 | khalid sign in kar sakta hai | Sign out → sign-in screen par **khalid khan** chunein | Desktop khul jata hai (pehle naya password maang sakta hai) |

## Troubleshooting

| Masla | Mumkina wajah aur hal |
| --- | --- |
| "The password does not meet the password policy requirements" | Bohat chhota ya aasaan, ya us mein user name hai. 7+ characters, aur capitals, small letters, numbers, symbols mein se 3. |
| "The user/group already exists" | Naam pehle se hai. (Mere paas vergank pehle se tha, is liye dobara nahi banaya.) |
| **Network** naam ka group nahi banta | **NETWORK** Windows ki built-in identity hai. Koi aur naam rakhein, jaise **network team**. |
| Check Names "Name Not Found" kehta hai | Spelling ghalat, user abhi bana nahi, ya **From this location** khud server nahi. |
| lusrmgr.msc kehta hai istemal nahi ho sakta | **Domain controller** par local users nahi hote; **Active Directory Users and Computers** istemal karein. (Windows 11 **Home** mein bhi lusrmgr nahi.) |
| Naya user server par sign in nahi kar pata | Normal users member/standalone server par local sign in kar sakte hain; agar ruk jaye to check karein account **disabled** to nahi, aur agar naya password maange to likhein. |

## Apni samajh check karein

1. **`lusrmgr.msc`** kya kholta hai, aur us ke do folders kaun se hain?
2. **Local** aur **domain** account mein kya farq hai?
3. **Check Names** ke baad khalid **WINSRVASNZ01\khalid** ban gaya. Dono hisson ka kya matlab hai?
4. Lab 04 mein main Server 2022 se 2019 ka share kholunga. 2022 par bhi **khalid** kyun banana padega?
5. Permissions single users ke bajaye **groups** ko kyun dein?
6. Teacher group ka naam **Network** kyun nahi rakh sake?
7. **User must change password at next logon** kya karta hai?
8. `net` aur PowerShell se **khalid** ko **Security** group mein kaise daalte hain?
9. Har naya local user khud kis group mein chala jata hai?
10. `net user testuser * /add` command mein password likhne se zyada mehfooz kyun hai?
11. **Disabled** aur **locked-out** account mein kya farq hai?
12. Kaunsi command account band karti hai, aur kaunsi wapas on karti hai?

<details><summary>Jawab</summary>

1. **Local Users and Groups** ("Local User Manager"). Folders: **Users** aur **Groups**.
2. **Local** account sirf ek computer par hota hai (us ke SAM mein). **Domain** account domain controller par hota hai aur domain ke har computer par chalta hai.
3. **WINSRVASNZ01** = computer ka naam (jahan account hai), **khalid** = user ka naam. Computer-name prefix batata hai ke yeh **local** account hai. Underline = Windows ko mil gaya.
4. **Workgroup** mein har server ke apne accounts hote hain. Server 2022 ko 2019 ke khalid ka pata nahi, is liye 2022 par **usi password ke saath khalid** banata hoon aur us se sign in karta hoon.
5. Sambhalna aasaan: permission group ko **ek dafa** dein, phir bas log add ya remove karein. Yaad nahi rakhna padta kis user ko kahan access di.
6. **NETWORK** pehle se Windows ki built-in identity hai (jo bhi network se connect ho), is liye naam le liya gaya hai. Unhon ne **network team** rakha.
7. User ki pehli sign-in par Windows usay naya password chunwata hai, taake admin ko user ka asli password pata na ho.
8. `net localgroup "Security" khalid /add` aur `Add-LocalGroupMember -Group "Security" -Member "khalid"`.
9. Built-in **Users** group.
10. `*` ke saath likhte waqt password **chhupa** rehta hai aur command history mein save nahi hota. Command mein likha password screen par nazar aata hai.
11. **Disabled** = admin ne jaan boojh kar band kiya; bilkul sign in nahi. **Locked out** = bohat ghalat passwords ke baad Windows ne khud roka; account abhi bhi enabled hai.
12. `net user name /active:no` band karti hai; `net user name /active:yes` wapas on karti hai.
</details>

## Safai (Cleanup)

Dono users aur dono groups **rakhein**: **Lab 04** (`E:\Data` par NTFS permissions aur sharing) in ko istemal karegi.

**Agli lab:** [Lab 04: NTFS permissions aur folder sharing](../../Lab-04-NTFS-Permissions-and-Sharing/)
