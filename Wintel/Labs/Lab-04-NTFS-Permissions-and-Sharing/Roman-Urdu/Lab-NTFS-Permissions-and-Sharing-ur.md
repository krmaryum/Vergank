# Lab 04: NTFS permissions aur folder sharing

**Zabaan:** [English](../English/Lab-NTFS-Permissions-and-Sharing.md) | Roman Urdu

[← Saari labs](../../README.md) · Lab 04

Is lab mein aap ek folder (Server 2019 par `E:\Data`) mein **kaun kya kar sakta hai** yeh **NTFS permissions** (**Security** tab) se control karte hain, phir folder **share** kar ke doosre server se network par kholte hain. Is mein [Lab 01](../../Lab-01-Create-Users-Groups/) ke users aur groups aur [Lab 03](../../Lab-03-Disk-Management/) ka **E:** drive istemal hota hai.

> 🔄 **Jaari hai.** Part 1 aur 2 6 Dec 2026 ko Server 2019 (**WINSRVASNZ01**) par kiye. Part 3 se 5 abhi karne hain; un ke steps neeche khaali checkboxes ki shakal mein hain.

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

# Part 3: network team ko Deny, phir test 🔄 Karna hai

- [ ] **Security** tab → **Edit… → Add…** → `network team` → **Check Names** → **OK** → **Full control** par **Deny** tick → **Apply** → warning par **Yes** ("Deny entries take priority over allow entries").
- [ ] **khalid** se sign in: `E:\Data` kholein, dono files kholein. Nayi file banane aur **vergank.txt** delete karne ki koshish karein. Umeed: **parhna chalega, banana aur delete nahi**.
- [ ] khalid se hi: **khalid.txt** delete ya edit karne ki koshish karein. Umeed: shayad **ho jaye**, kyun ke CREATOR OWNER khalid ko **apni** file par full control deta hai. (Har cheez par sakht read-only ke liye CREATOR OWNER bhi hatana hoga.) Jo ho note karein.
- [ ] **vergank** se sign in: `E:\Data` kholein. Umeed: **"You don't have permission to access this folder"**. Continue dabane par admin password maangta hai: user khud ko access nahi de sakta.
- [ ] khalid se Security tab par **Edit** dabayein. Umeed: admin password maangta hai ("administrator se dosti karni padegi").

### Implicit deny vs explicit deny

| | Kaise milta hai | Misaal |
| --- | --- | --- |
| **Implicit deny** | Aap bas **list mein nahi** (kahin Allow nahi). | Users hatane ke baad vergank ki access waise hi khatam, Deny entry ke baghair bhi. |
| **Explicit deny** | **Deny** entry aap ka ya aap ke group ka naam leti hai. Har Allow par bhaari. | `network team: Deny Full control`. Baad mein agar vergank kisi allowed group mein daal diya jaye, phir bhi andar nahi ja sakta. |

Explicit Deny **soch samajh kar** lagayein: yeh bohat taqatwar hai, aur baad mein bhool jana aasaan hai. Aksar sirf **Allow na karna** (implicit deny) kaafi hota hai.

---

# Part 4: Folder share karna 🔄 Karna hai

- [ ] **Data** par right-click → **Properties** → **Sharing** → **Advanced Sharing…** → **Share this folder** tick (share name `Data`) → **Permissions**: **Everyone** ko allowed rehne dein → **OK**.
- [ ] **Asal control Security tab par** rakhein (Security = Read & execute, network team = Deny).

> **Class ka usool:** **Security** tab machine par access control karta hai; **Sharing** network par access control karta hai. Network par dono lagte hain aur **jo zyada sakht ho woh jeet-ta hai**. Sharing = "Everyone" + sakht Security tab aasaan aur aam tareeqa hai.

# Part 5: Server 2022 se share kholna 🔄 Karna hai

