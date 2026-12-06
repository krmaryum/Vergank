# Lab 03: Disk Management (disk add karna, volumes banana, drive shrink karna)

**Zabaan (Language):** [English](../English/Lab-Disk-Management.md) | Roman Urdu

[← Saari labs](../../README.md) · Lab 03

> **Note:** Button aur menu ke naam English mein hi likhe gaye hain, kyun ke screen par aap ko English mein hi nazar aayenge.

Is lab mein aap seekhenge ke Windows Server disks ko kaise dekhta hai, VM mein naya disk kaise add karte hain, aur khaali jagah ko mouse aur PowerShell dono se istemal ke qaabil drives (volumes) mein kaise badalte hain. Aakhir mein yahi kaam asli laptop par C: ko **shrink** kar ke naye drive ke liye jagah bana kar karte hain.

> **6 Dec 2026 ko asal mein kiya gaya** mere Windows Server 2019 VM par (Part A, ✅ mukammal). Laptop wala Part B (C: shrink karna) usi shaam ✅ mukammal hua. 🔧 **Asal ghalti** wala box dekhein.

## Pehle yeh alfaaz samjhein

| Lafz | Aasaan matlab | Ghar wali misaal |
| --- | --- | --- |
| **Disk** | Physical (ya virtual) drive: poori storage. | Zameen ka plot |
| **Partition** | Disk ka ek hissa jo istemal ke liye nishaan laga diya gaya. | Plot ka ek ghera hua hissa |
| **Volume** | Woh partition jis par file system aur (aam taur par) drive letter ho, taa ke Windows files rakh sake. | Mukammal ghar jis ka pata ho |
| **Unallocated space** | Disk ka woh hissa jo abhi kisi partition ka nahi. **Kaali** patti se dikhta hai. | Khaali zameen |
| **File system** | Volume par files ko tarteeb dene ka tareeqa (NTFS, FAT32, ReFS). | Kamron ki tarteeb |
| **Format** | Volume par naya, khaali file system likhta hai. Pehle wala sab **mita** deta hai. | Naye kirayedaron ke liye ghar khaali karna |
| **Drive letter** | File Explorer mein naam, jaise `C:` ya `E:`. | Ghar number |
| **Initialize** | Naye disk ko partition table (MBR ya GPT) deta hai taa ke Windows usay use kar sake. | Zameen register karwana |

### MBR vs GPT (partition table)

| | **MBR** (Master Boot Record) | **GPT** (GUID Partition Table) |
| --- | --- | --- |
| Zyada se zyada disk size | 2 TB | Taqreeban be-hadd (takreeban 9.4 ZB) |
| Zyada se zyada partitions | 4 primary (ya 3 + extended) | Windows mein 128 |
| Boot firmware | Purana BIOS | UEFI (naye PCs) |
| Hifazat | Table ki ek copy | Disk ke aakhir mein backup copy |
| Aaj kal | Sirf purane systems | Naye disks ke liye **default** |

### FAT32 vs NTFS vs ReFS (file system)

| | **FAT32** | **NTFS** | **ReFS** |
| --- | --- | --- | --- |
| Ek file ka zyada se zyada size | **4 GB** | Bohat bara (amalan 16 TB+) | Bohat bara |
| Permissions (kaun file khol sakta hai) | Nahi | **Haan** (NTFS permissions, Day 04) | Haan |
| Encryption | Nahi | Har file ke liye **EFS**; poori drive **BitLocker** se | Poori drive **BitLocker** se |
| Compression / disk quotas | Nahi | Haan | Mehdood (Windows version par munhasir) |
| Kya Windows is se boot ho sakti hai? | Nahi (sirf chhota EFI partition) | **Haan** | Nahi |
| Kharab data ki khud marammat | Nahi | Basic (`chkdsk`) | **Haan** (resilience ke liye bana; Storage Spaces mirror ke saath auto-repair) |
| Aam istemal | USB, camera, EFI partition | Windows drives ke liye **aam chunao** | Bare storage servers, Storage Spaces, Hyper-V |

