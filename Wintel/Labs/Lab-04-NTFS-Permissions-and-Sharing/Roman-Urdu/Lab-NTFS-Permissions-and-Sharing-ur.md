# Lab 04: NTFS permissions aur folder sharing

**Zabaan:** [English](../English/Lab-NTFS-Permissions-and-Sharing.md) | Roman Urdu

[← Saari labs](../../README.md) · Lab 04

## 🗺 Naqsha (poori lab ek page par)

![Lab 04 roadmap poster](../Lab-04-Roadmap-Poster-ur.png)

_Yeh bhi dekhein: [sab labs ka bara naqsha](../../Roman-Urdu/Labs-Big-Map-ur.png)._

Is lab mein aap ek folder (Server 2019 par `E:\Data`) mein **kaun kya kar sakta hai** yeh **NTFS permissions** (**Security** tab) se control karte hain, phir folder **share** kar ke doosre server se network par kholte hain. Is mein [Lab 01](../../Lab-01-Create-Users-Groups/) ke users aur groups aur [Lab 03](../../Lab-03-Disk-Management/) ka **E:** drive istemal hota hai.

> ✅ **Mukammal.** Part 1 aur 2 6 Dec 2026 ko Server 2019 (**WINSRVASNZ01**) par kiye. Part 4 aur 5 (sharing, aur Server 2022 se `net use` ke saath share kholna) 8 Dec 2026 ko kiye. Part 3 (Deny, Allow par bhaari) usi shaam foran baad kiya. Kuch optional local tests khaali checkboxes mein baaqi hain.

## Maqsad

| Kaun | Group (Lab 01 se) | `E:\Data` par |
| --- | --- | --- |
| **khalid** | Security | **Sirf parhna**: files kholna aur parhna, koi tabdeeli nahi, delete nahi |
| **vergank** | network team | **Bilkul access nahi** |
| Administrator | Administrators | Full control |

## Pehle yeh alfaaz samjhein

