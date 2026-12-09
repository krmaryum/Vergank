# Lab 03: Disk Management (add a disk, create volumes, shrink a drive)

**Language:** English | [Roman Urdu](../Roman-Urdu/Lab-Disk-Management-ur.md)

[← All labs](../../README.md) · Lab 03

## 🗺 Roadmap (the whole lab on one page)

![Lab 03 roadmap poster](../Lab-03-Roadmap-Poster-en.png)

_See also [the big map of all labs](../../English/Labs-Big-Map-en.png)._

In this lab you learn how Windows Server sees disks, how to add a new disk to a VM, and how to turn empty space into usable drives (volumes) with the mouse and with PowerShell. At the end you try the same idea on a real laptop by **shrinking** C: to make room for a new drive.

> **Done for real on Dec 6, 2026** on my Windows Server 2019 VM (Part A, ✅ done). Part B on my laptop (shrinking C:) was ✅ done the same evening. Part C (making D: 200 GB) was ✅ done right after. Look for the 🔧 **Real mistake** box.

## Words you need first

| Word | Simple meaning | House example |
| --- | --- | --- |
| **Disk** | The physical (or virtual) drive: the whole piece of storage. | A plot of land |
| **Partition** | A section of the disk that is marked out for use. | A fenced part of the plot |
| **Volume** | A partition that has a file system and (usually) a drive letter, so Windows can store files on it. | A finished house with an address |
| **Unallocated space** | Part of a disk that doesn't belong to any partition yet. Shown with a **black** bar. | Empty land, nothing built |
| **File system** | The way files are organised on a volume (NTFS, FAT32, ReFS). | The way rooms are arranged |
| **Format** | Writes a new, empty file system onto a volume. **Erases** what was there. | Clearing the house for new tenants |
| **Drive letter** | The name you see in File Explorer, like `C:` or `E:`. | The house number |
| **Initialize** | Gives a brand-new disk a partition table (MBR or GPT) so Windows can use it. | Registering the land |

### MBR vs GPT (the partition table)

| | **MBR** (Master Boot Record) | **GPT** (GUID Partition Table) |
| --- | --- | --- |
| Max disk size | 2 TB | Practically unlimited (about 9.4 ZB) |
| Max partitions | 4 primary (or 3 + extended) | 128 in Windows |
| Boot firmware | Old BIOS | UEFI (modern PCs) |
| Safety | One copy of the table | A backup copy at the end of the disk |
| Use today | Old systems only | **Default choice** for new disks |

### FAT32 vs NTFS vs ReFS (the file system)

| | **FAT32** | **NTFS** | **ReFS** |
| --- | --- | --- | --- |
| Max single file | **4 GB** | Very large (16 TB+ in practice) | Very large |
| Permissions (who can open a file) | No | **Yes** (NTFS permissions, Day 04) | Yes |
| Encryption | No | **EFS** per file; whole drive with **BitLocker** | Whole drive with **BitLocker** |
| Compression / disk quotas | No | Yes | Limited (depends on Windows version) |
| Can Windows boot from it? | No (only the small EFI partition) | **Yes** | No |
| Self-repair of damaged data | No | Basic (`chkdsk`) | **Yes** (built for resilience; auto-repair with Storage Spaces mirrors) |
| Typical use | USB sticks, cameras, EFI partition | **Normal choice** for Windows drives | Big storage servers, Storage Spaces, Hyper-V |

> **Class correction 1:** In class it was said that ReFS "encrypts" data. It **doesn't**. ReFS is about **resilience** (protecting data from corruption). Encryption on Windows is done by **BitLocker** (whole drive) or **EFS** (single files, NTFS only).
>
> **Class correction 2:** A **full format** is **not** a low-level format. A full format (unticking "Perform a quick format") writes a new file system **and** checks the whole volume for bad sectors (since Windows Vista it also writes zeros). A **low-level format** is done at the factory and marks the physical tracks on the disk. Users don't do it.

## Three ways to open Disk Management

1. **Run box:** `Win + R` → type **`diskmgmt.msc`** → OK.

   ![Run box with diskmgmt.msc](../screenshots/01-run-diskmgmt-msc.png)

2. **Right-click Start** (or `Win + X`) → **Disk Management**.

   ![Win+X menu with Disk Management](../screenshots/02-winx-menu-disk-management.png)