> **Class ki durusti 1:** Class mein kaha gaya ke ReFS data ko "encrypt" karta hai. Aisa **nahi** hai. ReFS **resilience** (data ko kharab hone se bachana) ke baare mein hai. Windows par encryption **BitLocker** (poori drive) ya **EFS** (single files, sirf NTFS) karta hai.
>
> **Class ki durusti 2:** **Full format** aur **low-level format** ek cheez **nahi**. Full format ("Perform a quick format" untick karna) naya file system likhta hai **aur** poore volume mein bad sectors check karta hai (Windows Vista se zeros bhi likhta hai). **Low-level format** factory mein hota hai aur disk ke physical tracks banata hai. Users yeh nahi karte.

## Disk Management kholne ke teen tareeqe

1. **Run box:** `Win + R` → **`diskmgmt.msc`** likhein → OK.

   ![Run box mein diskmgmt.msc](../screenshots/01-run-diskmgmt-msc.png)

2. **Start par right-click** (ya `Win + X`) → **Disk Management**.

   ![Win+X menu mein Disk Management](../screenshots/02-winx-menu-disk-management.png)

3. **Server Manager → Tools → Computer Management → Storage → Disk Management.**

   ![Server Manager Tools menu: Computer Management](../screenshots/03-server-manager-tools-computer-management.png)

   ![Computer Management: Storage → Disk Management](../screenshots/04-computer-management-storage.png)

`.msc` ka matlab **Microsoft Management Console** snap-in hai (jaise Day 06 ka `dhcpmgmt.msc`).

---

# Part A: Server 2019 VM mein disk add karna ✅

## Step 1 — Dekhein aap ke paas kya hai

Server 2019 par Disk Management kholein:

![Disk 0 bhara hua: System Reserved + C:, koi unallocated space nahi](../screenshots/05-disk0-no-unallocated-space.png)

**Kya nazar aa raha hai:**

- **Disk 0** (80 GB): `System Reserved` (549 MB, boot files) + `C:` (79.46 GB). **Koi kaali patti nahi**, yani naya volume banane ke liye unallocated space nahi.
- **CD-ROM 0**: Windows ISO, **`D:`** ke naam se. Is liye hamara naya drive **E:** hoga, D: nahi.

Practice ke liye khaali jagah chahiye. VM mein aasaan tareeqa hai **naya virtual disk add karna**.

## Step 2 — VMware mein 20 GB virtual disk add karein (host PC par)

1. VM ko **Shut down** karein (Start → Power → Shut down). VMware NVMe disk sirf VM band hone par add kar sakta hai.
2. VMware → **WinSRV-2019** select karein → **Edit virtual machine settings** → **Add…** → **Hard Disk** → Next.

   ![VM Settings: Hard Disk select, Add button](../screenshots/06-vm-settings-mistake-nat-adapter-2.png)

3. **Virtual disk type:** **NVMe (Recommended)** rehne dein → Next.

   ![Select a Disk Type: NVMe](../screenshots/07-add-hard-disk-nvme.png)

4. **Create a new virtual disk** → Next.

   ![Create a new virtual disk](../screenshots/08-create-new-virtual-disk.png)

5. **Maximum disk size:** `20` GB. "Allocate all disk space now" **untick** rehne dein (file sirf istemal ke saath barhti hai). **Split virtual disk into multiple files** chunein → Next.

   ![Disk size 20 GB, multiple files mein split](../screenshots/09-disk-size-20gb-split.png)

6. **Disk file:** diya hua naam rehne dein (`WinSRV-2019-0.vmdk`) → **Finish**.

   ![Disk file ka naam WinSRV-2019-0.vmdk](../screenshots/10-disk-file-name.png)

7. **OK** dabayein. **Aap ko yeh nazar aana chahiye:** Devices list mein **Hard Disk 2 (NVMe) 20 GB**.

   ![Hard Disk 2 (NVMe) 20 GB add ho gaya](../screenshots/11-vm-hard-disk-2-added.png)