| Lafz | Aasaan matlab |
| --- | --- |
| **NTFS permissions** | NTFS drive par save rules jo batate hain ke har folder aur file ko kaun parh, badal ya delete kar sakta hai. **Security** tab par nazar aate hain. |
| **ACL / permission entry** | Folder par rules ki list (Access Control List). Har line (jaise "Users: Read & execute") ek **entry** hai. |
| **Inheritance** | Folder apne parent ke rules khud **copy** kar leta hai. `E:\Data` ko rules `E:\` se milte hain. "Inherited from E:\" likha hota hai. |
| **Explicit permission** | Rule jo **seedha** isi folder par lagaya gaya (Inherited from: **None**). |
| **Owner / CREATOR OWNER** | Jis ne file banayi woh us ka **owner** hai. Khaas entry **CREATOR OWNER** ka matlab: "jo yahan file banaye usay **apni** file par yeh rights milein". |
| **Allow / Deny** | Allow right deta hai; Deny cheen leta hai aur **Allow par bhaari** hai. |

### Do usool yaad rakhein

1. **Permissions jama hoti hain.** Agar aap do groups mein hain, to **dono groups ki saari Allow** milti hain. Ek group se Read + doosre se Write = Read **aur** Write.
2. **Deny jeet-ta hai.** **Deny** har Allow par bhaari hai. Aur agar kisi ne Allow hi nahi kiya, to bhi access nahi (yeh **implicit** deny hai, Part 3 dekhein).

---

# Part 1: Folder aur test files banana ✅

1. **Administrator** se **This PC** kholein. Lab 03 wala **Data (E:)** maujood hai.

   ![This PC: Data (E:)](../screenshots/01-this-pc-data-e.png)

2. **E:** kholein aur **`Data`** folder banayein.

   ![E:\Data ban gaya](../screenshots/02-e-data-folder-created.png)

3. Sign out karein. Sign-in screen par baayen taraf local users ki list hai: **Administrator**, **khalid khan**, **Vergank Panchal**. (Workgroup mein Windows har local user dikhata hai.) **khalid khan** se sign in karein.

   ![Sign-in screen: khalid khan](../screenshots/03-signin-screen-khalid.png)

   > ⚠️ **Class ki tip:** khaali desktop par **Alt + F4** se Shut down / Sign out box khulta hai. Dhyan: VMware window ke andar ghalti se Alt + F4 **server band** kar sakta hai.

4. `E:\Data` mein right-click → **New**. Server par menu sirf **Folder** deta hai, Text Document nahi.

   ![New menu mein sirf Folder](../screenshots/04-new-menu-only-folder.png)

   **Phir bhi text file kaise banayein:**
   - **Notepad:** Start → Notepad → kuch likhein → **File → Save As** → `E:\Data\khalid.txt`.
   - **PowerShell:** `"Hello this is khalid's test file" | Out-File E:\Data\khalid.txt`
   - ya `New-Item E:\Data\khalid.txt -ItemType File -Value "Hello"`

5. **khalid.txt** ban gayi. Abhi tak khalid `E:\Data` mein **files bana sakta hai**.

   ![khalid.txt ban gayi](../screenshots/05-khalid-txt-created.png)

6. Sign out, **Vergank Panchal** se sign in, `E:\Data` kholein, **khalid.txt** par right-click. **Delete** aur **Rename** par 🛡️ **shield** ka nishaan hai: matlab "is ke liye administrator rights chahiye".

   ![Delete aur Rename par shield](../screenshots/06-vergank-delete-has-shield.png)

7. **Delete** dabayein: **User Account Control** box **Administrator password** maangta hai. Us ke baghair vergank khalid ki file **delete nahi kar sakta**. (Agar admin password likh dein to delete **Administrator ki taraf se** hota hai, vergank ki taraf se nahi.)

   ![UAC Administrator password maangta hai](../screenshots/07-vergank-delete-asks-admin-password.png)

8. Abhi bhi vergank se, PowerShell se **vergank.txt** banayein:

   ```powershell
   "Hello, this is vergank's test file" | Out-File E:\Data\vergank.txt
   ```

   ![vergank se PowerShell Out-File](../screenshots/08-vergank-powershell-out-file.png)

9. Ab `E:\Data` mein **khalid.txt** aur **vergank.txt** dono hain.

   ![Dono test files](../screenshots/09-both-test-files.png)

### vergank file bana saka lekin khalid ki delete kyun nahi kar saka?

`E:\Data` `E:\` drive ke default rules **inherit** kar raha tha:

| Entry | Access | Normal users ke liye matlab |
| --- | --- | --- |
| Administrators | Full control | Admin sab kuch kar sakte hain |
| SYSTEM | Full control | Khud Windows |
| **Users** | **Read & execute** | Har user khol aur parh sakta hai |
| **Users** | **Special** | Har user files aur folders **bana** sakta hai |
| **CREATOR OWNER** | Full control (sirf subfolders aur files) | Jo files **aap ne** banayin un par full control, kisi aur ki par nahi |

vergank **Users** mein hai, is liye parh aur bana sakta hai. Lekin **khalid.txt khalid ki hai** (khalid us ka owner hai), is liye sirf khalid (CREATOR OWNER ke zariye) aur admins usay delete kar sakte hain. Isi liye shield aaya.

---

# Part 2: E:\Data ko band karna ("Users" hatana) ✅

1. **Administrator** se: **Data** par right-click → **Properties** → **Security**. Chaar naam: CREATOR OWNER, SYSTEM, Administrators, Users.

   ![Data Properties → Security](../screenshots/10-data-security-tab.png)

2. **Advanced** dabayein. Zyada tar entries par **Inherited from E:\\** likha hai. Inherited entries yahan remove nahi hoti, is liye pehle **Disable inheritance** dabayein.

   ![Advanced: Disable inheritance](../screenshots/11-advanced-disable-inheritance.png)

3. Windows poochta hai inherited rules ka kya karna hai. **Convert inherited permissions into explicit permissions on this object** chunein (rules ki copy rakh lo, lekin is folder ke apne rules bana kar taake edit ho sakein). Doosra option, *Remove all*, folder ko **bilkul bina rules** chhor deta.

   ![Block Inheritance: Convert](../screenshots/12-block-inheritance-convert.png)

4. Ab har entry par **Inherited from: None** hai, aur button **Enable inheritance** ban gaya hai.

   ![Convert ke baad: Inherited from None](../screenshots/13-after-convert-inherited-none.png)

5. **Users — Read & execute** select → **Remove**.

   ![Users Read & execute remove](../screenshots/14-remove-users-read-execute.png)

6. **Users — Special** select → **Remove**.

   ![Users Special remove](../screenshots/15-remove-users-special.png)

7. Sirf **Administrators**, **SYSTEM** aur **CREATOR OWNER** baaqi → **Apply**.

   ![Baaqi: Administrators, SYSTEM, CREATOR OWNER](../screenshots/16-left-admins-system-creator-owner.png)

8. Wapas **Security** tab → **Edit… → Add…** → **`Security`** likhein → **Check Names** (WINSRVASNZ01\Security ban jata hai) → **OK**. **Security** select kar ke sirf **Read & execute**, **List folder contents** aur **Read** par **Allow** tick karein (Write nahi, Modify nahi) → **Apply**.

### "Users" hatana kyun zaroori hai

**Permissions jama hoti hain.** khalid aur vergank dono built-in **Users** group ke member hain (har local user hota hai). Agar **Users** abhi bhi files bana sakta, to:

- khalid = Security (**Read**) + Users (**Read + Create**) = woh **ab bhi files bana sakta**. Sirf-parhna nahi raha!
- vergank = Users (**Read + Create**) = woh ab bhi sab **khol aur parh** sakta.

Is liye "sab ke liye" wali entry pehle hatani padti hai. Us ke baad sirf woh groups faisla karte hain jo hum add karte hain.

---

# Part 3: Deny, Allow par bhaari ✅ (8 Dec 2026)

Yeh part main ne Part 4 aur 5 ke **baad** kiya, jab abhi bhi Server 2022 se vergank ban kar connected tha. Us waqt tak `E:\Data` par **network team** ki NTFS entry thi: **Allow** Read & execute, List folder contents, Read aur **Write** (isi liye vergank network par `shared.txt` bana saka). Khayal: network team ke liye **Deny Write** lagayein aur dekhein kaun jeet-ta hai.

1. **Server 2019** par Administrator se: **E:\Data** par right-click → **Properties** → **Security** → **Edit…**. List mein ab CREATOR OWNER, SYSTEM, **Security**, **network team** aur Administrators hain.

   ![Security tab, Edit dabayein](../screenshots/35-security-tab-edit.png)

2. **network team** select karein. **Deny** column mein **Write** tick karein.

   ![network team: Deny Write tick](../screenshots/36-network-team-deny-write.png)

   > 👀 **Ghaur karein:** **Deny Write** tick karte hi usi box mein **Allow Write khud hat gaya**. Ek entry mein ek right ek saath allow aur deny nahi ho sakta. (Allow **kisi aur** group se aa sakta hai, aur wahin Deny ka asal kaam hai: neeche dekhein.)

3. **Apply** → Windows warning deta hai: *"You are setting a deny permissions entry. Deny entries take precedence over allow entries..."* (yani agar user do groups mein hai, ek allow karta hai aur doosra deny, to user ko deny hi milta hai) → **Yes**.

   ![Windows Security: deny entries pehle](../screenshots/37-deny-warning-yes.png)

4. Wapas **Server 2022** par, abhi bhi **vergank** ban kar connected: `\\192.168.0.101\Data` mein right-click → **New** → **Text Document**.

   ![Share par New → Text Document (photo)](../screenshots/38-ws2022-new-text-document.jpg)

5. Nateeja: **"Destination Folder Access Denied. You need permission to perform this action."** vergank ab bhi files **khol aur parh** sakta hai, lekin **kuch bana nahi** sakta.

   ![Destination Folder Access Denied](../screenshots/39-destination-folder-access-denied.png)

**Is se kya sabit hua:** **share** abhi bhi network team = **Change** kehta hai, lekin **NTFS** ab **Deny Write** kehta hai. Dono check hoti hain, zyada sakht jeet-ti hai, aur **Deny Allow par bhaari hai**.

- [ ] **Test ke baad wapas:** Security → Edit → network team → **Deny Write** untick, **Allow Write** dobara tick → Apply. Phir vergank dobara files bana sakta hai.

### Implicit deny vs explicit deny

| | Kaise milta hai | Misaal |
| --- | --- | --- |
| **Implicit deny** | Aap bas **list mein nahi** (kahin Allow nahi). | Part 2 mein Users hatane ke baad, jo Security ya network team mein nahi us ki access khatam, bina kisi Deny entry ke. |
| **Explicit deny** | **Deny** entry aap ka ya aap ke group ka naam leti hai. Har Allow par bhaari. | `network team: Deny Write`. Agar vergank kisi aur group mein bhi ho jo Write **allow** karta hai, phir bhi likh nahi sakta. |

Explicit Deny **soch samajh kar** lagayein: yeh bohat taqatwar hai, aur baad mein bhool jana aasaan hai. Aksar sirf **Allow na karna** (implicit deny) kaafi hota hai.

### Abhi test karna hai (optional)

- [ ] **2019 server par** **khalid** se sign in: `E:\Data` aur dono files kholein (chalna chahiye), file banane ya **vergank.txt** delete karne ki koshish (fail honi chahiye), aur **apni** khalid.txt delete karne ki koshish (shayad ho jaye: CREATOR OWNER).
- [ ] khalid se Security tab par **Edit** dabayein. Umeed: admin password maangta hai ("administrator se dosti karni padegi").

---

# Part 4: Folder share karna ✅ (8 Dec 2026)

**Server 2019** (WINSRVASNZ01, 192.168.0.101) par, Administrator se:

1. **Data** par right-click → **Properties**. **General** tab batata hai is mein 3 files hain. **Sharing** tab par click karein.

   ![Data Properties, General tab](../screenshots/17-data-properties-general.png)

2. **Network Path: Not Shared.** **Advanced Sharing…** dabayein (saada Share… button se zyada control).

   ![Sharing tab: Not Shared](../screenshots/18-sharing-tab-not-shared.png)

3. **Share this folder** tick karein. **Share name** khud **Data** ho jata hai (yahi naam log network par likhte hain). **Permissions** dabayein.

   ![Advanced Sharing: abhi tick nahi](../screenshots/19-advanced-sharing-unticked.png)

   ![Share this folder tick, share name Data](../screenshots/20-advanced-sharing-share-data.png)

4. Default share permission **Everyone: Read** hai. **Everyone** select → **Remove**. Ab list khaali: *"No groups or users have permission to access this object."*

   ![Share Permissions: Everyone Read](../screenshots/21-share-permissions-everyone-read.png)

   ![Everyone hatane ke baad: khaali](../screenshots/22-share-permissions-after-remove.png)

5. **Add…** → `network team` likhein → **Check Names** → **WINSRVASNZ01\network team** → **OK**.

   ![Check Names: WINSRVASNZ01\\network team](../screenshots/23-check-names-network-team.png)

6. **network team** ke liye **Change** aur **Read** par **Allow** tick → **OK** → **OK**.

   ![network team: Change aur Read allow](../screenshots/24-network-team-change-read.png)

   | Share permission | Network par kya allow karti hai |
   | --- | --- |
   | **Read** | Folders kholna, files parhna |
   | **Change** | Read **+** files banana, badalna, delete karna |
   | **Full Control** | Change **+** permissions badalna aur ownership lena |

7. Sharing tab ab **Shared** dikhata hai, aur **Network Path: `\\WINSRVASNZ01\Data`**. Doosre computers yahi address istemal karte hain.

   ![Shared. Network Path \\\\WINSRVASNZ01\\Data](../screenshots/25-shared-network-path.png)

### Share permissions vs NTFS permissions

| | **Share** permissions (Sharing tab) | **NTFS** permissions (Security tab) |
| --- | --- | --- |
| Kab lagti hain | jab koi folder **network se** khole (`\\server\share`) | **hamesha**: network se **aur** server par khud sign in kar ke bhi |
| Options | Read, Change, Full Control | Bohat (Read, Write, Modify, Full control, Special…) |

Network par **dono** check hoti hain, aur **jo zyada sakht ho woh jeet-ti hai**. Misaal: Share kehta hai *Change*, NTFS kehta hai *Read* → user sirf **parh** sakta hai. Is liye network par file banane ke liye **dono** ko allow karna chahiye.

---

# Part 5: Server 2022 se share kholna ✅ (8 Dec 2026)

### Pehli koshish: "You do not have permission"

1. **Server 2022** par, **Administrator** se sign in: **Win + R** → `\\192.168.0.101\Data` → **OK**.

   ![Server 2022: Run \\\\192.168.0.101\\Data](../screenshots/26-ws2022-run-unc-path.png)

2. Error: **"Windows cannot access \\\\192.168.0.101\\Data. You do not have permission to access…"**

   ![Network Error: You do not have permission](../screenshots/27-ws2022-no-permission.png)

   **Kyun?** Windows ne khud **woh user bheja jis se main sign in tha: Administrator**. Lekin share ab sirf **network team** ko allow karta hai. Administrator network team mein nahi, is liye **share** ne mana kar diya (network par share permissions admin ko bhi rok deti hain). Aur workgroup mein 2022 ke accounts 2019 se waise bhi alag hain (Lab 01 dekhein).

   **Hal:** dobara connect karein, lekin **Windows ko batayein ke 2019 server wala vergank account istemal kare** (vergank network team mein hai).

### Hal: Command Prompt mein `net use`

> 🔧 **Asli ghalti:** main ne pehle `net use` command **Run box** (Win + R) mein likhi. Ek kaali window aayi aur **foran band** ho gayi, na nateeja dikha na password likh saka. Run box command chalata hai aur khatam hote hi window band kar deta hai. **Aisi commands Command Prompt mein chalayein:** Win + R → `cmd` → Enter, phir wahan likhein.

Server 2022 par **Command Prompt** mein:

```
net use * /delete /y
net use \\192.168.0.101\Data /user:WINSRVASNZ01\vergank *
```

![net use * /delete /y, phir WINSRVASNZ01\\vergank se net use](../screenshots/28-cmd-net-use-vergank.png)

**Command 1: `net use * /delete /y`**

| Hissa | Matlab |
| --- | --- |
| `net use` | **Network connections** (shared folders se connections) sambhalne wali command. Akeli `net use` aap ke maujooda connections ki **list** dikhati hai. |
| `*` | **Saare** connections |
| `/delete` | Un ko **disconnect** karo |
| `/y` | Khud **Yes** jawab do (warna poochta hai "Continuing will cancel the connections. Do you want to continue?") |

👉 Is ne `\\192.168.0.101\Data` wala purana connection hataya jo **Administrator** istemal kar raha tha. Windows ek server se ek waqt mein **sirf ek user** ka connection allow karta hai, is liye kisi aur user se connect karne se pehle purana hatana zaroori tha. (Warna error 1219 aata hai: *"Multiple connections to a server by the same user, using more than one user name, are not allowed."*)

**Command 2: `net use \\192.168.0.101\Data /user:WINSRVASNZ01\vergank *`**

| Hissa | Matlab |
| --- | --- |
| `net use` | Network connection banao |
| `\\192.168.0.101\Data` | **Kahan**: share. `\\` + server (IP ya naam) + `\` + share ka naam. Isay **UNC path** kehte hain. `\\WINSRVASNZ01\Data` bhi chalta hai. |
| `/user:WINSRVASNZ01\vergank` | **Kaun**: **vergank** ban kar sign in karo, jo **WINSRVASNZ01** server par rehta hai. Format: `ComputerName\UserName`. |
| `*` (aakhir mein) | **Mujh se password poocho** (likhte waqt chhupa), command mein likhne ke bajaye jahan sab dekh sakte hain. |

"**The command completed successfully**" = **vergank** ki taraf se connect ho gaya.

> **Aur kaam ki shakalen:** `net use` (connections ki list) · `net use Z: \\192.168.0.101\Data /user:WINSRVASNZ01\vergank *` (connect **aur** drive letter Z: bhi) · `net use Z: /delete` (sirf Z: disconnect).

### Chal gaya: vergank ban kar share kholna

1. **Win + R** → `\\192.168.0.101\Data` → **OK**.

   ![Dobara Run \\\\192.168.0.101\\Data](../screenshots/29-run-unc-path-again.png)

2. Folder khul gaya: **Network › 192.168.0.101 › Data**, khalid, vergank aur vergank-test ke saath.

   ![Share khul gaya: Network > 192.168.0.101 > Data](../screenshots/30-share-opened-as-vergank.png)

3. vergank ban kar network par main ne `shared.txt` aur `a` naam ki file **banayi**. Phir **a** par right-click → **Delete**: koi shield nahi, foran delete.

   ![File a par right-click → Delete (photo)](../screenshots/31-vergank-delete-file-a.png)

   ![Delete ke baad: khalid, vergank, vergank-test, shared.txt](../screenshots/32-after-delete-shared-txt.png)

**vergank `a` kyun delete kar saka?** Usi ne **banayi** thi, is liye **CREATOR OWNER** usay **apni** file par full control deta hai. **khalid.txt** delete karna alag hai: woh khalid ki file hai (step 4 dekhein).

4. **Aakhri saboot: network par khalid.txt delete karne ki koshish** (abhi bhi vergank ban kar). **khalid** select → Delete. Pehle Windows poochta hai *"Are you sure you want to permanently delete these 1 items?"*. Yeh permission check **nahi**: network share par **Recycle Bin nahi hota**, is liye delete hamesha permanent hota hai. **Yes** dabayein.

   ![Permanently delete? (share par Recycle Bin nahi)](../screenshots/33-delete-khalid-txt-permanently.png)

   Phir: **"File Access Denied. You require permission from WINSRVASNZ01\\khalid to make changes to this file."**

   ![File Access Denied: WINSRVASNZ01\\khalid ki permission](../screenshots/34-file-access-denied-khalid-owner.png)

   **Kyun?** **Share** network team ko **Change** deta hai (jis mein delete shamil hai). Lekin khalid.txt ki **NTFS** permissions vergank ko delete nahi karne deti: yeh **khalid ki** file hai (CREATOR OWNER), is liye Windows kehta hai khalid ki permission chahiye. **Share aur NTFS dono check hoti hain, aur jo zyada sakht ho woh jeet-ti hai.**

> **Note:** network par file banana tab hi chalta hai jab **share** (network team = Change) **aur** **NTFS** permissions dono allow karein. Phir **Part 3** mein main ne network team ke liye **Deny Write** lagaya, aur yahan file banana fail ho gaya.

---

## Troubleshooting (ab tak)

| Masla | Mumkina wajah aur hal |
| --- | --- |
| Right-click → New mein sirf **Folder** | Notepad → Save As, ya PowerShell `Out-File` / `New-Item`. |
| Delete par 🛡️ shield aur admin password maangta hai | Us file par aap ke paas delete rights nahi (aap ki file nahi). Yeh NTFS kaam kar raha hai. |
| Advanced mein entry **Remove** nahi hoti | Woh **inherited** hai. Pehle **Disable inheritance** → **Convert**. |
| Disable inheritance ke baad folder par koi entry nahi | Aap ne **Convert** ki jagah **Remove all** chuna. **Enable inheritance** dabayein aur dobara karein. |
| Security ko Read dene ke baad bhi khalid files bana leta hai | **Users** ke paas abhi bhi create rights hain. Permissions jama hoti hain: Users wali entries hatayein. |
| Doosre server se: "You do not have permission to access \\\\192.168.0.101\\Data" | Windows ne woh user bheja jis se aap sign in hain (jaise Administrator), jo share par allowed nahi. `net use * /delete /y`, phir `net use \\192.168.0.101\Data /user:WINSRVASNZ01\vergank *`. |
| `net use` ki window aa kar band ho jati hai | Aap ne **Run** box se chalayi. Pehle **cmd** kholein aur wahan likhein. |
| Error 1219 "Multiple connections … more than one user name" | Aap us server se pehle hi kisi aur user se connected hain. Pehle `net use * /delete /y`. |

## Apni samajh check karein

1. **Inherited** aur **explicit** permission mein kya farq hai?
2. Jab vergank ne khalid.txt delete karni chahi to **Delete** par shield kyun tha?
3. Hum ne **Convert** kyun chuna, **Remove all** kyun nahi?
4. khalid **Security** (Read) aur **Users** (Read + Create) mein hai. Woh kya kar sakta hai, aur hum ne Users kyun hataya?
5. **Implicit** aur **explicit** deny mein kya farq hai?
6. **CREATOR OWNER** ka kya matlab hai?
7. Network par **Sharing** kehta hai Everyone = Full aur **Security** tab kehta hai Read. User ko kya milega?
8. Server 2022 se `\\192.168.0.101\Data` **khalid** ban kar kaise kholein? Do tareeqe batayein.
9. `net use \\192.168.0.101\Data /user:WINSRVASNZ01\vergank *` ka har hissa samjhayein.
10. **Administrator** se pehli koshish par "You do not have permission" kyun aaya, aur pehle `net use * /delete /y` kyun chalaya?

<details><summary>Jawab</summary>

1. **Inherited** = parent (jaise `E:\`) se khud copy hua; seedha remove nahi hota. **Explicit** = isi folder par seedha lagaya gaya (Inherited from: None).
2. khalid.txt ka **owner khalid** hai. vergank ke paas sirf Users rights (parhna + banana) the, delete nahi. Sirf owner (CREATOR OWNER) aur admins delete kar sakte hain, is liye Windows ne admin credentials maange.
3. **Convert** maujooda rules ko folder ke apne, editable rules bana deta hai. **Remove all** folder ko bilkul bina rules chhor deta, phir koi usay khol nahi sakta jab tak admin naye rules na lagaye.
4. Permissions **jama** hoti hain: usay Read **aur** Create milta, is liye woh read-only na rehta. Users hatane se sirf Security ka Read lagta hai.
5. **Implicit**: aap list mein nahi, is liye access nahi. **Explicit**: Deny entry aap ya aap ke group ka naam leti hai; har Allow par bhaari.
6. Jo bhi file ya folder **banaye** usay **apni** file par yeh rights (yahan Full control) milte hain.
7. **Read.** Network par dono lagte hain aur **zyada sakht** wala jeet-ta hai.
8. (a) `net use \\192.168.0.101\Data /user:WINSRVASNZ01\khalid *` aur khalid ka 2019 wala password. (b) 2022 par **usi naam aur password** wala khalid bana kar us se sign in; phir Windows khud milte julte credentials bhejta hai. Dono is liye chalte hain ke **workgroup** mein 2019 sirf apne accounts ko pehchanta hai.
9. `net use` = network connection banao; `\\192.168.0.101\Data` = kaunsa share (UNC path); `/user:WINSRVASNZ01\vergank` = WINSRVASNZ01 server wale vergank ban kar sign in; `*` = password poocho (chhupa).
10. Windows ne **Administrator** bheja, jo **network team** mein nahi, aur share sirf network team ko allow karta hai. Windows ek server se ek waqt mein **sirf ek user** allow karta hai, is liye vergank se connect karne se pehle purana Administrator connection hatana pada (`*` = saare, `/delete` = disconnect, `/y` = khud yes).
</details>

**Pichli labs:** [Lab 01: Users aur groups](../../Lab-01-Create-Users-Groups/Roman-Urdu/Lab-Create-Users-Groups-ur.md) · [Lab 03: Disk Management](../../Lab-03-Disk-Management/Roman-Urdu/Lab-Disk-Management-ur.md)
