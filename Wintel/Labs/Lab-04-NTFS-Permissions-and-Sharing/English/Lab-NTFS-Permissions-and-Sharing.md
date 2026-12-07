# Lab 04: NTFS permissions and folder sharing

**Language:** English | [Roman Urdu](../Roman-Urdu/Lab-NTFS-Permissions-and-Sharing-ur.md)

[← All labs](../../README.md) · Lab 04

In this lab you control **who can do what** in a folder (`E:\Data` on Server 2019) with **NTFS permissions** (the **Security** tab), then **share** the folder and open it from another server over the network. It uses the users and groups from [Lab 01](../../Lab-01-Create-Users-Groups/) and the **E:** drive from [Lab 03](../../Lab-03-Disk-Management/).

> 🔄 **In progress.** Parts 1 and 2 were done on Dec 6, 2026 on Server 2019 (**WINSRVASNZ01**). Parts 3 to 5 are still to do; their steps are below as unchecked boxes.

## Goal

| Who | Group (from Lab 01) | On `E:\Data` |
| --- | --- | --- |
| **khalid** | Security | **Read only**: open and read files, no changes, no delete |
| **vergank** | network team | **No access** at all |
| Administrator | Administrators | Full control |

## Words you need first

| Word | Simple meaning |
| --- | --- |
| **NTFS permissions** | Rules stored on an NTFS drive that say who can read, change or delete each folder and file. You see them on the **Security** tab. |
| **ACL / permission entry** | The list of rules on a folder (Access Control List). Each line (e.g. "Users: Read & execute") is one **entry**. |
| **Inheritance** | A folder **copies** its parent's rules automatically. `E:\Data` gets its rules from `E:\`. Shown as "Inherited from E:\". |
| **Explicit permission** | A rule set **directly** on this folder (Inherited from: **None**). |
| **Owner / CREATOR OWNER** | The person who created a file is its **owner**. The special entry **CREATOR OWNER** means "whoever creates a file here gets these rights on **their own** file". |
| **Allow / Deny** | Allow gives a right; Deny takes it away and **beats Allow**. |

### Two rules to remember

1. **Permissions add up.** If you're in two groups, you get **everything both groups allow**. Read from one group + Write from another = Read **and** Write.
2. **Deny wins.** A **Deny** beats any Allow. If nobody allowed you, you also have no access (an **implicit** deny, see Part 3).

---

# Part 1: Make the folder and test files ✅

1. As **Administrator**, open **This PC**. **Data (E:)** is there from Lab 03.

   ![This PC: Data (E:)](../screenshots/01-this-pc-data-e.png)

2. Open **E:** and create a folder **`Data`**.

   ![E:\Data created](../screenshots/02-e-data-folder-created.png)

3. Sign out. On the sign-in screen the local users are listed on the left: **Administrator**, **khalid khan**, **Vergank Panchal**. (In a workgroup Windows shows every local user.) Sign in as **khalid khan**.

   ![Sign-in screen: khalid khan](../screenshots/03-signin-screen-khalid.png)

   > ⚠️ **Tip from class:** **Alt + F4** on an empty desktop opens the Shut down / Sign out box. Careful: inside a VMware window, Alt + F4 by mistake can **shut down the server**.

4. In `E:\Data`, right-click → **New**. On Server, the menu only offers **Folder**, no Text Document.

   ![New menu only shows Folder](../screenshots/04-new-menu-only-folder.png)

   **How to make a text file anyway:**
   - **Notepad:** Start → Notepad → type something → **File → Save As** → `E:\Data\khalid.txt`.
   - **PowerShell:** `"Hello this is khalid's test file" | Out-File E:\Data\khalid.txt`
   - or `New-Item E:\Data\khalid.txt -ItemType File -Value "Hello"`

5. **khalid.txt** is created. So far khalid **can create files** in `E:\Data`.

   ![khalid.txt created](../screenshots/05-khalid-txt-created.png)

6. Sign out, sign in as **Vergank Panchal**, open `E:\Data`, right-click **khalid.txt**. **Delete** and **Rename** have a 🛡️ **shield** icon: that means "you'll need administrator rights for this".

   ![Delete and Rename have a shield](../screenshots/06-vergank-delete-has-shield.png)

7. Click **Delete**: a **User Account Control** box asks for the **Administrator password**. Without it, vergank **can't delete** khalid's file. (If you type the admin password, the delete runs **as Administrator**, not as vergank.)

   ![UAC asks for the Administrator password](../screenshots/07-vergank-delete-asks-admin-password.png)