> 🔧 **Asal ghalti: ek faaltu network adapter.**
>
> Upar wali do tasveeron mein Devices list dekhein: wahan **Network Adapter 2 = NAT** hai jo main ne **Add…** dabate hue ghalti se add kar diya. **NAT** wala doosra adapter VMware se address leta hai aur VM ko internet deta hai. Is se hamara saaf lab network (saare servers sirf **Host-only**, `192.168.0.x` par) kharab hota hai aur baad mein DHCP lab mein confusion ho sakti hai.
>
> **Hal:** VM Settings mein **Network Adapter 2** select karein → **Remove** → OK. Phir check karein ke Devices list mein sirf **ek** Network Adapter (**Host-only**) hai.
>
> **Sabaq:** VM Settings mein koi bhi tabdeeli ke baad, OK dabane se pehle poori Devices list ek baar parh lein.

## Step 3 — Naye disk ko GPT ke saath initialize karein

1. VM on karein aur **Disk Management** kholein.
2. Windows naya disk dekh kar khud **Initialize Disk** kholta hai. (Agar na khule: **Disk 1** par right-click → **Initialize Disk**.)
3. **Disk 1** tick ho, **GPT (GUID Partition Table)** chunein → OK.

![Initialize Disk: Disk 1, GPT](../screenshots/12-initialize-disk-gpt.png)

Is se pehle Disk 1 par **Unknown, Not Initialized** likha tha. Is ke baad:

![Disk 1: Basic, 19.98 GB, Online, Unallocated](../screenshots/13-disk1-unallocated-19-98gb.png)

**Aap ko yeh nazar aana chahiye:** **Disk 1, Basic, 19.98 GB, Online**, **kaali** patti ke saath (Unallocated).

**20 GB ki jagah 19.98 GB kyun?** GPT thori jagah apne liye rakhta hai: ek chhupa hua **Microsoft Reserved Partition (MSR, 16 MB)** jo Windows har GPT disk par banata hai, aur shuru mein GPT tables aur aakhir mein un ki backup copy. 20 GB = 20,480 MB; wizard baad mein maximum **20,462 MB** = 19.98 GB batata hai. Ghayab ~18 MB yahi reserved jagah hai. Koi ghalti nahi.

## Step 4 — New Simple Volume wizard se E: "Data" banayein

1. Disk 1 par **kaali Unallocated** jagah par right-click → **New Simple Volume…**

   ![Unallocated par right-click → New Simple Volume](../screenshots/14-new-simple-volume-menu.png)

   (Baaqi options, **Spanned / Striped / Mirrored / RAID-5**, ke liye **ek se zyada disk** chahiye aur yeh unhein "dynamic" disk bana dete hain. Yeh baad ki lab ke liye hain.)

2. Welcome page → **Next**.

   ![New Simple Volume Wizard welcome](../screenshots/15-wizard-welcome.png)

3. **Volume size:** **`10240`** MB likhein (= 10 GB, kyun ke 1 GB = 1024 MB). Page maximum (20462 MB) aur minimum (8 MB) dikhata hai → Next.

   ![Volume size 10240 MB](../screenshots/16-volume-size-10240mb.png)

4. **Assign the following drive letter: `E`** → Next.

   ![Drive letter E](../screenshots/17-drive-letter-e.png)

   Is page ke doosre do options:

   | Option | Kya karta hai | Kab use hota hai |
   | --- | --- | --- |
   | **Mount in the following empty NTFS folder** | Volume naye letter ki jagah ek **folder** (jaise `C:\Data`) ki shakal mein nazar aata hai. | Jab letters khatam ho jayein, ya kisi maujooda path ke andar extra jagah chahiye. |
   | **Do not assign a drive letter or drive path** | Volume maujood hai lekin **koi** letter ya folder nahi: File Explorer se chhupa hua. | System/recovery partitions, ya disk jise baad mein letter dena ho. |

