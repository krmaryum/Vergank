# Wintel Day 04 — Class Notes (11/28/26)

Nov 28, 2026 · @khalid

**Lecture video:** [Wintel Day 04 on YouTube](https://youtu.be/-rVDVVBGieU) (https://youtu.be/-rVDVVBGieU)

**Language:** English | [Roman Urdu](../Roman-Urdu/Wintel-day-04-11-28-26-ur.md)

## Class overview

Day 4 was a hands-on "basic server administration" day. We prepared the three lab servers (Windows Server 2019, 2022 and 2025), learned two ways to protect lab VMs (copy-paste and snapshots), saw the difference between a workgroup and a domain, created and managed local users (in the GUI and with `net user`), connected the three servers on one network and pinged between them, created a new disk volume, and finished with folder permissions, groups and a shared folder opened from another server. The class was taught in Urdu/Hindi by Vergank Panchal; these notes are a full English rendering, organized by topic.

**Instructor's framing:** these are the everyday tasks an administrator gets on any Windows server: "create a disk", "create a partition", "resize it", "create a user", "reset a password". You don't do them on your own. They come to you as an **email** or as a **ticket / request item** in a ticketing tool, and you put the ticket number in your work (for example, in the user's description).

**Why three versions?** Last class's homework was to deploy 2019 and 2025 as well as 2022. Doing every role on all three shows you the small differences between versions, and lets you honestly say you have worked on Windows Server from 2019 to 2025.

**In simple words:** today we learned to keep our lab clean, to manage users, to connect servers, to add a drive and to control who can open a folder.

## Part 1 — Lab setup on all three servers

Do these settings on **every** server (2019, 2022 and 2025), after the OS and VMware Tools are installed.

### VMware keyboard tips

- **Ctrl+Alt+Enter** makes the VM full screen. In the **View** menu you can also choose **Exclusive mode**.
- Inside a VMware VM, press **Ctrl+Alt+Insert** instead of Ctrl+Alt+Delete. Your real computer catches Ctrl+Alt+Delete for itself, so VMware uses Insert to send it to the VM.
- The instructor's wallpapers were custom 4K "data center" images he made with ChatGPT, so every lab "feels" real. Your wallpaper can look different; that's fine.

### Before you start: Internet Explorer and Edge

- Server **2019** comes with **Internet Explorer**. The instructor removed it and installed **Microsoft Edge**, because later classes will need a browser.
- He will share a small **PowerShell script** that removes Internet Explorer (run it with **Run as administrator**). Either install Edge first and then remove IE, or the other way round.
- Server **2022 and 2025** already come with Edge.

### Setting 1: date and time zone

1. Open **Control Panel** and change **View by** to **Large icons**.
2. Open **Date and Time → Change time zone**.
3. Pick your own country's time zone (the instructor chose **UTC+05:30**, India) and click **OK**.

**Why:** later labs (especially domain labs) need all servers to have the correct, matching time.

### Setting 2: User Account Control (lab only!)

1. Control Panel → **Security and Maintenance** → **Change User Account Control settings**.
2. Move the slider to the bottom: **Never notify**. Click **OK**.

**Why:** you stop getting "Do you want to allow this app…?" prompts every time you install something or run a command.

**Warning:** this is a security weakness. Do it **only in your lab**, never on a company server. In a company keep the default level.

### Setting 3: give the server a name

Pick one naming convention and keep it for all future labs. The instructor uses **WinSrvAsNZ-01** style names:

- **Win** = Windows, **Srv** = server, **AsNZ** = AS Network Zone (his company), **01** = first server.

You can rename the server from **This PC → Properties → Rename this PC** (or System Properties → Computer Name → Change). A restart is needed.

### Comparing the three versions

| | Server 2019 | Server 2022 | Server 2025 |
| --- | --- | --- | --- |
| Login screen | Classic | Same as 2019 | New look (the Ctrl+Alt+Del prompt is different) |
| Start menu / taskbar | Classic | Slightly changed Start menu | **Centered** Start button, totally new Start menu |
| Browser | Internet Explorer | Edge built in | Edge built in |
| Command line | cmd / PowerShell | cmd / PowerShell | **Terminal** (opens PowerShell); `cmd` still works |
| Speed in a VM | Light | Light | Heavier; needs more resources |

- 2019 and 2022 are the most common in company production today. 2025 is also in production, but less often.
- If you can work on 2019, you can easily work on 2016 and 2012. A **2008** server looks very different, and **2003/2008 are no longer supported** by Microsoft, though you may still find one or two old ones in some projects.
- The ISO for 2025 the instructor shared already includes the **September** updates.

## Part 2 — Q&A: is Windows Server only for Active Directory?

A student asked: "Isn't Windows Server used mainly for Active Directory?" The instructor said no, that is a common misunderstanding.

- Windows Server can run many services: DNS, DHCP, file sharing, web services, backup and more. You can even run **Apache** on Windows. (Windows also has its own web server, **IIS**.)
- **Windows vs Linux:** neither is "defeating" the other. Both give the same kinds of services. Windows is preferred by people who like the graphical way and fewer steps; Linux by people comfortable on the command line.
- **Open source** (like Linux and Android) is great when you want to customize. That's why the instructor prefers Android over iOS.
- Microsoft offers **on-prem**, **virtualization** and **cloud** from one company. In Linux, different companies cover different parts.
- **Cloud did not remove data centers.** Cloud providers moved data centers into *their* buildings, but they still run on physical servers, routers and switches. For **governance, security, billing** or very large workloads, many companies still keep critical servers **on-prem**.
- **Government data** (for example, India's Aadhaar): governments usually keep it in their **own data centers**, and laws (data regulations) control how private companies may handle such data.

## Part 3 — Protecting your lab VMs: copy-paste and snapshots

You'll use these VMs again and again, and you don't want to reinstall Windows each time. First **power off** all three VMs.

### Hiding the extra VM files (optional)

Each VM folder (for example `server-2019`, `server-2022`, `server-2025`) has many files. The instructor hides all of them except the **.vmx** file, which is the file you double-click to open the VM.

1. In File Explorer, open **⋯ (three dots) → Options → View**.
2. Uncheck **Hide extensions for known file types** → OK. Now you can see `.vmx`, `.vmdk` and so on.
3. Press **Ctrl+A** to select all files, then **Ctrl+click** the `.vmx` file to unselect it.
4. Press **Alt+Enter** (Properties), tick **Hidden** → OK.

**Benefit:** you (or anyone opening the folder) see only one file, so there are fewer mistakes. While the VM is running, some extra files appear; they hide again after power off. This is **not real security**; anyone can turn on "show hidden files".

### Method 1: copy the VM folder ("desi jugaad")

1. Power off the VM and close VMware Workstation.
2. Copy the original VM folder and paste it to a new place, for example `E:\winterlab` or a new folder named after the lab (`DNS`, `DHCP`…).
3. Open the `.vmx` in the copy and do your lab there.
4. When the lab is finished, **delete the copy**, never the original.

The instructor called this the "jugaad" (quick workaround) method, but also said it is the safest: even if Windows gets corrupted, your original folder is untouched.

### Method 2: snapshots (the professional way)

A **snapshot** saves the VM's state at a moment in time, so you can go back to it later.

1. Right after building the server: **VM → Snapshot → Take Snapshot**. Name it, for example, **Fresh server 28-11-2026**.
2. Before a lab, take another snapshot named after the lab, for example **DNS**. Now you work "on top of" the DNS snapshot.
3. Open the list with **VM → Snapshot → Snapshot Manager**.
4. After the lab, go back to the clean state (see the correction below: **Revert to "Fresh server"**, then delete the DNS snapshot).
5. For the next lab (DHCP, VPN…), take a new snapshot with that lab's name.

**Note:** snapshots use extra disk space on your computer. A student said he uses VM **backups** instead and keeps just one snapshot. Both are fine; choose what works for you.

## Part 4 — Workgroup vs domain

Servers in companies work in one of two environments. (You'll also hear words like **prod**, **UAT** and **test** environments; those are a different idea, about the stage of a project.)

| | Workgroup | Domain |
| --- | --- | --- |
| Size | Small | 4, 400, 4,000 or 400,000 machines |
| Management | **Individual**: you manage each machine separately | **Centralized**: one place manages everything |
| Who can log in | Only the **local accounts** created on that machine | **Domain accounts** work on every joined machine |
| Needs | Nothing extra | **DNS** and **Active Directory** (the "pillar" services everything else depends on) |

A freshly installed Windows Server is always in a **workgroup**. Later, after DNS and AD are set up, we will join/promote servers to a domain.

### Show the important desktop icons

If **This PC** is missing from the desktop: right-click the desktop → **Personalize → Themes → Desktop icon settings**, and tick the icons. It's the same on 2019, 2022 and 2025.

The instructor's "basic attire" for a server desktop (like wearing the right clothes for an occasion):

- **User's files** (Administrator folder): your profile with Documents, Pictures, Downloads.
- **This PC**: open drives.
- **Network**: IP settings, firewall.
- **Recycle Bin**: restore or permanently delete files.
- **Control Panel**: many configurations.

### How to check workgroup or domain

- **2019:** right-click **This PC → Properties**. The **Workgroup** line shows in the System window.
- **2022:** This PC → Properties, then click a link on the right (the instructor clicked **System protection**; the **Domain or workgroup** / **Advanced system settings** link also works). In the **System Properties** dialog, the **Computer Name** tab shows the workgroup.
- **2025:** This PC → Properties, scroll down to the links (**Domain or workgroup**, **System protection**) and open the same dialog.
- Shortcut on all versions: **Win+R → `sysdm.cpl`**.

**First rule on any server:** check whether it is in a workgroup or a domain. That tells you which accounts can log in.

## Part 5 — Local users in the GUI (Computer Management)

### Opening Computer Management

- **Way 1:** right-click **This PC → Manage** (opens Server Manager) → **Tools → Computer Management**.
- **Way 2:** **Win+R → `compmgmt.msc`**.

The instructor's tip: there are always several ways to do one thing. You don't need to memorize (rattafication); practice until the shortcuts settle in your head.

### Creating a user

1. Computer Management → **Local Users and Groups → Users**. On a fresh server you only see **Administrator** (plus built-in accounts).
2. Right-click → **New User**.
3. Fill in: **User name** (he used *Vergank*), **Full name** (optional), **Description** (put the **ticket / request number** here, for example *CH-23-18-940*), **Password** and **Confirm password** (a lab password like *India@123*).
4. Choose the options (below) → **Create** → **Close**.

### The four checkboxes

| Option | What it does | When to use it |
| --- | --- | --- |
| **User must change password at next logon** | The user sets their own password at first login. | Real users. Recommended, because the admin knows the first password. |
| **User cannot change password** | The user can't change it; the "Change a password" option is greyed out for them. | **Service accounts** |
| **Password never expires** | No forced change. By default Windows asks for a new password every **42 days**. | **Service accounts** that must keep the same password |
| **Account is disabled** | Nobody can log in with it. | A new joiner starting on Monday; or a service account that should never be used to log in |

**Service account:** an account made for a program, not for a person. Examples: a script that runs from **Task Scheduler**, or a **backup tool** (like Veeam) whose service needs an account to run. You don't change these passwords every few weeks, so you use "cannot change" / "never expires".

**Example: new joiner.** HR says the user joins on Monday. You create the account today as **disabled**, so nobody can misuse it, and you **enable** it on Monday.

### Disabled accounts, enabling, and resetting a password

- A disabled account shows a small **down arrow** on its icon (easier to see with **View → Large icons**).
- **Enable:** right-click the user → **Properties** → untick **Account is disabled** → Apply → OK.
- **Reset a forgotten password:** right-click the user → **Set Password… → Proceed** → type a new password (he used *Hello@123*) → OK. Then tell the user.
- **Best practice:** after a reset, open **Properties** and tick **User must change password at next logon** again, so the user picks their own password.
- To change your **own** password: press Ctrl+Alt+Insert (in VMware) → **Change a password**.

**Two kinds of accounts:** most environments have **administrators / super users** (many permissions, they help others) and **normal users** (can only do their own work, and go to the admin when they have a problem).

## Part 6 — Local users from the command line (net user)

Sometimes Computer Management is **blocked** on a server. The alternative is the command line.

1. Press **Win+X** (or right-click **Start**) to open the hidden power-user menu.
2. Open **PowerShell** or **Command Prompt** with **Run as administrator**.

| Task | Command |
| --- | --- |
| List all local users | `net user` |
| Create a user | `net user Irshad India@123 /add` |
| Disable a user | `net user Irshad /active:no` |
| Enable a user | `net user Irshad /active:yes` |
| Reset password (asks twice, typing is hidden) | `net user Irshad *` |
| Delete a user | `net user Irshad /delete` (or `/del`) |

- On a fresh server `net user` shows: **Administrator, DefaultAccount, Guest, WDAGUtilityAccount** (and any users you created).
- When you type the password directly in the `/add` command, it is **visible on screen**. With `*` it is hidden.
- If you see "The passwords do not match", just type both again carefully.

### Disabled vs locked

A student asked: "Is disabling the same as locking?" No.

- **Disabled:** an admin turned the account off. The user can't log in at all.
- **Locked out:** the account is still enabled, but the user typed a **wrong password too many times**, so Windows blocks it for a while (like a banking app that locks you for 24 hours).

## Part 7 — Networking the three servers

Now we connect the three servers so they can "say hello" to each other. The instructor didn't re-teach IP addressing (it was covered in the Azure class); he'll share the IP addressing slides on **OneDrive**.

### What is a "host"?

A **host** is the end machine you are studying. In this class, hosts are **Windows servers**. In a Linux class they'd be RHEL/Ubuntu machines, and in VMware class they'd be ESXi hosts. Network devices like **routers and switches** are not called hosts.

### Q&A: is there SSH on Windows?

A student asked whether you can "SSH into" another Windows machine like in Linux. The instructor said: for command line use **Telnet**; for graphical use **RDP** (Remote Desktop), just as Linux uses **VNC** (for example TigerVNC) for graphics. (See *Points to double-check*: modern Windows does include SSH.)

### The IP plan

We use a **class C** private network (enough for our 3 servers):

| Server | IP address | Subnet mask | Default gateway | DNS |
| --- | --- | --- | --- | --- |
| Server 2019 | 192.168.0.**101** | 255.255.255.0 | 192.168.0.1 | blank (or 192.168.0.1) |
| Server 2022 | 192.168.0.**102** | 255.255.255.0 | 192.168.0.1 | blank (or 192.168.0.1) |
| Server 2025 | 192.168.0.**103** | 255.255.255.0 | 192.168.0.1 | blank (or 192.168.0.1) |

- He starts at **.101** because **.1 to .100** are already used by other devices and services (like a DHCP pool) in his own network. If two machines get the **same IP**, there is a **conflict** and neither works properly. His example: you don't name your second baby "Chintu" if the first one is already Chintu; you name him "Pintu".
- **Gateway** = your router's IP. In a company, the **network team** gives you the IP, gateway and DNS; you just enter what they give.
- **DNS** can be left **empty** for now, because we don't have our own DNS server yet. If you want internet, the gateway IP is enough in his network.

### Steps on each server

1. Right-click the network icon → **Open Network & Internet settings → Change adapter options** (or **Win+R → `ncpa.cpl`**).
2. He has **two network cards (LAN cards)** on each VM. One is enough; he **disabled** the second. (Multiple cards are needed later for **NLB** and **clustering**.)
3. Optional check: **Status → Details** shows each card's **MAC address** (physical address). Every card has a different one (his ended in …25 and …2F).
4. Right-click the active card → **Properties** → select **Internet Protocol Version 4 (TCP/IPv4)** (we're not using IPv6 now) → **Properties**.
5. Choose **Use the following IP address**, type the IP. The **subnet mask** fills in by itself when you press **Tab**. Type the gateway (and DNS if you want) → **OK → Close**.

### Turn off the firewall (lab only)

The servers can't answer each other until the firewall allows it. For the lab, the instructor turned it off:

1. Control Panel → **Windows Defender Firewall → Turn Windows Defender Firewall on or off**.
2. Choose **Turn off** for both **Private** and **Public** network settings → **OK**.

Do this on all three servers. (Safer alternative in *Points to double-check*.)

### Test with ping

1. On any server open **cmd** (on 2025, typing *Terminal* opens PowerShell; type **cmd** to get Command Prompt).
2. Type `ping 192.168.0.101` (a neighbour's IP) → Enter.
3. **Reply from 192.168.0.101…** means the servers are talking. Try the other IPs too.

**In simple words:** same network + unique IPs + firewall allowing ping = the servers can say hello.

## Part 8 — Creating a new disk volume (partition)

Common request: "Create a D/E drive for users." We tell users **never to keep data on C:**.

- C: is the **system/admin drive**; data there can be lost if Windows has a problem.
- With **Group Policy** you can even block users from opening C: ("you are not authorized").

### Steps (Disk Management)

1. Open **Computer Management → Storage → Disk Management**.
2. His disk was **250 GB**: **100 GB** used by C:, **150 GB unallocated** (free, not yet a drive).
3. Right-click the **unallocated** space → **New Simple Volume… → Next**.
4. **Size in MB.** Windows counts **1 GB = 1024 MB**, so 20 GB = 20 × 1024 = **20480** MB.
5. **Drive letter:** E (D: was already taken, usually by the CD/DVD drive) → Next.
6. **File system:** NTFS (see table) → **Volume label:** *Data* → tick **Perform a quick format** → Next → **Finish**.
7. Check in **This PC**: the new E: drive is there.

**No unallocated space?** On a virtual server, add/expand the disk in the hypervisor (virtualization class). On a physical server, install a new hard disk. A student with only a C: drive on his laptop asked if he can do this too: yes, if there is free space.

### File systems in the wizard

| File system | What the instructor said |
| --- | --- |
| **FAT (FAT32)** | No real security. You can only hide data or make it read-only. No user permissions. |
| **NTFS** | You can set permissions per **user or group**. Also offers **compression**. The normal choice; we chose it. |
| **ReFS** | "More advanced than NTFS". He said data is encrypted and compared it with BitLocker (see the correction below). |

### Format options

- **Quick format:** fast. Creates a fresh, empty file system.
- **Full (slow) format:** the instructor described it as "low-level / zero formatting" where tracks and sectors are rebuilt (see correction).
- **Enable file and folder compression:** only available with **NTFS** (greyed out for FAT and ReFS). A 1 GB file may take, say, 900–950 MB on disk, depending on the data. He left it off.

## Part 9 — Folder permissions (the Security tab, NTFS)

Setup for the demo: on Server 2019, a folder **E:\Data**, and two local users: **Khalid** and **Vergank** (the instructor's name).

### First test: no permissions set

- In a workgroup, the login screen lists **all local users** on the left; pick one.
- Logged in as **Khalid**: he could open E:, create a folder *Khalid* and a file *personal.txt* ("Hello this is test file").
- Logged in as **Vergank**: he could also create files. With no extra security, everyone can do everything.
- The **Administrator** (full power) can see all users' folders and files.
- Tip: **Alt+F4** on a normal user's desktop shows the sign-out/shut-down box. Be careful: in a VMware window, Alt+F4 by mistake can shut down a server.

### Setting the permissions

Goal: **Khalid = read only**, **Vergank = no access**.

1. Right-click the folder (or the drive) → **Properties → Security → Edit… → Add…**
2. Type the user name (**Khalid**) → **Check Names** → OK.
3. For Khalid tick **Allow: Read & execute** (and Read, List folder contents). Don't give Write or Modify.
4. **Add** Vergank and tick **Deny** for Full control → **Apply** → Yes → OK.

### Testing

- **Vergank** can open E: (the drive had no restriction) but opening **Data** says **You don't have permission**. Even in **Advanced** / **Auditing** / **Effective Access**, Windows asks for **administrator credentials**. A user can't give himself permissions.
- **Khalid** can open the folder and read all files (even Vergank's old file), but can't change or delete. If he clicks **Edit** on the Security tab, Windows asks for the **administrator password**. As the instructor joked: "you'll need to make friends with the administrator."

## Part 10 — Groups (Local Users and Groups)

Giving permissions user by user is hard to remember. Give them to **groups** instead.

1. Computer Management → Local Users and Groups → **Groups**. Some groups already exist by default.
2. Right-click → **New Group**. He created **Security** (Khalid works in the security team) and **network team** (Vergank works in the network team). "Network" was already taken by a built-in name, so he used "network team".
3. **Add** the members (Khalid → Security, Vergank → network team) → **Create**.
4. On the folder's **Security** tab, **remove** the old user permissions (Khalid and Vergank) and add the **groups** instead.

**Benefit:** when a new person joins the network team, you just add them to the group. They automatically get every access the group has. You don't need to remember where you gave which user permission.

## Part 11 — Sharing a folder on the network

Now we open the folder from **another server** (2022 or 2025).

### Share the folder (on Server 2019)

1. Right-click the folder → **Properties → Sharing → Advanced Sharing…**
2. Tick **Share this folder** (share name: *Data*) → **Permissions**.
3. First try: removed **Everyone** and added Khalid (Read) and Vergank (Deny) with **Advanced → Find Now** and Ctrl+click.
4. In the workgroup this didn't work smoothly (no proper credential prompt). So he changed it: share permissions = **Everyone** (allowed), and kept the real control on the **Security** tab with the **groups**: **Security = Read & execute**, **network team = Deny**.

**Rule of thumb from class:** the **Security** tab controls access on the machine; **Advanced Sharing** controls access over the network. (In a domain, the sharing permissions alone work smoothly.)

### Open the share from another server

1. On Server 2022/2025 press **Win+R** and type the **UNC path**: `\\192.168.0.101\Data` → Enter.
2. Problem: he was logged in as the 2022/2025 **Administrator**, who has nothing to do with the 2019 accounts. In a workgroup, each machine has its own accounts.
3. Fix: create the **same user with the same password** on the other server, then log in as that user:
   `net user Khalid India@123 /add`
4. Results:
   - **Vergank** (network team, Deny) → access denied box.
   - **Khalid** (Security, Read) → folder opens, files can be read; trying to **delete** fails, "Try again" also fails.

### Aside: audit policy

Later we'll study a Group Policy called **audit policy**. If a user with read-only permission tries to delete files, those **attempts are logged**, and the admin can see them (and even email the user about it). Like fingerprints on your front-gate lock: you can tell someone touched it.

## Career aside

- Admin life: on normal days the work is light (coffee, chats, "my increment isn't coming"). But when there is an **escalation** (a "bomb blast", like when a Microsoft data center outage hit services), you work until it's fixed, lunch or dinner or not. Monday mornings after a weekend can feel tense for this reason.
- Most of the year servers run smoothly; build and decommission activities come in waves. It depends on the project.
- The instructor's approach: a mix of **theory + practical + your own lab practice**. If any one of the three is missing, the class won't work as well.

## Points to double-check (exam vs class)

A few statements in class were simplified or don't match how Windows actually works. Learn the correct version. These come from my own knowledge, not a fresh lookup, so verify them against Microsoft Learn.

| Said in class | What's actually the case |
| --- | --- |
| Delete the lab snapshot (e.g., "DNS") and the lab changes are wiped | Deleting a snapshot in VMware **keeps** your current state and only removes the restore point (the data is merged). To throw away lab changes, first **Revert to** the "Fresh server" snapshot, **then** delete the lab snapshot. |
| Snapshots as a way to keep VMs safe | Good for labs, but a snapshot is **not a backup**. It depends on the original disk files; if those are lost or corrupted, the snapshot is useless. |
| Hiding VM files protects them from unauthorized people | Hidden files are easy to show ("Hidden items" in File Explorer). It only reduces mistakes. |
| UAC default is the third position from the top | The default is the **second** position ("Notify me only when apps try to make changes to my computer"). Never notify is the bottom. |
| Run `compmgmt.ms` | The command is **`compmgmt.msc`** (".msc" = Microsoft Management Console snap-in). |
| Windows has Telnet, not SSH | Windows Server 2019+ includes the **OpenSSH client**, and the **OpenSSH Server** is an optional feature. Telnet sends everything, including passwords, in **plain text**; don't use it in production. RDP is the graphical remote tool. |
| Class C can have 255 hosts | A /24 has 256 addresses but **254 usable** hosts (network and broadcast addresses can't be used). |
| Gateway/DNS IPs were read out as .101 or .103 in places | In the lab plan the gateway is the router, **192.168.0.1**. A server should not use its own or a neighbour's IP as its gateway. |
| Turn the firewall off so servers can ping | Fine for a quick lab. A safer way: keep the firewall on and enable the inbound rule **File and Printer Sharing (Echo Request - ICMPv4-In)**. There are also **three** profiles (Domain, Private, Public), not two. |
| ReFS encrypts your data; BitLocker uses ReFS | **ReFS = Resilient File System**. It is about **reliability** (detecting and repairing corruption, very large volumes), not encryption. ReFS does **not** support NTFS compression or EFS encryption. **BitLocker** is a separate whole-drive encryption feature, most often used on NTFS volumes. ("Razor file system" is not a name.) |
| FAT can make data read-only or hidden, nothing else | Correct that FAT has **no user/group permissions**. Read-only and hidden are just file attributes. NTFS also gives **EFS** file encryption, which FAT doesn't. |
| Full format = low-level / zero formatting that rebuilds tracks and sectors | A **full format** scans the whole volume for **bad sectors** (and on modern Windows writes zeros), which is why it's slow. True low-level formatting is done at the factory, not by Windows. |
| "Share" is for local, "Advanced Sharing" is for the network | Both create a **network share**. "Share…" is a simple wizard (it also sets NTFS permissions); **Advanced Sharing** gives direct control of **share permissions**. |
| Security tab = local, Sharing = network | Close. **NTFS (Security tab) permissions apply both locally and over the network.** Share permissions apply only over the network. Over the network, a user gets the **more restrictive** of the two. **Deny beats Allow.** |
| Workgroup share needed the same user on both servers | Correct, and here's why: in a workgroup there's no central account list, so Windows tries your current user name and password on the file server ("pass-through"). Matching name + password lets it in. You could also type the file server's credentials (`192.168.0.101\Khalid`) when asked. |
| Audit attempts are logged "in AD" | In a workgroup they go to the **Security log in Event Viewer** on the file server. Auditing must be turned on (audit policy) **and** set on the folder (Security → Advanced → Auditing). |
| "Lock" vs "disable" | Correct as taught. Account lockout only happens if an **account lockout policy** is set. |

**Extra detail:** the 42-day maximum password age is the Windows default **local security policy**; a company can change it.

## Summary

Day 4 turned the three fresh servers into a small, working lab and covered the daily basics of a Windows administrator.

- **Lab setup:** on 2019, 2022 and 2025 set the **time zone**, set **UAC to Never notify (lab only)**, and give each server a clear **name** (WinSrvAsNZ-01). Ctrl+Alt+Insert = Ctrl+Alt+Del inside VMware. 2025 has a centered taskbar and new Start menu; 2022 and 2025 have Edge built in.
- **Protect VMs:** copy the VM folder and work on the copy ("jugaad"), or take a **Fresh server** snapshot and one snapshot per lab. Revert to Fresh server after each lab.
- **Workgroup vs domain:** workgroup = individual management and local accounts only; domain = centralized, needs DNS + AD. Check it in This PC → Properties or `sysdm.cpl`.
- **Local users (GUI):** `compmgmt.msc` → Local Users and Groups. Know the four checkboxes: must change at next logon (real users), cannot change and never expires (service accounts), disabled (down arrow). Reset with Set Password, then tick "must change" again.
- **Local users (CLI):** `net user`, `/add`, `/active:no|yes`, `*` to reset, `/delete`. Disabled ≠ locked.
- **Networking:** 192.168.0.101/102/103, mask 255.255.255.0, gateway 192.168.0.1. Firewall off (lab) or allow ICMP. `ping` to test.
- **Disk:** Disk Management → New Simple Volume from unallocated space, size in MB (×1024), NTFS, quick format. Keep user data off C:.
- **Permissions:** Security tab = NTFS permissions (Read & execute, Deny). Users can't change their own permissions. Give permissions to **groups**, not users.
- **Sharing:** Advanced Sharing, open with `\\192.168.0.101\Data`. In a workgroup, the same user and password must exist on both machines. Audit policy will log forbidden attempts.

## Flashcards

Cover the Answer column and test yourself. Answers use the exam-correct values.

| # | Question | Answer |
| --- | --- | --- |
| 1 | Inside a VMware VM, which keys send Ctrl+Alt+Delete? | Ctrl+Alt+Insert |
| 2 | Which three settings do we do on every lab server first? | Time zone, UAC set to Never notify (lab only), and a server name |
| 3 | Should UAC be set to Never notify on a company server? | No. Lab only; keep the default level in production |
| 4 | What does the server name WinSrvAsNZ-01 mean? | Win = Windows, Srv = server, AsNZ = AS Network Zone, 01 = first server |
| 5 | Which version comes with Internet Explorer instead of Edge? | Windows Server 2019 (2022 and 2025 have Edge built in) |
| 6 | What looks new on the Server 2025 desktop? | Centered Start button/taskbar, new Start menu, new login screen, Terminal |
| 7 | Which file do you double-click to open a VMware VM? | The .vmx file |
| 8 | Why hide all VM files except the .vmx? | So only one file shows and you avoid mistakes. It is not real security |
| 9 | What is the "jugaad" way to keep the original VM clean? | Copy the VM folder to a new path, do the lab on the copy, delete the copy after |
| 10 | What is the professional way to keep a clean VM? | Snapshots: VM → Snapshot → Take Snapshot ("Fresh server"), then one per lab |
| 11 | After a lab, how do you really get back to the clean state? | Revert to the "Fresh server" snapshot, then delete the lab snapshot |
| 12 | Is a snapshot a backup? | No. It depends on the original disk files; keep real backups too |
| 13 | Two environments Windows servers work in? | Workgroup and Domain |
| 14 | Workgroup vs domain management? | Workgroup = each machine managed individually; domain = centralized management |
| 15 | Which two "pillar" services does a domain need? | DNS and Active Directory |
| 16 | Where do you check if a server is in a workgroup or domain? | This PC → Properties, or Win+R → `sysdm.cpl` → Computer Name tab |
| 17 | In a workgroup, which accounts can log in to a server? | Only the local accounts created on that server |
| 18 | Run command to open Computer Management? | `compmgmt.msc` |
| 19 | Where do you create a local user in the GUI? | Computer Management → Local Users and Groups → Users → New User |
| 20 | When do you tick "User must change password at next logon"? | For real users, so only they know their password |
| 21 | Which accounts use "cannot change password" and "never expires"? | Service accounts (backup tools, scheduled-task scripts) |
| 22 | Default maximum password age on Windows? | 42 days |
| 23 | How do you spot a disabled account in Computer Management? | A small down arrow on the user's icon |
| 24 | Disabled vs locked out? | Disabled = admin turned it off; Locked = too many wrong passwords, account still enabled |
| 25 | Command to list local users? | `net user` |
| 26 | Command to create user Irshad? | `net user Irshad India@123 /add` |
| 27 | Disable / enable a user from the command line? | `net user Irshad /active:no`  and  `net user Irshad /active:yes` |
| 28 | Reset a password with hidden typing? | `net user Irshad *` |
| 29 | Delete a local user from the command line? | `net user Irshad /delete` |
| 30 | Lab IP plan for the three servers? | 192.168.0.101 / .102 / .103, mask 255.255.255.0, gateway 192.168.0.1 |
| 31 | Why not use .1 to .100 in the instructor's lab? | They are already used; the same IP twice causes an IP conflict |
| 32 | Command to test that two servers can talk? | `ping 192.168.0.102` (any neighbour's IP) |
| 33 | Why can't the servers ping each other at first? | Windows Firewall blocks incoming ping (ICMP echo) by default |
| 34 | Size to type for a 20 GB volume? | 20 x 1024 = 20480 MB |
| 35 | FAT vs NTFS vs ReFS, one line each? | FAT: no permissions; NTFS: permissions, compression, EFS; ReFS: Resilient File System for reliability |
| 36 | Quick format vs full format? | Quick = new empty file system, fast; full = also scans the whole disk for bad sectors, slow |
| 37 | Allow and Deny both apply. Which wins? | Deny |
| 38 | Why give permissions to groups instead of users? | A new member gets all the group's access automatically; less to remember |
| 39 | Security tab vs Advanced Sharing? | Security = NTFS permissions (local and network); Advanced Sharing = share permissions (network only) |
| 40 | How do you open the share, and what is needed in a workgroup? | `\\192.168.0.101\Data`; the same user name and password must exist on both servers |

## Next class

- Start the first real server role: **DNS (Domain Name System)**, the first server in any environment. We'll move into "server ops" and configure a role.
- The instructor will upload the DNS slides (and the IP addressing slides) to **OneDrive**. He also has recorded DNS sessions on his channel.
- **Homework:** practice today's tasks yourself on **each** of the three servers: time zone, UAC, rename, snapshots, users (GUI and `net user`), static IPs and ping, a new volume, NTFS permissions with groups, and a shared folder opened from another server.