8. Still as vergank, create **vergank.txt** with PowerShell:

   ```powershell
   "Hello, this is vergank's test file" | Out-File E:\Data\vergank.txt
   ```

   ![PowerShell Out-File as vergank](../screenshots/08-vergank-powershell-out-file.png)

9. Now `E:\Data` has **khalid.txt** and **vergank.txt**.

   ![Both test files](../screenshots/09-both-test-files.png)

### Why could vergank create a file but not delete khalid's?

`E:\Data` was **inheriting** the default rules of the `E:\` drive:

| Entry | Access | What it means for normal users |
| --- | --- | --- |
| Administrators | Full control | Admins can do anything |
| SYSTEM | Full control | Windows itself |
| **Users** | **Read & execute** | Every user can open and read |
| **Users** | **Special** | Every user can **create** files and folders |
| **CREATOR OWNER** | Full control (subfolders and files only) | You get full control of files **you** created, nobody else's |

vergank is in **Users**, so he can read and create. But **khalid.txt belongs to khalid** (khalid is its owner), so only khalid (through CREATOR OWNER) and admins can delete it. Hence the shield.

---

# Part 2: Lock down E:\Data (remove "Users") ✅

1. As **Administrator**: right-click **Data** → **Properties** → **Security**. Four names: CREATOR OWNER, SYSTEM, Administrators, Users.

   ![Data Properties → Security](../screenshots/10-data-security-tab.png)

2. Click **Advanced**. Most entries say **Inherited from E:\\**. You can't remove inherited entries here, so first click **Disable inheritance**.

   ![Advanced: Disable inheritance](../screenshots/11-advanced-disable-inheritance.png)

3. Windows asks what to do with the inherited rules. Choose **Convert inherited permissions into explicit permissions on this object** (keep a copy of them, but as this folder's own rules so you can edit them). The other choice, *Remove all*, would leave the folder with **no rules at all**.

   ![Block Inheritance: Convert](../screenshots/12-block-inheritance-convert.png)

4. Now every entry says **Inherited from: None**, and the button has changed to **Enable inheritance**.

   ![After Convert: Inherited from None](../screenshots/13-after-convert-inherited-none.png)

5. Select **Users — Read & execute** → **Remove**.

   ![Remove Users Read & execute](../screenshots/14-remove-users-read-execute.png)

6. Select **Users — Special** → **Remove**.

   ![Remove Users Special](../screenshots/15-remove-users-special.png)

7. Only **Administrators**, **SYSTEM** and **CREATOR OWNER** are left → **Apply**.

   ![Left: Administrators, SYSTEM, CREATOR OWNER](../screenshots/16-left-admins-system-creator-owner.png)

8. Back on the **Security** tab → **Edit… → Add…** → type **`Security`** → **Check Names** (becomes WINSRVASNZ01\Security) → **OK**. With **Security** selected, tick **Allow** for **Read & execute**, **List folder contents** and **Read** only (no Write, no Modify) → **Apply**.

### Why removing "Users" matters

**Permissions add up.** khalid and vergank are both members of the built-in **Users** group (every local user is). If **Users** could still create files, then:

- khalid = Security (**Read**) + Users (**Read + Create**) = he could **still create files**. Not read-only!
- vergank = Users (**Read + Create**) = he could still **open and read** everything.

So the "everybody" entry has to go first. After that, only the groups we add decide who gets in.

---

# Part 3: Deny the network team, then test 🔄 To do

- [ ] **Security** tab → **Edit… → Add…** → `network team` → **Check Names** → **OK** → tick **Deny** for **Full control** → **Apply** → **Yes** to the warning ("Deny entries take priority over allow entries").
- [ ] Sign in as **khalid**: open `E:\Data`, open both files. Try to create a new file, and to delete **vergank.txt**. Expected: **read works, create and delete fail**.
- [ ] Also as khalid: try to delete or edit **khalid.txt**. Expected: probably **works**, because CREATOR OWNER gives khalid full control of **his own** file. (For strict read-only on everything, you would also remove CREATOR OWNER.) Note what happens.
- [ ] Sign in as **vergank**: open `E:\Data`. Expected: **"You don't have permission to access this folder"**. Clicking Continue asks for an admin password: a user can't give himself access.
- [ ] As khalid, click **Edit** on the Security tab. Expected: asks for the admin password ("make friends with the administrator").

### Implicit deny vs explicit deny

| | How you get it | Example |
| --- | --- | --- |
| **Implicit deny** | You're simply **not on the list** (no Allow anywhere). | After removing Users, vergank already has no access, even without a Deny entry. |
| **Explicit deny** | A **Deny** entry names you or your group. Beats every Allow. | `network team: Deny Full control`. Even if vergank is later added to a group that **is** allowed, he still can't get in. |

Use explicit Deny **carefully**: it's strong, and it's easy to forget it later. Most of the time, just **not allowing** (implicit deny) is enough.

---

# Part 4: Share the folder 🔄 To do

- [ ] Right-click **Data** → **Properties** → **Sharing** → **Advanced Sharing…** → tick **Share this folder** (share name `Data`) → **Permissions**: leave **Everyone** allowed → **OK**.
- [ ] Keep the **real control on the Security tab** (Security = Read & execute, network team = Deny).

> **Rule of thumb from class:** the **Security** tab controls access on the machine; **Sharing** controls access over the network. Over the network both apply and the **stricter one wins**. Sharing = "Everyone" + strict Security tab is a simple, common setup.

# Part 5: Open the share from Server 2022 🔄 To do

- [ ] On **Server 2022**: Win + R → `\\192.168.0.101\Data`. As 2022's Administrator this fails: 2022's accounts mean nothing to 2019 (see Lab 01: **in a workgroup each server has its own accounts**).
- [ ] On 2022, create the **same users with the same passwords** as on 2019: `net user khalid * /add` and `net user vergank * /add` (the `*` asks for the password).
- [ ] Sign in to 2022 as **khalid** → `\\192.168.0.101\Data`. Expected: opens, files can be read, **delete fails**.
- [ ] Sign in to 2022 as **vergank** → same path. Expected: **access denied**.

> **Coming later:** an **audit policy** (Group Policy) can log every time a read-only user **tries** to delete a file, like fingerprints on a lock.

---

## Troubleshooting (so far)

| Problem | Likely cause and fix |
| --- | --- |
| Right-click → New only shows **Folder** | Use Notepad → Save As, or PowerShell `Out-File` / `New-Item`. |
| Delete has a 🛡️ shield and asks for the admin password | You don't have delete rights on that file (it isn't yours). That's NTFS working. |
| Can't **Remove** an entry in Advanced | It's **inherited**. Click **Disable inheritance** → **Convert** first. |
| After Disable inheritance, the folder has no entries at all | You picked **Remove all** instead of **Convert**. Click **Enable inheritance** and try again. |
| khalid can still create files after giving Security Read | **Users** still has create rights. Permissions add up: remove the Users entries. |

## Check your understanding

1. What's the difference between an **inherited** and an **explicit** permission?
2. Why did **Delete** on khalid.txt show a shield when vergank tried it?
3. Why did we choose **Convert** and not **Remove all**?
4. khalid is in **Security** (Read) and **Users** (Read + Create). What can he do, and why did we remove Users?
5. What's the difference between **implicit** and **explicit** deny?
6. What does **CREATOR OWNER** mean?
7. Over the network, **Sharing** says Everyone = Full and the **Security** tab says Read. What does the user get?
8. Why must khalid exist **on Server 2022 too** before he can open `\\192.168.0.101\Data` from there?

<details><summary>Answers</summary>

1. **Inherited** = copied automatically from the parent (e.g. from `E:\`); can't be removed directly. **Explicit** = set directly on this folder (Inherited from: None).
2. khalid.txt is **owned by khalid**. vergank only had Users rights (read + create), not delete. Only the owner (CREATOR OWNER) and admins can delete it, so Windows asked for admin credentials.
3. **Convert** keeps the existing rules as the folder's own, editable rules. **Remove all** would leave the folder with no rules at all, so nobody could open it until an admin adds new ones.
4. Permissions **add up**: he'd get Read **and** Create, so he wouldn't be read-only. Removing Users means only Security's Read applies.
5. **Implicit**: you're not on the list, so no access. **Explicit**: a Deny entry names you or your group; it beats any Allow.
6. Whoever **creates** a file or folder gets these rights (here Full control) on **their own** file.
7. **Read.** Both apply over the network and the **stricter** one wins.
8. In a **workgroup** every server has its own accounts. 2019 only trusts its own khalid, so 2022 needs a khalid with the **same name and password**.
</details>

**Previous:** [Lab 01: Create users and groups](../../Lab-01-Create-Users-Groups/English/Lab-Create-Users-Groups.md) · [Lab 03: Disk Management](../../Lab-03-Disk-Management/English/Lab-Disk-Management.md)