5. **Format this volume:** File system **NTFS**, Allocation unit size **Default**, Volume label **`Data`**, **Perform a quick format** tick karein → Next.

   ![Format: NTFS, label Data, quick format](../screenshots/18-format-ntfs-label-data.png)

   *Quick format* sirf naya khaali file system likhta hai (seconds). Full format har sector bhi check karta hai (minutes ya ghante). Bilkul naye disk par quick theek hai.

6. Summary check karein → **Finish**.

   ![Wizard summary: Simple Volume, Disk 1, 10240 MB, E:, NTFS, Data](../screenshots/19-wizard-summary.png)

**Aap ko yeh nazar aana chahiye:** **Data (E:) 10.00 GB NTFS, Healthy (Primary Partition)** aur Disk 1 par **9.98 GB Unallocated** baaqi.

![Data (E:) ban gaya, 9.98 GB abhi unallocated](../screenshots/20-data-e-created.png)

## Step 5 — PowerShell se F: "Backup" banayein

Wahi kaam, ek command se. **PowerShell as Administrator** kholein aur chalayein (ek line):

```powershell
New-Partition -DiskNumber 1 -UseMaximumSize -DriveLetter F | Format-Volume -FileSystem NTFS -NewFileSystemLabel "Backup"
```

![Command likhna](../screenshots/21-powershell-new-partition.png)

| Hissa | Matlab |
| --- | --- |
| `New-Partition -DiskNumber 1` | **Disk 1** par partition banao |
| `-UseMaximumSize` | **Saari** baaqi unallocated jagah use karo |
| `-DriveLetter F` | Usay letter **F:** do |
| `\|` (pipe) | Naya partition agli command ko de do |
| `Format-Volume -FileSystem NTFS -NewFileSystemLabel "Backup"` | Usay **NTFS** aur label **Backup** ke saath format karo (quick format default hai) |

**Aap ko yeh nazar aana chahiye:** `DriveLetter F`, `FriendlyName Backup`, `FileSystemType NTFS`, `HealthStatus Healthy`, `Size 9.98 GB`.

![PowerShell nateeja: F, Backup, NTFS, Healthy, 9.98 GB](../screenshots/22-powershell-backup-f-result.png)

**Ek pop-up aa sakta hai:** *"You need to format the disk in drive F: before you can use it. Do you want to format it?"* **Cancel** dabayein.

![Pop-up: You need to format the disk in drive F: → Cancel](../screenshots/23-format-disk-popup-cancel.png)

**Yeh kyun aata hai?** `New-Partition` F: banata hai aur **pehle** letter de deta hai. Ek pal ke liye F: maujood hai lekin khaali (RAW) hai. Windows Explorer ek naya drive dekhta hai jis par file system nahi, aur format karne ka poochhta hai. Isi dauran `Format-Volume` yahi kaam kar raha hota hai. Jab tak aap pop-up dekhte hain, F: format ho chuka hota hai (Disk Management mein **Backup (F:) NTFS, Healthy**). **Format disk** dabane se doosri baar format hoga: khaali drive par nuqsan nahi, lekin files wali drive par khatarnak. **Cancel** sahi hai.

<details><summary>Tip: agli baar pop-up se bachein</summary>

Partition baghair letter ke banayein, format karein, phir letter dein:

```powershell
$p = New-Partition -DiskNumber 1 -UseMaximumSize
$p | Format-Volume -FileSystem NTFS -NewFileSystemLabel "Backup"
$p | Set-Partition -NewDriveLetter F
```
</details>

## Step 6 — Aakhri nateeja (Part A)

![Disk 1: Data (E:) 10 GB + Backup (F:) 9.98 GB](../screenshots/24-final-data-e-backup-f.png)

| Disk | Volume | Size | File system | Kis se banaya |
| --- | --- | --- | --- | --- |
| Disk 0 | System Reserved | 549 MB | NTFS | Windows setup |
| Disk 0 | C: | 79.46 GB | NTFS | Windows setup |
| Disk 1 (naya, GPT) | **E: Data** | 10.00 GB | NTFS | Disk Management wizard |
| Disk 1 (naya, GPT) | **F: Backup** | 9.98 GB | NTFS | PowerShell |
| CD-ROM 0 | D: | 4.01 GB | UDF | Windows ISO |

