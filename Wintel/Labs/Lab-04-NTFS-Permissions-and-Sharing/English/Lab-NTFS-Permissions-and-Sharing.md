# Lab 04: NTFS permissions and folder sharing

**Language:** English | [Roman Urdu](../Roman-Urdu/Lab-NTFS-Permissions-and-Sharing-ur.md)

[← All labs](../../README.md) · Lab 04

## 🗺 Roadmap (the whole lab on one page)

![Lab 04 roadmap poster](../Lab-04-Roadmap-Poster-en.png)

_See also [the big map of all labs](../../English/Labs-Big-Map-en.png)._

In this lab you control **who can do what** in a folder (`E:\Data` on Server 2019) with **NTFS permissions** (the **Security** tab), then **share** the folder and open it from another server over the network. It uses the users and groups from [Lab 01](../../Lab-01-Create-Users-Groups/) and the **E:** drive from [Lab 03](../../Lab-03-Disk-Management/).

> ✅ **Done.** Parts 1 and 2 were done on Dec 6, 2026 on Server 2019 (**WINSRVASNZ01**). Parts 4 and 5 (sharing, and opening the share from Server 2022 with `net use`) were done on Dec 8, 2026. Part 3 (Deny beats Allow) was done right after, the same evening. A few optional local tests are left as unchecked boxes.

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

# Part 3: Deny beats Allow ✅ (Dec 8, 2026)

I did this part **after** Parts 4 and 5, while still connected from Server 2022 as vergank. By then **network team** had an NTFS entry on `E:\Data` with **Allow** Read & execute, List folder contents, Read and **Write** (that's how vergank could create `shared.txt` over the network). The idea: add a **Deny Write** for network team and see who wins.

1. On **Server 2019** as Administrator: right-click **E:\Data** → **Properties** → **Security** → **Edit…**. The list now has CREATOR OWNER, SYSTEM, **Security**, **network team** and Administrators.

   ![Security tab, click Edit](../screenshots/35-security-tab-edit.png)

2. Select **network team**. In the **Deny** column tick **Write**.

   ![network team: Deny Write ticked](../screenshots/36-network-team-deny-write.png)

   > 👀 **Notice:** ticking **Deny Write** automatically **cleared Allow Write** in the same box. In one entry a right can't be both allowed and denied. (Allow can still come from **another** group, and that's exactly where Deny matters: see below.)

3. **Apply** → Windows warns: *"You are setting a deny permissions entry. Deny entries take precedence over allow entries. This means that if a user is a member of two groups, one that is allowed a permission and another that is denied the same permission, the user is denied that permission."* → **Yes**.

   ![Windows Security: deny entries take precedence](../screenshots/37-deny-warning-yes.png)

4. Back on **Server 2022**, still connected as **vergank**: in `\\192.168.0.101\Data` right-click → **New** → **Text Document**.

   ![New → Text Document on the share (photo)](../screenshots/38-ws2022-new-text-document.jpg)

5. Result: **"Destination Folder Access Denied. You need permission to perform this action."** vergank can still **open and read** the files, but can **no longer create** anything.

   ![Destination Folder Access Denied](../screenshots/39-destination-folder-access-denied.png)

**What this proves:** the **share** still says network team = **Change**, but **NTFS** now says **Deny Write**. Both are checked, the stricter wins, and **Deny beats Allow**.

- [ ] **Undo after the test:** Security → Edit → network team → untick **Deny Write**, tick **Allow Write** again → Apply. Then vergank can create files again.

### Implicit deny vs explicit deny

| | How you get it | Example |
| --- | --- | --- |
| **Implicit deny** | You're simply **not on the list** (no Allow anywhere). | After removing Users in Part 2, anyone not in Security or network team has no access, without any Deny entry. |
| **Explicit deny** | A **Deny** entry names you or your group. Beats every Allow. | `network team: Deny Write`. Even if vergank is also in another group that **allows** Write, he still can't write. |

Use explicit Deny **carefully**: it's strong, and it's easy to forget it later. Most of the time, just **not allowing** (implicit deny) is enough.

### Still to test (optional)