- [ ] **Server 2022** par: Win + R → `\\192.168.0.101\Data`. 2022 ke Administrator se yeh nahi chalega: 2022 ke accounts 2019 ke liye kuch nahi (Lab 01 dekhein: **workgroup mein har server ke apne accounts**).
- [ ] 2022 par **wahi users usi password ke saath** banayein: `net user khalid * /add` aur `net user vergank * /add` (`*` password poochta hai).
- [ ] 2022 par **khalid** se sign in → `\\192.168.0.101\Data`. Umeed: khulta hai, files parh sakte hain, **delete nahi hota**.
- [ ] 2022 par **vergank** se sign in → wahi path. Umeed: **access denied**.

> **Aage aayega:** **audit policy** (Group Policy) har us waqt log bana sakti hai jab read-only user file delete karne ki **koshish** kare, jaise taale par ungliyon ke nishaan.

---

## Troubleshooting (ab tak)

| Masla | Mumkina wajah aur hal |
| --- | --- |
| Right-click → New mein sirf **Folder** | Notepad → Save As, ya PowerShell `Out-File` / `New-Item`. |
| Delete par 🛡️ shield aur admin password maangta hai | Us file par aap ke paas delete rights nahi (aap ki file nahi). Yeh NTFS kaam kar raha hai. |
| Advanced mein entry **Remove** nahi hoti | Woh **inherited** hai. Pehle **Disable inheritance** → **Convert**. |
| Disable inheritance ke baad folder par koi entry nahi | Aap ne **Convert** ki jagah **Remove all** chuna. **Enable inheritance** dabayein aur dobara karein. |
| Security ko Read dene ke baad bhi khalid files bana leta hai | **Users** ke paas abhi bhi create rights hain. Permissions jama hoti hain: Users wali entries hatayein. |

## Apni samajh check karein

1. **Inherited** aur **explicit** permission mein kya farq hai?
2. Jab vergank ne khalid.txt delete karni chahi to **Delete** par shield kyun tha?
3. Hum ne **Convert** kyun chuna, **Remove all** kyun nahi?
4. khalid **Security** (Read) aur **Users** (Read + Create) mein hai. Woh kya kar sakta hai, aur hum ne Users kyun hataya?
5. **Implicit** aur **explicit** deny mein kya farq hai?
6. **CREATOR OWNER** ka kya matlab hai?
7. Network par **Sharing** kehta hai Everyone = Full aur **Security** tab kehta hai Read. User ko kya milega?
8. `\\192.168.0.101\Data` Server 2022 se kholne se pehle khalid ka **2022 par bhi** hona kyun zaroori hai?

<details><summary>Jawab</summary>

1. **Inherited** = parent (jaise `E:\`) se khud copy hua; seedha remove nahi hota. **Explicit** = isi folder par seedha lagaya gaya (Inherited from: None).
2. khalid.txt ka **owner khalid** hai. vergank ke paas sirf Users rights (parhna + banana) the, delete nahi. Sirf owner (CREATOR OWNER) aur admins delete kar sakte hain, is liye Windows ne admin credentials maange.
3. **Convert** maujooda rules ko folder ke apne, editable rules bana deta hai. **Remove all** folder ko bilkul bina rules chhor deta, phir koi usay khol nahi sakta jab tak admin naye rules na lagaye.
4. Permissions **jama** hoti hain: usay Read **aur** Create milta, is liye woh read-only na rehta. Users hatane se sirf Security ka Read lagta hai.
5. **Implicit**: aap list mein nahi, is liye access nahi. **Explicit**: Deny entry aap ya aap ke group ka naam leti hai; har Allow par bhaari.
6. Jo bhi file ya folder **banaye** usay **apni** file par yeh rights (yahan Full control) milte hain.
7. **Read.** Network par dono lagte hain aur **zyada sakht** wala jeet-ta hai.
8. **Workgroup** mein har server ke apne accounts hote hain. 2019 sirf apne khalid ko pehchanta hai, is liye 2022 par **usi naam aur password** wala khalid chahiye.
</details>

**Pichli labs:** [Lab 01: Users aur groups](../../Lab-01-Create-Users-Groups/Roman-Urdu/Lab-Create-Users-Groups-ur.md) · [Lab 03: Disk Management](../../Lab-03-Disk-Management/Roman-Urdu/Lab-Disk-Management-ur.md)