PowerShell mein bhi check karein:

```powershell
Get-Disk
Get-Partition -DiskNumber 1
Get-Volume
```

---

# Part B: Apne asli laptop par C: shrink kar ke naya drive banana ✅

Asli computer mein aksar **disk add nahi** kar sakte, lekin maujooda volume ko **shrink** kar ke jagah khaali kar sakte hain, phir us mein naya volume bana sakte hain.

## Mera laptop

| | |
| --- | --- |
| Model | **Microsoft Surface Laptop, 7th Edition** |
| Processor | Qualcomm **Snapdragon X** 12-core (X1E80100), **ARM64** |
| RAM | 16 GB |
| Storage | 954 GB SSD (ek hi disk: Disk 0) |
| Windows | **Windows 11 Home** |
| Firmware | **UEFI**, Secure Boot **On** (is liye disk **GPT** hai) |

## Mere laptop mein pehle kya tha

![Laptop Disk 0: EFI 260 MB, C: 951.60 GB BitLocker, Recovery 2 GB](../screenshots/25-laptop-disk0-before-shrink.png)

| Partition | Size | Note |
| --- | --- | --- |
| EFI System Partition | 260 MB | Boot files (FAT32). **Kabhi na chherein.** |
| **C: Local Disk** | 951.60 GB | NTFS, **BitLocker Encrypted**, **520.77 GB khaali** |
| Recovery Partition | 2 GB | Windows recovery tools. **Kabhi na chherein.** |
| Unallocated | koi nahi | |

**Plan:** C: ko **50 GB** (`51200` MB) shrink karna, phir khaali hui jagah mein naya simple volume banana.

## Shrink karna mehfooz kyun hai

- Shrink sirf C: ke **khaali hisse** se jagah leta hai. Aap ki files apni jagah rehti hain. C: par 520 GB khaali hai; hum sirf 50 GB le rahe hain.
- Isay **wapas** kiya ja sakta hai: naya volume delete karein, phir C: par right-click → **Extend Volume** se jagah wapas de dein.
- BitLocker on hone par bhi chalta hai. Windows sambhal leta hai.

## Kya ghalat ho sakta hai (aur kaise bachein)

| Khatra | Bachao |
| --- | --- |
| Shrink ke beech **bijli chali jana** | Charger lagayein. Laptop ko sleep na hone dein. |
| Agle boot par **BitLocker recovery prompt** (48 digit key maangta hai) | **Pehle BitLocker recovery key save karein** (neeche). Key ke saath aap hamesha drive khol sakte hain. |
| Kuch fail ho to personal files kho jana | Zaroori files ka **backup** lein (OneDrive, USB, ya doosra disk). |
| Shrink mana kare ya kam jagah de | Kuch system files (page file, hibernation file, restore points) hil nahi saktin. Apps band kar ke dobara koshish karein, ya kam shrink karein. |

## Hifazati checklist (shrink se PEHLE)

- [ ] **BitLocker recovery key save karein:** Start → **Manage BitLocker** likhein → **Back up your recovery key** → Microsoft account, USB par file, ya print. (Agar Microsoft account mein save hai to `https://account.microsoft.com/devices/recoverykey` par bhi dekh sakte hain.)
- [ ] Zaroori files ka **backup** lein.
- [ ] Charger **lagayein**.
- [ ] **Saari apps band karein**, **VMware** samet (us ki bari VM files masroof hoti hain).

## Steps (jo main ne kiya, 6 Dec 2026)

1. **Disk Management** kholein (`diskmgmt.msc`). **C:** par right-click → **Shrink Volume…**

   ![C: par right-click → Shrink Volume (photo)](../screenshots/26-laptop-rightclick-c-shrink-volume.jpg)

