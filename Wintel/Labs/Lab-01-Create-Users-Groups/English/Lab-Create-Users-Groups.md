# Lab 01: Create local users and groups on Server 2019

**Language:** English | [Roman Urdu](../Roman-Urdu/Lab-Create-Users-Groups-ur.md)

[← All labs](../../README.md) · Lab 01

## 🗺 Roadmap (the whole lab on one page)

![Lab 01 roadmap poster](../Lab-01-Roadmap-Poster-en.png)

_See also [the big map of all labs](../../English/Labs-Big-Map-en.png)._

In this lab you create **local user accounts** and **local groups** on Windows Server 2019 with the **Local Users and Groups** console (`lusrmgr.msc`), then put each user in a group. You also learn the same thing with `net` and PowerShell commands. These users and groups are used again in **Lab 04** (NTFS permissions and sharing).

> **Done for real on Dec 6, 2026** on my Windows Server 2019 VM (computer name **WINSRVASNZ01**). Every screenshot below is from my own lab. Step 6 (`net user` on the command line) is 📝 **to practice**.

## Words you need first

| Word | Simple meaning |
| --- | --- |
| **User account** | A name + password that lets one person sign in. Each person should have their own. |
| **Group** | A list of user accounts. You give permissions to the group, and every member gets them. |
| **Local account** | An account that lives **only on one computer**. It is stored in that computer's own account list (called the **SAM**, Security Account Manager). |
| **Domain account** | An account stored on a **domain controller** (Active Directory). It works on every computer in the domain. We'll learn this later. |
| **Workgroup** | A small network with **no domain controller**. Every computer manages its own accounts. Our lab is a workgroup right now. |
| **Built-in accounts/groups** | Accounts and groups Windows creates by itself, e.g. **Administrator**, **Guest**, **Administrators**, **Users**. |

### Local accounts in a workgroup: each server has its own list

Think of each server as a separate **building with its own guard and its own guest list**. Being on the list of building 2019 means nothing to the guard of building 2022.

```
WINSRVASNZ01 (2019)        Server 2022             Server 2025
  Administrator              Administrator           Administrator
  khalid                     (no khalid yet)         (no khalid yet)
  vergank
```

- The full name of my new user is **`WINSRVASNZ01\khalid`**: *computer name* \ *user name*. That prefix is how you can tell it's a **local** account.
- **Why this matters for Lab 04:** when I open the 2019 shared folder from Server 2022, I'll need a user called `khalid` **with the same password on 2022 too**, because 2022 doesn't know about 2019's accounts. (In a domain, one account works everywhere, which is one of the big reasons companies use domains.)

### Why give permissions to groups, not to single users?

Imagine 20 people in the network team and 15 folders. Giving each person access to each folder one by one = 300 settings to remember. With a group:

1. Give the **network team** group access to the 15 folders once.
2. A new person joins? **Add them to the group.** They get all 15 folders automatically.
3. Someone leaves? **Remove them from the group.** Done.

> **Rule of thumb (AGP):** **A**ccounts go into **G**roups, and **P**ermissions are given to groups.

## What you will build

| User name | Full name | Group |
| --- | --- | --- |
| `khalid` | khalid khan | **Security** (Khalid works in the security team) |
| `vergank` | Vergank Panchal | **network team** (Vergank works in the network team) |

> **Why "network team" and not "Network"?** Windows already has a built-in identity called **NETWORK** (it means "anyone connecting over the network"). A local group can't have the same name, so Windows refuses "Network". "network team" is fine.

## Step 1 — Open Local Users and Groups

1. Sign in to Server 2019 as **Administrator**.
2. Press **Win + R**, type **`lusrmgr.msc`**, press **Enter**. ("lusrmgr" = **L**ocal **Us**e**r** **M**ana**g**e**r**.)

   ![Run: lusrmgr.msc](../screenshots/01-run-lusrmgr.png)

3. The console has two folders: **Users** and **Groups**.

   ![Local Users and Groups console](../screenshots/02-lusrmgr-console.png)

> Other ways to open the same thing: **Server Manager → Tools → Computer Management → System Tools → Local Users and Groups**, or Win + R → `compmgmt.msc`.