3. **Server Manager → Tools → Computer Management → Storage → Disk Management.**

   ![Server Manager Tools menu: Computer Management](../screenshots/03-server-manager-tools-computer-management.png)

   ![Computer Management: Storage → Disk Management](../screenshots/04-computer-management-storage.png)

`.msc` means **Microsoft Management Console** snap-in (like `dhcpmgmt.msc` from Day 06).

---

# Part A: Add a disk to the Server 2019 VM ✅

## Step 1 — Look at what you have

Open Disk Management on Server 2019:

![Disk 0 is full: System Reserved + C:, no unallocated space](../screenshots/05-disk0-no-unallocated-space.png)

**What you see:**

- **Disk 0** (80 GB): `System Reserved` (549 MB, has the boot files) + `C:` (79.46 GB). **No black bar**, so there's no unallocated space to make a new volume.
- **CD-ROM 0**: the Windows ISO, shown as **`D:`**. That's why our new drive will be **E:**, not D:.

To practise, we need empty space. In a VM, the easy way is to **add a new virtual disk**.

## Step 2 — Add a 20 GB virtual disk in VMware (on your host PC)

1. **Shut down** the VM (Start → Power → Shut down). VMware can add an NVMe disk only while the VM is off.
2. VMware → select **WinSRV-2019** → **Edit virtual machine settings** → **Add…** → **Hard Disk** → Next.

   ![VM Settings: Hard Disk selected, Add button](../screenshots/06-vm-settings-mistake-nat-adapter-2.png)

3. **Virtual disk type:** keep **NVMe (Recommended)** → Next.

   ![Select a Disk Type: NVMe](../screenshots/07-add-hard-disk-nvme.png)

4. **Create a new virtual disk** → Next.

   ![Create a new virtual disk](../screenshots/08-create-new-virtual-disk.png)

5. **Maximum disk size:** `20` GB. Leave "Allocate all disk space now" **unticked** (the file grows only as you use it). Choose **Split virtual disk into multiple files** → Next.

   ![Disk size 20 GB, split into multiple files](../screenshots/09-disk-size-20gb-split.png)

6. **Disk file:** keep the name it suggests (`WinSRV-2019-0.vmdk`) → **Finish**.

   ![Disk file name WinSRV-2019-0.vmdk](../screenshots/10-disk-file-name.png)

7. Click **OK**. **You should see:** **Hard Disk 2 (NVMe) 20 GB** in the Devices list.

   ![Hard Disk 2 (NVMe) 20 GB added](../screenshots/11-vm-hard-disk-2-added.png)

> 🔧 **Real mistake: an extra network adapter.**
>
> Look at the Devices list in the two pictures above: there's a **Network Adapter 2 = NAT** that I added by accident while clicking **Add…**. A second adapter on **NAT** gets an address from VMware and gives the VM internet. That breaks our clean lab network (all servers only on **Host-only**, `192.168.0.x`) and can confuse the DHCP lab later.
>
> **The fix:** in VM Settings, select **Network Adapter 2** → **Remove** → OK. Then check the Devices list shows only **one** Network Adapter (**Host-only**).
>
> **Lesson:** after any change in VM Settings, read the whole Devices list once before clicking OK.

## Step 3 — Initialize the new disk as GPT