2. Windows check karta hai kitni jagah khaali kar sakta hai: **"Querying volume for available shrink space, please wait…"** (taqreeban ek minute laga).

   ![Querying Shrink Space](../screenshots/27-laptop-querying-shrink-space.png)

3. **Shrink C:** dialog:

   | Field | Value | Matlab |
   | --- | --- | --- |
   | Total size before shrink in MB | 974437 | Abhi C: (951.6 GB) |
   | Size of available shrink space in MB | 484907 | Windows zyada se zyada itna le sakta hai (na hilne wali files se pehle ruk jata hai) |
   | Enter the amount of space to shrink in MB | **51200** | Jo main ne likha: 50 × 1024 = 50 GB |
   | Total size after shrink in MB | 923237 | Baad mein C: (901.6 GB) |

   **Shrink** dabayein.

   ![Shrink C: dialog, 51200 MB](../screenshots/28-laptop-shrink-dialog-51200.png)

4. **Nateeja:** C: ab **901.60 GB** hai (abhi bhi BitLocker Encrypted, **470.71 GB khaali**), aur us ke baad **50.00 GB Unallocated** (kaali) jagah nazar aati hai.

   ![C: 901.60 GB aur 50.00 GB Unallocated](../screenshots/29-laptop-50gb-unallocated.png)

5. **50.00 GB Unallocated** par right-click → **New Simple Volume…** → welcome page par **Next**.

   ![Unallocated par right-click → New Simple Volume (photo)](../screenshots/30-laptop-new-simple-volume-menu.jpg)

   ![New Simple Volume Wizard welcome](../screenshots/31-laptop-wizard-welcome.png)

6. **Volume size:** maximum **51199 MB** hai, 51200 nahi. Main ne **51199** rehne diya → Next.

   ![Volume size 51199 MB](../screenshots/32-laptop-size-51199mb.png)

   **1 MB kam kyun?** Windows har partition ko **1 MB ki hadd** par shuru karta hai (partition alignment, is se disk tez chalti hai). Naye partition ko us hadd par lane mein 1 MB chala jata hai.

7. **Drive letter: D** → Next. Laptop par **D: khaali tha** kyun ke laptop mein **DVD drive nahi**. (VM mein D: DVD drive ke paas tha, is liye wahan naya drive E: bana.)

   ![Drive letter D](../screenshots/33-laptop-drive-letter-d.png)

8. **Format:** **NTFS**, Allocation unit size **Default**, Volume label **`Data`**, **Perform a quick format** tick → Next.

   ![Format: NTFS, Default, Data, quick format](../screenshots/34-laptop-format-ntfs-data.png)

9. Summary check karein (Simple Volume, Disk 0, 51199 MB, D:, NTFS, Data, quick format) → **Finish**.

   ![Wizard summary](../screenshots/35-laptop-wizard-summary.png)

10. **Aakhri nateeja:**

    ![Aakhir mein: C: 901.60 GB + Data (D:) 50.00 GB, dono BitLocker Encrypted](../screenshots/36-laptop-final-data-d-50gb.png)

| Partition | Pehle | Baad mein |
| --- | --- | --- |
| EFI System Partition | 260 MB | 260 MB (koi tabdeeli nahi) |
| **C:** Local Disk | 951.60 GB, 520.77 GB khaali | **901.60 GB**, 470.71 GB khaali |
| **D: Data** | — | **50.00 GB NTFS, BitLocker Encrypted, Healthy (Basic Data Partition)** |
| Recovery Partition | 2 GB | 2 GB (koi tabdeeli nahi) |