## Step 2 — Create the user "khalid"

1. Click **Users**. You see the built-in accounts (**Administrator**, **DefaultAccount**, **Guest**, **WDAGUtilityAccount**) and **vergank**, which already existed from my first try at this lab.
2. Right-click an empty area → **New User…**

   ![Users list, right-click → New User](../screenshots/03-users-new-user-menu.png)

3. Fill in the **New User** box:

   | Field | What I typed | Meaning |
   | --- | --- | --- |
   | User name | `khalid` | The sign-in name (short, no spaces is best) |
   | Full name | `khalid khan` | Shown on the sign-in screen |
   | Description | (empty) | Optional note, e.g. job or ticket number |
   | Password / Confirm | (my own password, not written here) | Must meet the rules below |

   And the four tick boxes:

   | Tick box | What it does | For a lab |
   | --- | --- | --- |
   | **User must change password at next logon** | Ticked by default. The user picks their own password at first sign-in. | Good practice in real life |
   | User cannot change password | Only the admin can change it | Used for shared/service accounts |
   | Password never expires | Skips the "change password every 42 days" rule | Handy in a lab, not in real life |
   | Account is disabled | Account exists but can't sign in | e.g. someone on long leave |

4. Click **Create**, then **Close**. **khalid** (full name *khalid khan*) now appears in the list.

   ![khalid created](../screenshots/04-users-khalid-created.png)

> **Password rules on Windows Server (default):** at least **7 characters**, must use **3 of these 4**: capital letters, small letters, numbers, symbols, and must **not contain the user name**. Example pattern: `Lab@2026x` (make up your own; never put a real password in notes).

## Step 3 — Create the group "Security" with khalid in it

1. Click **Groups**. You see many built-in groups (Administrators, Users, Guests, Remote Desktop Users, …). Right-click an empty area → **New Group…**

   ![Groups list, right-click → New Group](../screenshots/05-groups-new-group-menu.png)

2. **Group name:** `Security` → click **Add…** to add members.

   ![New Group: Security, click Add](../screenshots/06-new-group-security-add.png)