1. Power on the VM and open **Disk Management**.
2. Windows sees the new disk and opens **Initialize Disk** by itself. (If it doesn't: right-click **Disk 1** → **Initialize Disk**.)
3. Make sure **Disk 1** is ticked, choose **GPT (GUID Partition Table)** → OK.

![Initialize Disk: Disk 1, GPT](../screenshots/12-initialize-disk-gpt.png)

Before this, Disk 1 said **Unknown, Not Initialized**. After it:

![Disk 1: Basic, 19.98 GB, Online, Unallocated](../screenshots/13-disk1-unallocated-19-98gb.png)

**You should see:** **Disk 1, Basic, 19.98 GB, Online**, with a **black** bar (Unallocated).

**Why 19.98 GB and not 20 GB?** GPT keeps a little space for itself: a hidden **Microsoft Reserved Partition (MSR, 16 MB)** that Windows creates on every GPT disk, plus the GPT tables at the start and the backup copy at the end. 20 GB = 20,480 MB; the wizard later says the maximum is **20,462 MB** = 19.98 GB. The missing ~18 MB is that reserved space. Nothing is wrong.

## Step 4 — Create E: "Data" with the New Simple Volume wizard

1. Right-click the **black Unallocated** area on Disk 1 → **New Simple Volume…**

   ![Right-click Unallocated → New Simple Volume](../screenshots/14-new-simple-volume-menu.png)

   (The other options, **Spanned / Striped / Mirrored / RAID-5**, need **more than one disk** and turn them into "dynamic" disks. They're for a later lab.)

2. Welcome page → **Next**.

   ![New Simple Volume Wizard welcome](../screenshots/15-wizard-welcome.png)

3. **Volume size:** type **`10240`** MB (= 10 GB, because 1 GB = 1024 MB). The page shows the maximum (20462 MB) and minimum (8 MB) → Next.

   ![Volume size 10240 MB](../screenshots/16-volume-size-10240mb.png)

4. **Assign the following drive letter: `E`** → Next.

   ![Assign drive letter E](../screenshots/17-drive-letter-e.png)

   The two other choices on this page:

   | Option | What it does | When it's used |
   | --- | --- | --- |
   | **Mount in the following empty NTFS folder** | The volume appears as a **folder** (for example `C:\Data`) instead of a new letter. | When you run out of letters, or want extra space inside an existing path. |
   | **Do not assign a drive letter or drive path** | The volume exists but has **no** letter or folder: hidden from File Explorer. | System/recovery partitions, or a disk you'll assign later. |

5. **Format this volume:** File system **NTFS**, Allocation unit size **Default**, Volume label **`Data`**, tick **Perform a quick format** → Next.

   ![Format: NTFS, label Data, quick format](../screenshots/18-format-ntfs-label-data.png)

   *Quick format* only writes a new empty file system (seconds). A full format also checks every sector (minutes or hours). On a brand-new disk, quick is fine.

6. Check the summary → **Finish**.

   ![Wizard summary: Simple Volume, Disk 1, 10240 MB, E:, NTFS, Data](../screenshots/19-wizard-summary.png)

**You should see:** **Data (E:) 10.00 GB NTFS, Healthy (Primary Partition)** and **9.98 GB Unallocated** left on Disk 1.

![Data (E:) created, 9.98 GB still unallocated](../screenshots/20-data-e-created.png)

## Step 5 — Create F: "Backup" with PowerShell

Same job, one command. Open **PowerShell as Administrator** and run (one line):

```powershell
New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter F | Format-Volume -FileSystem NTFS -NewFileSystemLabel "Backup"
```

![Typing the command](../screenshots/21-powershell-new-partition.png)

| Part | Meaning |
| --- | --- |
| `New-Partition -DiskNumber 1` | Make a partition on **Disk 1** |
| `-UseMaximumSize` | Use **all** the remaining unallocated space |
| `-DriveLetter F` | Give it the letter **F:** |
| `\|` (pipe) | Pass the new partition to the next command |
| `Format-Volume -FileSystem NTFS -NewFileSystemLabel "Backup"` | Format it as **NTFS** with the label **Backup** (quick format is the default) |

**You should see:** `DriveLetter F`, `FriendlyName Backup`, `FileSystemType NTFS`, `HealthStatus Healthy`, `Size 9.98 GB`.

![PowerShell result: F, Backup, NTFS, Healthy, 9.98 GB](../screenshots/22-powershell-backup-f-result.png)

**A pop-up may appear:** *"You need to format the disk in drive F: before you can use it. Do you want to format it?"* Click **Cancel**.

![Pop-up: You need to format the disk in drive F: → Cancel](../screenshots/23-format-disk-popup-cancel.png)

**Why does it appear?** `New-Partition` creates F: and gives it a letter **first**. For a split second F: exists but is still empty (RAW). Windows Explorer notices a new drive with no file system and asks to format it. Meanwhile `Format-Volume` is already doing that job. By the time you see the pop-up, F: is already formatted (Disk Management shows **Backup (F:) NTFS, Healthy**). Clicking **Format disk** would format it a second time: harmless on an empty drive, but dangerous to click on a drive with files. **Cancel** is correct.

<details><summary>Tip: avoid the pop-up next time</summary>

Create the partition without a letter, format it, then add the letter:

```powershell
$p = New-Partition -DiskNumber 1 -UseMaximumSize
$p | Format-Volume -FileSystem NTFS -NewFileSystemLabel "Backup"
$p | Set-Partition -NewDriveLetter F
```
</details>

## Step 6 — Final result (Part A)

![Disk 1: Data (E:) 10 GB + Backup (F:) 9.98 GB](../screenshots/24-final-data-e-backup-f.png)

| Disk | Volume | Size | File system | Made with |
| --- | --- | --- | --- | --- |
| Disk 0 | System Reserved | 549 MB | NTFS | Windows setup |
| Disk 0 | C: | 79.46 GB | NTFS | Windows setup |
| Disk 1 (new, GPT) | **E: Data** | 10.00 GB | NTFS | Disk Management wizard |
| Disk 1 (new, GPT) | **F: Backup** | 9.98 GB | NTFS | PowerShell |
| CD-ROM 0 | D: | 4.01 GB | UDF | Windows ISO |

Check in PowerShell too:

```powershell
Get-Disk
Get-Partition -DiskNumber 1
Get-Volume
```

---

# Part B: Make a new drive on my real laptop by shrinking C: ✅

On a real computer you usually **can't add a disk**, but you can **shrink** an existing volume to free space, then create a new volume in it.

## My laptop

| | |
| --- | --- |
| Model | **Microsoft Surface Laptop, 7th Edition** |
| Processor | Qualcomm **Snapdragon X** 12-core (X1E80100), **ARM64** |
| RAM | 16 GB |
| Storage | 954 GB SSD (one disk: Disk 0) |
| Windows | **Windows 11 Home** |
| Firmware | **UEFI**, Secure Boot **On** (that's why the disk is **GPT**) |

## What my laptop had before

![Laptop Disk 0: EFI 260 MB, C: 951.60 GB BitLocker, Recovery 2 GB](../screenshots/25-laptop-disk0-before-shrink.png)

| Partition | Size | Notes |
| --- | --- | --- |
| EFI System Partition | 260 MB | Boot files (FAT32). **Never touch.** |
| **C: Local Disk** | 951.60 GB | NTFS, **BitLocker Encrypted**, **520.77 GB free** |
| Recovery Partition | 2 GB | Windows recovery tools. **Never touch.** |
| Unallocated | none | |

**The plan:** shrink C: by **50 GB** (`51200` MB), then create a new simple volume in the freed space.

## Why shrinking is safe

- Shrink takes space **only from the free part** of C:. Your files stay where they are. C: has 520 GB free; we take only 50 GB.
- It can be **undone**: delete the new volume, then right-click C: → **Extend Volume** to give the space back.
- It works with BitLocker on. Windows handles it.

## What could go wrong (and how we prevent it)

| Risk | Prevention |
| --- | --- |
| **Power loss** in the middle of the shrink | Plug in the charger. Don't let the laptop sleep. |
| **BitLocker recovery prompt** at the next boot (asks for a 48-digit key) | **Save the BitLocker recovery key first** (below). With the key you can always unlock the drive. |
| Losing personal files if something fails | **Back up** important files (OneDrive, USB, or another disk). |
| Shrink refuses or offers less space | Some system files (page file, hibernation file, restore points) can't be moved. Close apps and try again, or shrink less. |

## Safety checklist (do this BEFORE shrinking)

- [ ] **Save the BitLocker recovery key:** Start → type **Manage BitLocker** → **Back up your recovery key** → save to your Microsoft account, a file on a USB drive, or print it. (You can also see it at `https://account.microsoft.com/devices/recoverykey` if it's saved to your Microsoft account.)
- [ ] **Back up** important files.
- [ ] **Plug in** the charger.
- [ ] **Close all apps**, including **VMware** (its big VM files are busy).

## Steps (what I did, Dec 6, 2026)

1. Open **Disk Management** (`diskmgmt.msc`). Right-click **C:** → **Shrink Volume…**

   ![Right-click C: → Shrink Volume (photo)](../screenshots/26-laptop-rightclick-c-shrink-volume.jpg)

2. Windows checks how much it can free: **"Querying volume for available shrink space, please wait…"** (this took about a minute).

   ![Querying Shrink Space](../screenshots/27-laptop-querying-shrink-space.png)

3. The **Shrink C:** dialog:

   | Field | Value | Meaning |
   | --- | --- | --- |
   | Total size before shrink in MB | 974437 | C: now (951.6 GB) |
   | Size of available shrink space in MB | 484907 | The most Windows can take (it stops before unmovable files) |
   | Enter the amount of space to shrink in MB | **51200** | What I typed: 50 × 1024 = 50 GB |
   | Total size after shrink in MB | 923237 | C: afterwards (901.6 GB) |

   Click **Shrink**.

   ![Shrink C: dialog with 51200 MB](../screenshots/28-laptop-shrink-dialog-51200.png)

4. **Result:** C: is now **901.60 GB** (still BitLocker Encrypted, **470.71 GB free**), and a **50.00 GB Unallocated** (black) area appears after it.

   ![C: 901.60 GB and 50.00 GB Unallocated](../screenshots/29-laptop-50gb-unallocated.png)

5. Right-click the **50.00 GB Unallocated** area → **New Simple Volume…** → **Next** on the welcome page.

   ![Right-click Unallocated → New Simple Volume (photo)](../screenshots/30-laptop-new-simple-volume-menu.jpg)

   ![New Simple Volume Wizard welcome](../screenshots/31-laptop-wizard-welcome.png)

6. **Volume size:** the maximum is **51199 MB**, not 51200. I kept **51199** → Next.

   ![Volume size 51199 MB](../screenshots/32-laptop-size-51199mb.png)

   **Why 1 MB less?** Windows starts every partition on a **1 MB boundary** (partition alignment, which makes disks faster). Lining the new partition up with that boundary costs 1 MB.

7. **Drive letter: D** → Next. On the laptop **D: was free** because the laptop has **no DVD drive**. (In the VM, D: was taken by the DVD drive, so the new drive got E:.)

   ![Assign drive letter D](../screenshots/33-laptop-drive-letter-d.png)

8. **Format:** **NTFS**, Allocation unit size **Default**, Volume label **`Data`**, **Perform a quick format** ticked → Next.

   ![Format: NTFS, Default, Data, quick format](../screenshots/34-laptop-format-ntfs-data.png)

9. Check the summary (Simple Volume, Disk 0, 51199 MB, D:, NTFS, Data, quick format) → **Finish**.

   ![Wizard summary](../screenshots/35-laptop-wizard-summary.png)

10. **Final result:**

    ![Final: C: 901.60 GB + Data (D:) 50.00 GB, both BitLocker Encrypted](../screenshots/36-laptop-final-data-d-50gb.png)

| Partition | Before | After |
| --- | --- | --- |
| EFI System Partition | 260 MB | 260 MB (unchanged) |
| **C:** Local Disk | 951.60 GB, 520.77 GB free | **901.60 GB**, 470.71 GB free |
| **D: Data** | — | **50.00 GB NTFS, BitLocker Encrypted, Healthy (Basic Data Partition)** |
| Recovery Partition | 2 GB | 2 GB (unchanged) |

> **Why C: and D: both say "BitLocker Encrypted": Device encryption.** Windows 11 **Home** doesn't have the full BitLocker app (that's in Pro and Server). Instead it has **Device encryption**, a simpler, automatic form of BitLocker. It turns on by itself on modern laptops like my Surface (which has a TPM chip and Secure Boot) once you sign in with a Microsoft account, and it saves the recovery key to that account. It encrypted **C:** from day one and also encrypted the new **D:** automatically. I didn't do anything. Disk Management just calls it "BitLocker Encrypted". Check it in **Settings → Privacy & security → Device encryption**.
>
> Because D: is encrypted too, **D: has its own recovery key**. Make sure both keys are saved: open `https://account.microsoft.com/devices/recoverykey` and check there is a key for C: and for D:. If D:'s is missing, run `manage-bde -protectors -get D:` in an admin terminal and save the 48-digit "Numerical Password".

---

# Part C: Make D: bigger, 50 GB → 200 GB ✅

I wanted D: to be **200 GB** instead of 50 GB. My first idea was **Extend Volume**, but it won't work here. Let's see why, and then the easy way.

## The rule: Extend only grows to the RIGHT

**Extend Volume** can only use **unallocated space that sits directly to the right** of the volume (right after it on the disk). It can't jump over another partition, and it can't grow to the left.

Think of books on a shelf: a book can only get thicker if there is an empty gap right next to it on its right side.

```
Now (Disk 0):
| EFI | C: 901.6 GB | D: 50 GB | Recovery 2 GB |
                               ^ right of D: is Recovery, not free
                                 -> Extend on D: is greyed out

If I shrink C: again by 150 GB:
| EFI | C: 751.6 GB | 150 GB free | D: 50 GB | Recovery 2 GB |
                      ^ the free space is on D:'s LEFT
                        -> Extend Volume on D: still can't use it
```

## The easy way: D: is empty, so delete it and make it again

```
Step 2, delete D:
| EFI | C: 901.6 GB | 50 GB free             | Recovery |

Step 3, shrink C: by 150 GB
| EFI | C: 751.6 GB | 150 + 50 = 200 GB free | Recovery |

Step 4, new volume
| EFI | C: 751.6 GB | D: Data 200 GB         | Recovery |
```

Free blocks that touch each other join into **one** unallocated block, so after step 3 Disk Management shows a single **200 GB Unallocated** area.

> ⚠️ **Delete Volume erases everything on D:.** That's fine **only because D: is empty**. If D: had files, copy them somewhere else first.

## Safety checklist (same as Part B)

- [ ] Charger plugged in, sleep off, all apps closed (including VMware).
- [ ] C:'s recovery key is saved (`https://account.microsoft.com/devices/recoverykey`).
- [ ] D: is really empty (step 1).

## Steps (what I did, Dec 6, 2026)

1. **Proof that Extend won't work:** right-click **Data (D:)**. **Extend Volume…** is **greyed out**, because there is no unallocated space to the right of D:.

   ![Right-click D: → Extend Volume greyed out (photo)](../screenshots/37-partc-rightclick-d-extend-greyed.jpg)

2. I checked that **D: was empty**, then right-clicked **Data (D:)** → **Delete Volume…**. Windows warns: *"Deleting this volume will erase all data on it."* → **Yes**.

   ![Delete simple volume warning](../screenshots/38-partc-delete-volume-warning.png)

3. A second warning, because D: is BitLocker-encrypted: *"The volume you selected to delete has been encrypted with BitLocker Drive Encryption. If you delete the volume, all data will be lost."* → **Yes**.

   ![BitLocker delete warning](../screenshots/39-partc-bitlocker-delete-warning.png)

4. 🔧 **Real problem:** *"The partition Data (D:) Simple Volume is currently in use. To force the deletion of this partition, click Yes."* Something was still using D:. It was a **File Explorer window open on D:**. I **closed File Explorer** and tried again, and the delete went through.

   ![Volume currently in use warning](../screenshots/40-partc-volume-in-use-warning.png)

   > **Lesson:** "currently in use" means a program has the drive open (File Explorer, a terminal sitting in `D:\`, a file open in an app). Don't force it. **Click No, close what is using the drive, and try again.** Forcing can make that program crash or lose data.

5. **D: is gone:** there is now **50.00 GB Unallocated** between C: and the Recovery partition.

   ![50.00 GB Unallocated after deleting D:](../screenshots/41-partc-50gb-unallocated.png)

6. Right-click **C:** → **Shrink Volume…**. Windows queries the free space again.

   ![Querying Shrink Space](../screenshots/42-partc-querying-shrink-space.png)

7. The **Shrink C:** dialog:

   | Field | Value | Meaning |
   | --- | --- | --- |
   | Total size before shrink in MB | 923237 | C: now (901.6 GB) |
   | Size of available shrink space in MB | 433707 | Less than last time (484907) because C: is already 50 GB smaller |
   | Enter the amount of space to shrink in MB | **153600** | 150 × 1024 = 150 GB |
   | Total size after shrink in MB | 769637 | C: afterwards (751.6 GB) |

   Click **Shrink**.

   ![Shrink C: by 153600 MB](../screenshots/43-partc-shrink-dialog-153600.png)

8. **The two free blocks joined:** the 150 GB from C: and the 50 GB from the old D: sit next to each other, so Disk Management shows **one 200.00 GB Unallocated** block. C: is now **751.60 GB** (320.65 GB free).

   ![C: 751.60 GB and 200.00 GB Unallocated](../screenshots/44-partc-200gb-unallocated.png)

9. Right-click the **200.00 GB Unallocated** → **New Simple Volume…** → **Next**.

   ![New Simple Volume Wizard welcome](../screenshots/45-partc-wizard-welcome.png)

10. **Volume size:** the maximum is **204799 MB** (153600 + 51200 = 204800, minus the same 1 MB for alignment as in Part B). I kept the maximum → Next.

    ![Volume size 204799 MB](../screenshots/46-partc-size-204799mb.png)

11. **Drive letter: D** → Next.

    ![Drive letter D](../screenshots/47-partc-drive-letter-d.png)

12. **NTFS**, **Default**, label **`Data`**, **quick format** → Next.

    ![Format NTFS, Default, Data, quick format](../screenshots/48-partc-format-ntfs-data.png)

13. Summary: Simple Volume, Disk 0, 204799 MB, D:, NTFS, Default, Data, quick format → **Finish**.

    ![Wizard summary](../screenshots/49-partc-wizard-summary.png)

14. **Final result:**

    ![Final: C: 751.60 GB + Data (D:) 200.00 GB, both BitLocker Encrypted](../screenshots/50-partc-final-data-d-200gb.png)

| Partition | Before Part C | After Part C |
| --- | --- | --- |
| EFI System Partition | 260 MB | 260 MB (unchanged) |
| **C:** Local Disk | 901.60 GB, 470.71 GB free | **751.60 GB**, 320.65 GB free |
| **D: Data** | 50.00 GB | **200.00 GB NTFS, BitLocker Encrypted, Healthy** (199.90 GB free) |
| Recovery Partition | 2 GB | 2 GB (unchanged) |

> 🔑 **Back up the new D: recovery key now.** Device encryption encrypted the new D: again with a **brand-new key**; the old D: key is useless. Start → **Manage BitLocker** → **D:** → **Back up your recovery key**, or check `https://account.microsoft.com/devices/recoverykey` for a new D: entry.

---

## Verification checklist

| # | Check | Where | Expected |
| --- | --- | --- | --- |
| 1 | VM has only one network adapter | VM → Settings | **Network Adapter: Host-only** only, no Network Adapter 2 |
| 2 | New disk is in the VM | VM → Settings | **Hard Disk 2 (NVMe) 20 GB** |
| 3 | Disk 1 initialized | Disk Management | **Disk 1, Basic, Online**, 19.98 GB |
| 4 | Disk 1 is GPT | `Get-Disk` | `Partition Style: GPT` for Disk 1 |
| 5 | E: exists | Disk Management / File Explorer | **Data (E:)** 10.00 GB NTFS Healthy |
| 6 | F: exists | Disk Management / File Explorer | **Backup (F:)** 9.98 GB NTFS Healthy |
| 7 | No unallocated space left on Disk 1 | Disk Management | No black bar on Disk 1 |
| 8 | (Part B) Laptop C: shrunk | Disk Management on laptop | **C: 901.60 GB** |
| 9 | (Part B) Laptop new volume | Disk Management on laptop | **Data (D:) 50.00 GB NTFS**, Healthy |
| 10 | (Part B) Both recovery keys saved | Manage BitLocker | Keys for **C:** and **D:** backed up |
| 11 | (Part C) D: resized | Disk Management on laptop | **C: about 751.60 GB**, **Data (D:) 200.00 GB** NTFS |
| 12 | (Part C) New D: key saved | Manage BitLocker | New key for **D:** backed up |

## Troubleshooting

| Problem | Likely cause and fix |
| --- | --- |
| Delete Volume says the volume is **currently in use** | A program has the drive open (in Part C it was File Explorer). Click **No**, close it, and try again. Don't force it. |
| **Extend Volume** is greyed out | There's no unallocated space **directly to the right** of the volume. See Part C. |
| New disk doesn't show in Disk Management | VM wasn't off when you added it, or you didn't click OK. Check VM Settings, then **Action → Rescan Disks**. |
| Disk shows **Unknown, Not Initialized** | Right-click **Disk 1** (the grey box on the left) → **Initialize Disk** → GPT. |
| Disk shows **Offline** | Right-click the disk → **Online**. |
| "New Simple Volume" is greyed out | You right-clicked a volume, not the **black Unallocated** area, or the disk isn't initialized. |
| Letter **D:** isn't offered | It's already used by the **DVD drive**. Use E:, or change the DVD's letter first. |
| "You need to format the disk in drive F:" after PowerShell | Normal (see Step 5). Click **Cancel**. |
| `New-Partition`: "Not enough available capacity" | No unallocated space left on that disk. Check with `Get-Disk` / Disk Management. |
| VM suddenly has internet / a second IP | An extra **NAT** network adapter was added. Remove **Network Adapter 2** in VM Settings. |
| **Shrink** offers much less than expected | Unmovable files (page file, hibernation, restore points) sit near the end of C:. Shrink less, or close apps and retry. |
| BitLocker asks for the recovery key after shrinking | Type the 48-digit key you saved. That's why you save it first. |

## Check your understanding

These are the quick-check questions from lab day. Try to answer before opening the answers.

1. Why did the new drive get **E:** and not D:?
2. You added a 20 GB disk, but Disk Management shows **19.98 GB**. Why?
3. Why did we choose **GPT** and not MBR?
4. What's the difference between a **partition** and a **volume**?
5. Why did I click **Cancel** on "You need to format the disk in drive F:"?
6. Does **ReFS** encrypt data? What does?
7. Is a **full format** the same as a **low-level format**?
8. You need to copy a **6 GB** video file to a USB stick formatted **FAT32**. What happens, and how do you fix it?
9. Why is shrinking C: on the laptop safe, and what must you do first?
10. What was wrong with **Network Adapter 2 (NAT)** in the VM?
11. Why did the new drive get **D:** on the laptop but **E:** on the VM?
12. I asked to shrink **51200** MB, but the new volume could only be **51199** MB. Where did 1 MB go?
13. I wanted to grow D: from 50 GB to 200 GB. Why can't **Extend Volume** on D: do it, and what did we do instead?

<details><summary>Answers</summary>

1. **D:** was already used by the **DVD drive** (the Windows ISO). Windows gives the next free letter.
2. GPT keeps about 18 MB for itself: the hidden **Microsoft Reserved Partition (16 MB)** plus the GPT tables and their backup copy. 20,480 MB − 18 MB = 20,462 MB ≈ 19.98 GB.
3. GPT is the modern standard: disks larger than 2 TB, up to 128 partitions, a backup copy of the table, and it's needed for UEFI boot. MBR is only for old systems.
4. A **partition** is a marked-out section of the disk. A **volume** is a partition that has a **file system** (and usually a letter), so you can store files on it.
5. `New-Partition` gave F: its letter a moment before `Format-Volume` finished, so Explorer saw an empty (RAW) drive and asked. The format was already done by PowerShell. Clicking **Format** would format it again for nothing.
6. **No.** ReFS is about **resilience** (protecting data from corruption). Encryption is done by **BitLocker** (whole drive) or **EFS** (files on NTFS).
7. **No.** A full format writes a new file system and checks every sector for errors. A low-level format is done at the factory.
8. It **fails**: FAT32 can't hold a file bigger than **4 GB**. Back up the stick, then format it as **exFAT** or **NTFS**.
9. Shrink only uses **free** space (C: has 520 GB free, we take 50 GB), and it can be undone with **Extend Volume**. First: **save the BitLocker recovery key**, back up files, plug in the charger, close apps (including VMware).
10. It was added **by accident**. A NAT adapter gives the VM a second IP and internet from VMware, which breaks our Host-only lab network. I removed it.
11. On the VM, **D:** was already taken by the **DVD drive** (Windows ISO), so the next free letter was E:. The laptop has **no DVD drive**, so D: was free.
12. **Partition alignment:** Windows starts each partition on a 1 MB boundary for speed. Lining up the new partition costs 1 MB, so the maximum was 51199 MB.
13. Extend only uses unallocated space **directly to the right** of the volume. Right of D: is the **Recovery** partition, and shrinking C: puts the free space on D:'s **left**. D: was empty, so we **deleted** D:, shrank C: by 150 GB so the free space joined into one 200 GB block, and made a new 200 GB D:.
</details>

## Cleanup

- **Part A:** keep **E:** and **F:**: they're useful for later labs (shared folders, NTFS permissions, backups). To undo: right-click each volume → **Delete Volume**, then remove **Hard Disk 2** in VM Settings.
- **Part C:** after the resize, D: is 200 GB. To give the space back to C:: delete D:, then right-click **C:** → **Extend Volume** (the free space is now right of C:, so it works).
- **Part B:** keep the new volume, or undo it: delete the new volume → right-click **C:** → **Extend Volume** → use all the free space.

**Previous:** [Lab 02: Static IP on three servers](../../Lab-02-Static-IP-Three-Servers/English/Lab-Static-IP-Three-Servers.md)