> **C: aur D: dono "BitLocker Encrypted" kyun likhe hain: Device encryption.** Windows 11 **Home** mein poori BitLocker app nahi hoti (woh Pro aur Server mein hai). Us ki jagah **Device encryption** hota hai, jo BitLocker ki aasaan, automatic shakal hai. Mere Surface jaise naye laptops par (jin mein TPM chip aur Secure Boot hai) Microsoft account se sign in karte hi yeh khud on ho jata hai, aur recovery key us account mein save kar deta hai. Is ne **C:** ko shuru se encrypt kiya hua tha aur naye **D:** ko bhi khud encrypt kar diya. Main ne kuch nahi kiya. Disk Management isay "BitLocker Encrypted" hi kehta hai. Check karein: **Settings → Privacy & security → Device encryption**.
>
> D: bhi encrypted hai, is liye **D: ki apni recovery key** hai. Dono keys save honi chahiye: `https://account.microsoft.com/devices/recoverykey` kholein aur dekhein ke C: aur D: dono ki key hai. Agar D: ki nahi, to admin terminal mein `manage-bde -protectors -get D:` chalayein aur 48-digit "Numerical Password" save karein.

---

## Verification checklist

| # | Check | Kahan | Expected |
| --- | --- | --- | --- |
| 1 | VM mein sirf ek network adapter | VM → Settings | Sirf **Network Adapter: Host-only**, koi Network Adapter 2 nahi |
| 2 | Naya disk VM mein | VM → Settings | **Hard Disk 2 (NVMe) 20 GB** |
| 3 | Disk 1 initialize hua | Disk Management | **Disk 1, Basic, Online**, 19.98 GB |
| 4 | Disk 1 GPT hai | `Get-Disk` | Disk 1 ke liye `Partition Style: GPT` |
| 5 | E: maujood | Disk Management / File Explorer | **Data (E:)** 10.00 GB NTFS Healthy |
| 6 | F: maujood | Disk Management / File Explorer | **Backup (F:)** 9.98 GB NTFS Healthy |
| 7 | Disk 1 par koi unallocated nahi bacha | Disk Management | Disk 1 par kaali patti nahi |
| 8 | (Part B) Laptop ka C: shrink hua | Laptop par Disk Management | **C: 901.60 GB** |
| 9 | (Part B) Laptop ka naya volume | Laptop par Disk Management | **Data (D:) 50.00 GB NTFS**, Healthy |
| 10 | (Part B) Dono recovery keys save | Manage BitLocker | **C:** aur **D:** dono ki keys ka backup |

## Troubleshooting

| Masla | Mumkina wajah aur hal |
| --- | --- |
| Naya disk Disk Management mein nazar nahi aata | Add karte waqt VM band nahi tha, ya OK nahi dabaya. VM Settings check karein, phir **Action → Rescan Disks**. |
| Disk par **Unknown, Not Initialized** | **Disk 1** (baayen taraf grey box) par right-click → **Initialize Disk** → GPT. |
| Disk **Offline** hai | Disk par right-click → **Online**. |
| "New Simple Volume" grey hai | Aap ne **kaali Unallocated** jagah ki jagah volume par right-click kiya, ya disk initialize nahi. |
| Letter **D:** nahi mil raha | **DVD drive** pehle se use kar rahi hai. E: lein, ya pehle DVD ka letter badlein. |
| PowerShell ke baad "You need to format the disk in drive F:" | Normal (Step 5 dekhein). **Cancel** dabayein. |
| `New-Partition`: "Not enough available capacity" | Us disk par unallocated jagah nahi bachi. `Get-Disk` / Disk Management se check karein. |
| VM mein achanak internet / doosra IP | Faaltu **NAT** network adapter add ho gaya. VM Settings mein **Network Adapter 2** remove karein. |
| **Shrink** umeed se bohat kam jagah deta hai | Na hilne wali files (page file, hibernation, restore points) C: ke aakhir ke qareeb hain. Kam shrink karein, ya apps band kar ke dobara koshish karein. |
| Shrink ke baad BitLocker recovery key maangta hai | Save ki hui 48 digit key likhein. Isi liye pehle save karte hain. |

## Apni samajh check karein

Yeh lab wale din ke quick-check sawal hain. Jawab kholne se pehle khud jawab dene ki koshish karein.