3. In **Select Users**, check the two top boxes:
   - **Object types:** *Users or Built-in security principals* (we're looking for users).
   - **From this location:** **WINSRVASNZ01**, the server itself (a workgroup has no domain to search).

   Type **`khalid`** in the big box.

   ![Select Users: type khalid](../screenshots/07-select-users-type-khalid.png)

4. Click **Check Names**. `khalid` changes to **<u>WINSRVASNZ01\khalid</u>** (underlined). Underlined = **Windows found the account**. The `WINSRVASNZ01\` part proves it's a **local** account on this server. Click **OK**.

   ![Check Names → WINSRVASNZ01\khalid](../screenshots/08-check-names-winsrvasnz01-khalid.png)

   > If the name is **not** underlined and you get "Name Not Found", you typed it wrong or the user doesn't exist yet.

5. **khalid** is now in the **Members** list. Click **Create**.

   ![Security group with member khalid](../screenshots/09-security-member-khalid.png)

## Step 4 — Create the group "network team" with vergank in it

Same steps, still in the open New Group window (after Create it stays open, ready for the next group):

1. **Group name:** `network team` → **Add…** → type **`vergank`** → **Check Names** → **WINSRVASNZ01\vergank** → **OK**.

   ![network team: Check Names → WINSRVASNZ01\vergank](../screenshots/10-network-team-check-names-vergank.png)

2. **vergank** is in the Members list → **Create** → **Close**.

   ![network team with member vergank](../screenshots/11-network-team-member-vergank.png)

## Step 5 — Check the result

The two new groups appear **at the bottom** of the Groups list: **network team** and **Security**. (Built-in groups have a description; mine are empty because I didn't type one.)

![Groups list: network team and Security at the bottom](../screenshots/12-groups-created.png)

Double-click a group to see its members, or right-click a **user** → **Properties** → **Member Of** tab to see their groups. (khalid is also in **Users**: every new local user is added to the built-in **Users** group automatically.)

<details><summary>Same thing with commands (optional, run as Administrator)</summary>

**`net` commands** (old, work in Command Prompt and PowerShell):

```
net user khalid * /add /fullname:"khalid khan"
net localgroup "Security" /add
net localgroup "Security" khalid /add
net localgroup "network team" /add
net localgroup "network team" vergank /add

net user                      # list all local users
net localgroup "Security"     # list members of Security
```

The `*` makes Windows **ask** for the password, so it isn't saved in your command history.

**PowerShell** (newer, Server 2016 and later):

```powershell
$pw = Read-Host "Password for khalid" -AsSecureString
New-LocalUser -Name "khalid" -FullName "khalid khan" -Password $pw
New-LocalGroup -Name "Security"
Add-LocalGroupMember -Group "Security" -Member "khalid"
New-LocalGroup -Name "network team"
Add-LocalGroupMember -Group "network team" -Member "vergank"

Get-LocalUser                          # list users
Get-LocalGroupMember -Group "Security" # list members
```

Note: `net user` / `New-LocalUser` do **not** tick "User must change password at next logon" by default, unlike the GUI.

</details>

## Step 6 — Manage users from the command line (`net user`) 📝 To practice

Sometimes Computer Management / `lusrmgr.msc` is blocked on a server. The command line always works.

1. Press **Win + X** (or right-click **Start**) to open the hidden **power-user menu**.
2. Click **Windows PowerShell (Admin)** (or Command Prompt (Admin)). It must be **Run as administrator**, or the commands fail with "Access is denied".

| Task | Command |
| --- | --- |
| List all local users | `net user` |
| Create a user (asks for the password, hidden) | `net user testuser * /add` |
| Create a user with the password typed in | `net user testuser Pa55-Example! /add` |
| Disable a user | `net user testuser /active:no` |
| Enable a user | `net user testuser /active:yes` |
| Reset the password (asks twice, typing hidden) | `net user testuser *` |
| Show one user's details | `net user testuser` |
| Delete a user | `net user testuser /delete` (or `/del`) |

- On a fresh server, `net user` shows **Administrator**, **DefaultAccount**, **Guest**, **WDAGUtilityAccount**, plus any users you created (for me: **khalid**, **vergank**).
- **`*` vs typing the password:** if you type the password inside the `/add` command, it is **visible on screen** (anyone behind you, a screenshot, or a screen share can see it) and stays in the command history (press ↑). With `*`, Windows asks for it and **nothing shows** while you type. Prefer `*`.
- **"The passwords do not match"**: with `*` you type it twice and can't see it. Just run the command again and type both carefully.
- `Pa55-Example!` is only an example. Never write a real password in your notes.

### Disabled vs locked out

A student asked: "Is disabling the same as locking?" **No.**

| | Who does it | What it means | How to undo |
| --- | --- | --- | --- |
| **Disabled** | The **admin**, on purpose | Account is switched off. The user can't sign in at all. | `net user name /active:yes`, or untick **Account is disabled** |
| **Locked out** | **Windows**, automatically | Account is still enabled, but someone typed a **wrong password too many times**, so Windows blocks it for a while (like a banking app that locks you out after too many tries). | Wait for the lockout time to pass, or the admin unticks **Account is locked out** in the user's Properties |

> Lockout only happens if an **account lockout policy** is set (how many wrong tries, and for how long). That is a security policy setting we'll see with Group Policy later.

### Practice task (next time, on Server 2019)

- [ ] Open PowerShell as admin (Win + X). Run `net user` and note the list.
- [ ] Create a test user: `net user testuser * /add` (type a password twice).
- [ ] `net user` again: **testuser** is in the list. `net user testuser` shows "Account active: Yes".
- [ ] Disable it: `net user testuser /active:no`. Sign out and try to sign in as testuser. Expected: *"Your account has been disabled. Please see your system administrator."*
- [ ] Sign in as Administrator, enable it again: `net user testuser /active:yes`. Sign in as testuser: works.
- [ ] Reset its password: `net user testuser *`.
- [ ] Clean up: `net user testuser /delete`, then `net user` to check it's gone.
- [ ] Screenshot each step and send them, and I'll add them here.

## Verification checklist

| # | Check | How | Expected |
| --- | --- | --- | --- |
| 1 | User khalid exists | lusrmgr → Users, or `net user` | **khalid**, full name *khalid khan* |
| 2 | User vergank exists | same | **vergank**, *Vergank Panchal* |
| 3 | Security has khalid | double-click **Security**, or `net localgroup "Security"` | Member: **khalid** |
| 4 | network team has vergank | double-click **network team** | Member: **vergank** |
| 5 | Accounts are local | Check Names result | **WINSRVASNZ01\khalid** and **WINSRVASNZ01\vergank** |
| 6 | khalid can sign in | Sign out → pick **khalid khan** on the sign-in screen | Desktop opens (may ask for a new password first) |

## Troubleshooting

| Problem | Likely cause and fix |
| --- | --- |
| "The password does not meet the password policy requirements" | Too short or too simple, or contains the user name. Use 7+ characters with 3 of: capitals, small letters, numbers, symbols. |
| "The user/group already exists" | The name is taken. (vergank already existed for me, so I didn't create it again.) |
| Can't create a group called **Network** | **NETWORK** is a built-in Windows identity. Use another name, e.g. **network team**. |
| Check Names says "Name Not Found" | Typo, the user doesn't exist yet, or **From this location** isn't the server itself. |
| lusrmgr.msc says it can't be used | On a **domain controller** there are no local users; use **Active Directory Users and Computers**. (Windows 11 **Home** doesn't have lusrmgr either.) |
| New user can't sign in to the server | Normal users can sign in locally on a member/standalone server; if blocked, check they're not **disabled**, and type the new password if asked to change it. |

## Check your understanding

1. What does **`lusrmgr.msc`** open, and what are its two folders?
2. What is the difference between a **local** account and a **domain** account?
3. After **Check Names**, khalid became **WINSRVASNZ01\khalid**. What do the two parts mean?
4. In Lab 04 I'll open the 2019 share from Server 2022. Why will I need to create **khalid** on 2022 as well?
5. Why give permissions to **groups** instead of single users?
6. Why couldn't the teacher name the group **Network**?
7. What does **User must change password at next logon** do?
8. Which commands add **khalid** to the **Security** group, with `net` and with PowerShell?
9. Which group does every new local user join automatically?
10. Why is `net user testuser * /add` safer than typing the password in the command?
11. What's the difference between a **disabled** account and a **locked-out** account?
12. Which command turns an account off, and which turns it back on?

<details><summary>Answers</summary>

1. **Local Users and Groups** ("Local User Manager"). Folders: **Users** and **Groups**.
2. A **local** account lives only on one computer (in its SAM). A **domain** account lives on the domain controller and works on every computer in the domain.
3. **WINSRVASNZ01** = the computer name (where the account lives), **khalid** = the user name. The computer-name prefix shows it's a **local** account. Underlined = Windows found it.
4. In a **workgroup** every server has its own accounts. Server 2022 has no idea who 2019's khalid is, so I create a **khalid with the same password** on 2022 and sign in as him.
5. Easier to manage: set permissions **once** for the group, then just add or remove people. You don't have to remember which user got access where.
6. **NETWORK** is already a built-in Windows identity (anyone connecting over the network), so the name is taken. He used **network team**.
7. At the user's first sign-in, Windows makes them choose a new password, so the admin never knows the user's real password.
8. `net localgroup "Security" khalid /add` and `Add-LocalGroupMember -Group "Security" -Member "khalid"`.
9. The built-in **Users** group.
10. With `*` the password is **hidden** while you type and isn't saved in the command history. Typed in the command, it's visible on screen.
11. **Disabled** = the admin switched it off on purpose; no sign-in at all. **Locked out** = Windows blocked it automatically after too many wrong passwords; the account is still enabled.
12. `net user name /active:no` turns it off; `net user name /active:yes` turns it back on.
</details>

## Cleanup

**Keep** both users and both groups: **Lab 04** (NTFS permissions and sharing on `E:\Data`) uses them.

**Next:** [Lab 04: NTFS permissions and folder sharing](../../Lab-04-NTFS-Permissions-and-Sharing/)