- [ ] Sign in **on the 2019 server** as **khalid**: open `E:\Data` and both files (should work), try to create a file or delete **vergank.txt** (should fail), and try to delete **his own** khalid.txt (probably works: CREATOR OWNER).
- [ ] As khalid, click **Edit** on the Security tab. Expected: asks for the admin password ("make friends with the administrator").

---

# Part 4: Share the folder ✅ (Dec 8, 2026)

On **Server 2019** (WINSRVASNZ01, 192.168.0.101), as Administrator:

1. Right-click **Data** → **Properties**. The **General** tab shows it holds 3 files. Click the **Sharing** tab.

   ![Data Properties, General tab](../screenshots/17-data-properties-general.png)

2. **Network Path: Not Shared.** Click **Advanced Sharing…** (more control than the simple Share… button).

   ![Sharing tab: Not Shared](../screenshots/18-sharing-tab-not-shared.png)

3. Tick **Share this folder**. The **Share name** fills in as **Data** (that's the name people type on the network). Click **Permissions**.

   ![Advanced Sharing: Share this folder not ticked yet](../screenshots/19-advanced-sharing-unticked.png)

   ![Share this folder ticked, share name Data](../screenshots/20-advanced-sharing-share-data.png)

4. The default share permission is **Everyone: Read**. Select **Everyone** → **Remove**. Now the list is empty: *"No groups or users have permission to access this object."*

   ![Share Permissions: Everyone Read](../screenshots/21-share-permissions-everyone-read.png)

   ![After removing Everyone: empty](../screenshots/22-share-permissions-after-remove.png)

5. **Add…** → type `network team` → **Check Names** → **WINSRVASNZ01\network team** → **OK**.

   ![Check Names: WINSRVASNZ01\\network team](../screenshots/23-check-names-network-team.png)

6. For **network team** tick **Allow** for **Change** and **Read** → **OK** → **OK**.

   ![network team: Change and Read allowed](../screenshots/24-network-team-change-read.png)

   | Share permission | What it allows over the network |
   | --- | --- |
   | **Read** | Open folders, read files |
   | **Change** | Read **+** create, edit and delete files |
   | **Full Control** | Change **+** change permissions and take ownership |

7. The Sharing tab now says **Shared**, and **Network Path: `\\WINSRVASNZ01\Data`**. That's the address other computers use.

   ![Shared. Network Path \\\\WINSRVASNZ01\\Data](../screenshots/25-shared-network-path.png)

### Share permissions vs NTFS permissions

| | **Share** permissions (Sharing tab) | **NTFS** permissions (Security tab) |
| --- | --- | --- |
| Applies when… | someone opens the folder **over the network** (`\\server\share`) | **always**: over the network **and** when signed in on the server itself |
| Choices | Read, Change, Full Control | Many (Read, Write, Modify, Full control, Special…) |

Over the network **both** are checked, and the **stricter one wins**. Example: Share says *Change*, NTFS says *Read* → the user can only **read**. So for creating files over the network, **both** must allow it.

---

# Part 5: Open the share from Server 2022 ✅ (Dec 8, 2026)

### First try: "You do not have permission"

1. On **Server 2022**, signed in as **Administrator**: **Win + R** → `\\192.168.0.101\Data` → **OK**.

   ![Server 2022: Run \\\\192.168.0.101\\Data](../screenshots/26-ws2022-run-unc-path.png)

2. Error: **"Windows cannot access \\\\192.168.0.101\\Data. You do not have permission to access…"**

   ![Network Error: You do not have permission](../screenshots/27-ws2022-no-permission.png)

   **Why?** Windows automatically sent **who I was signed in as: Administrator**. But the share now only allows **network team**. Administrator is not in network team, so the **share** said no (even an admin is stopped by share permissions over the network). And in a workgroup, 2022's accounts are separate from 2019's anyway (see Lab 01).

   **Fix:** connect again, but **tell Windows to use vergank's account from the 2019 server** (vergank is in network team).

### The fix: `net use` in Command Prompt

> 🔧 **Real mistake:** I first typed the `net use` command in the **Run box** (Win + R). A black window flashed and **closed straight away**, so I couldn't see the result or type the password. The Run box starts the command and closes its window as soon as it ends. **Run commands like this in Command Prompt:** Win + R → `cmd` → Enter, then type them there.

In **Command Prompt** on Server 2022:

```
net use * /delete /y
net use \\192.168.0.101\Data /user:WINSRVASNZ01\vergank *
```

![net use * /delete /y, then net use as WINSRVASNZ01\\vergank](../screenshots/28-cmd-net-use-vergank.png)

**Command 1: `net use * /delete /y`**

| Part | Meaning |
| --- | --- |
| `net use` | The command that manages **network connections** (connections to shared folders). On its own, `net use` **lists** your current connections. |
| `*` | **All** connections |
| `/delete` | **Disconnect** them |
| `/y` | Answer **Yes** automatically (otherwise it asks "Continuing will cancel the connections. Do you want to continue?") |

👉 It removed the old connection to `\\192.168.0.101\Data` that was using **Administrator**. Windows only allows **one user per server** at a time, so the old connection had to go before connecting as someone else. (Otherwise you get error 1219: *"Multiple connections to a server by the same user, using more than one user name, are not allowed."*)

**Command 2: `net use \\192.168.0.101\Data /user:WINSRVASNZ01\vergank *`**

| Part | Meaning |
| --- | --- |
| `net use` | Make a network connection |
| `\\192.168.0.101\Data` | **Where**: the share. `\\` + server (IP or name) + `\` + share name. This is called a **UNC path**. `\\WINSRVASNZ01\Data` also works. |
| `/user:WINSRVASNZ01\vergank` | **Who**: sign in as **vergank**, the user that lives on the server **WINSRVASNZ01**. Format: `ComputerName\UserName`. |
| `*` (at the end) | **Ask me for the password** (hidden while typing), instead of writing it in the command where anyone can see it. |

"**The command completed successfully**" = connected **as vergank**.

> **Other useful forms:** `net use` (list connections) · `net use Z: \\192.168.0.101\Data /user:WINSRVASNZ01\vergank *` (connect **and** give it drive letter Z:) · `net use Z: /delete` (disconnect just Z:).

### It worked: open the share as vergank

1. **Win + R** → `\\192.168.0.101\Data` → **OK**.

   ![Run \\\\192.168.0.101\\Data again](../screenshots/29-run-unc-path-again.png)

2. The folder opens: **Network › 192.168.0.101 › Data**, with khalid, vergank and vergank-test.

   ![Share opened: Network > 192.168.0.101 > Data](../screenshots/30-share-opened-as-vergank.png)

3. As vergank over the network I **created** `shared.txt` and a file called `a`. Then right-click **a** → **Delete**: no shield, it's deleted straight away.

   ![Right-click file a → Delete (photo)](../screenshots/31-vergank-delete-file-a.png)

   ![After delete: khalid, vergank, vergank-test, shared.txt](../screenshots/32-after-delete-shared-txt.png)

**Why could vergank delete `a`?** He **created** it, so **CREATOR OWNER** gives him full control of **his own** file. Deleting **khalid.txt** is different: it's khalid's file (see step 4).

4. **Final proof: try to delete khalid.txt over the network** (still as vergank). Select **khalid** → Delete. First Windows asks *"Are you sure you want to permanently delete these 1 items?"*. That's **not** a permission check: a network share has **no Recycle Bin**, so deletes are always permanent. Click **Yes**.

   ![Permanently delete? (no Recycle Bin on a share)](../screenshots/33-delete-khalid-txt-permanently.png)

   Then: **"File Access Denied. You require permission from WINSRVASNZ01\\khalid to make changes to this file."**

   ![File Access Denied: permission from WINSRVASNZ01\\khalid](../screenshots/34-file-access-denied-khalid-owner.png)

   **Why?** The **share** allows network team **Change** (which includes delete). But the **NTFS** permissions on khalid.txt don't let vergank delete it: it's **khalid's** file (CREATOR OWNER), so Windows says you need khalid's permission. **Share and NTFS are both checked, and the stricter one wins.**

> **Note:** creating files over the network only works when the **share** (network team = Change) **and** the **NTFS** permissions both allow it. In **Part 3** I then added a **Deny Write** for network team, and creating files here failed.

---

## Troubleshooting (so far)

| Problem | Likely cause and fix |
| --- | --- |
| Right-click → New only shows **Folder** | Use Notepad → Save As, or PowerShell `Out-File` / `New-Item`. |
| Delete has a 🛡️ shield and asks for the admin password | You don't have delete rights on that file (it isn't yours). That's NTFS working. |
| Can't **Remove** an entry in Advanced | It's **inherited**. Click **Disable inheritance** → **Convert** first. |
| After Disable inheritance, the folder has no entries at all | You picked **Remove all** instead of **Convert**. Click **Enable inheritance** and try again. |
| khalid can still create files after giving Security Read | **Users** still has create rights. Permissions add up: remove the Users entries. |
| From another server: "You do not have permission to access \\\\192.168.0.101\\Data" | Windows sent the user you're signed in as (e.g. Administrator), who isn't allowed on the share. Use `net use * /delete /y`, then `net use \\192.168.0.101\Data /user:WINSRVASNZ01\vergank *`. |
| A `net use` window flashes and closes | You ran it from the **Run** box. Open **cmd** first and type it there. |
| Error 1219 "Multiple connections … more than one user name" | You're already connected to that server as someone else. `net use * /delete /y` first. |

## Check your understanding

1. What's the difference between an **inherited** and an **explicit** permission?
2. Why did **Delete** on khalid.txt show a shield when vergank tried it?
3. Why did we choose **Convert** and not **Remove all**?
4. khalid is in **Security** (Read) and **Users** (Read + Create). What can he do, and why did we remove Users?
5. What's the difference between **implicit** and **explicit** deny?
6. What does **CREATOR OWNER** mean?
7. Over the network, **Sharing** says Everyone = Full and the **Security** tab says Read. What does the user get?
8. From Server 2022, how can I open `\\192.168.0.101\Data` as **khalid**? Give two ways.
9. Explain each part of `net use \\192.168.0.101\Data /user:WINSRVASNZ01\vergank *`.
10. Why did the first try as **Administrator** say "You do not have permission", and why run `net use * /delete /y` first?

<details><summary>Answers</summary>

1. **Inherited** = copied automatically from the parent (e.g. from `E:\`); can't be removed directly. **Explicit** = set directly on this folder (Inherited from: None).
2. khalid.txt is **owned by khalid**. vergank only had Users rights (read + create), not delete. Only the owner (CREATOR OWNER) and admins can delete it, so Windows asked for admin credentials.
3. **Convert** keeps the existing rules as the folder's own, editable rules. **Remove all** would leave the folder with no rules at all, so nobody could open it until an admin adds new ones.
4. Permissions **add up**: he'd get Read **and** Create, so he wouldn't be read-only. Removing Users means only Security's Read applies.
5. **Implicit**: you're not on the list, so no access. **Explicit**: a Deny entry names you or your group; it beats any Allow.
6. Whoever **creates** a file or folder gets these rights (here Full control) on **their own** file.
7. **Read.** Both apply over the network and the **stricter** one wins.
8. (a) `net use \\192.168.0.101\Data /user:WINSRVASNZ01\khalid *` and type khalid's 2019 password. (b) Create a khalid with the **same name and password** on 2022 and sign in as him; Windows then sends matching credentials automatically. Both work because in a **workgroup** 2019 only trusts its **own** accounts.
9. `net use` = make a network connection; `\\192.168.0.101\Data` = which share (UNC path); `/user:WINSRVASNZ01\vergank` = sign in as vergank from the server WINSRVASNZ01; `*` = ask for the password (hidden).
10. Windows sent **Administrator**, who isn't in **network team**, and the share only allows network team. Windows allows only **one user per server** at a time, so the old Administrator connection had to be deleted before connecting as vergank (`*` = all, `/delete` = disconnect, `/y` = yes automatically).
</details>

**Previous:** [Lab 01: Create users and groups](../../Lab-01-Create-Users-Groups/English/Lab-Create-Users-Groups.md) · [Lab 03: Disk Management](../../Lab-03-Disk-Management/English/Lab-Disk-Management.md)