1. Naye drive ko D: ki jagah **E:** kyun mila?
2. Aap ne 20 GB disk add kiya, lekin Disk Management **19.98 GB** dikhata hai. Kyun?
3. Hum ne MBR ki jagah **GPT** kyun chuna?
4. **Partition** aur **volume** mein kya farq hai?
5. Main ne "You need to format the disk in drive F:" par **Cancel** kyun dabaya?
6. Kya **ReFS** data encrypt karta hai? Kaun karta hai?
7. Kya **full format** aur **low-level format** ek hi cheez hain?
8. Aap ko **6 GB** ki video file **FAT32** wali USB par copy karni hai. Kya hoga, aur hal kya hai?
9. Laptop par C: shrink karna mehfooz kyun hai, aur pehle kya karna zaroori hai?
10. VM mein **Network Adapter 2 (NAT)** mein kya ghalat tha?
11. Laptop par naye drive ko **D:** aur VM par **E:** kyun mila?
12. Main ne **51200** MB shrink kiya, lekin naya volume sirf **51199** MB ka ban saka. 1 MB kahan gaya?

<details><summary>Jawab</summary>

1. **D:** pehle se **DVD drive** (Windows ISO) use kar rahi thi. Windows agla khaali letter deta hai.
2. GPT taqreeban 18 MB apne liye rakhta hai: chhupa hua **Microsoft Reserved Partition (16 MB)** aur GPT tables aur un ki backup copy. 20,480 MB − 18 MB = 20,462 MB ≈ 19.98 GB.
3. GPT naya standard hai: 2 TB se bare disks, 128 tak partitions, table ki backup copy, aur UEFI boot ke liye zaroori. MBR sirf purane systems ke liye.
4. **Partition** disk ka nishaan laga hua hissa hai. **Volume** woh partition hai jis par **file system** (aur aam taur par letter) ho, taa ke files rakhi ja sakein.
5. `New-Partition` ne `Format-Volume` khatam hone se ek pal pehle F: ko letter de diya, is liye Explorer ne khaali (RAW) drive dekh kar poochha. Format PowerShell pehle hi kar chuka tha. **Format** dabane se bila wajah dobara format hota.
6. **Nahi.** ReFS **resilience** (data ko kharab hone se bachana) ke baare mein hai. Encryption **BitLocker** (poori drive) ya **EFS** (NTFS par files) karta hai.
7. **Nahi.** Full format naya file system likhta hai aur har sector mein ghalti check karta hai. Low-level format factory mein hota hai.
8. Copy **fail** hogi: FAT32 **4 GB** se bari file nahi rakh sakta. USB ka backup lein, phir usay **exFAT** ya **NTFS** mein format karein.
9. Shrink sirf **khaali** jagah leta hai (C: par 520 GB khaali, hum 50 GB le rahe hain), aur **Extend Volume** se wapas ho sakta hai. Pehle: **BitLocker recovery key save karein**, files ka backup, charger lagayein, apps band karein (VMware samet).
10. Woh **ghalti se** add hua tha. NAT adapter VM ko VMware se doosra IP aur internet deta hai, jo hamara Host-only lab network kharab karta hai. Main ne usay remove kar diya.
11. VM mein **D:** pehle se **DVD drive** (Windows ISO) ke paas tha, is liye agla khaali letter E: tha. Laptop mein **DVD drive nahi**, is liye D: khaali tha.
12. **Partition alignment:** Windows tezi ke liye har partition 1 MB ki hadd par shuru karta hai. Naye partition ko us hadd par lane mein 1 MB jata hai, is liye maximum 51199 MB tha.
</details>

## Safai (Cleanup)

- **Part A:** **E:** aur **F:** rakhein: agli labs (shared folders, NTFS permissions, backups) mein kaam aayenge. Wapas karne ke liye: har volume par right-click → **Delete Volume**, phir VM Settings mein **Hard Disk 2** remove karein.
- **Part B:** naya volume rakhein, ya wapas karein: naya volume delete karein → **C:** par right-click → **Extend Volume** → saari khaali jagah.

**Pichli:** [Lab 02: teen servers par Static IP](../../Lab-02-Static-IP-Three-Servers/Roman-Urdu/Lab-Static-IP-Three-Servers-ur.md)
