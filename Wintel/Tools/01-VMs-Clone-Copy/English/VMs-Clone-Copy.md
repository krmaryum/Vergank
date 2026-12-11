# VMs Clone / Copy: Keep Your Original VMs Safe

**Video:** https://youtu.be/k-ZUgzpushU

## Why this matters

You spent hours building Windows Server 2019, 2022 and 2025. If you practise a lab (DNS, DHCP, VPN...)
directly on them and something breaks, you have to build again. So the rule is:

> **Never do labs on the original VMs. Always work on a throwaway version.**

There are three ways to do this. Pick one.

| Method | Effort | Disk space | Best for |
|--------|--------|-----------|----------|
| 1. Copy the folder | Easy | Big (full copy) | Beginners, quick start |
| 2. Snapshots | Easy, once learned | Small to medium | Day to day labs (professional way) |
| 3. VMware Clone | Easy | Linked: small, Full: big | Running original and copy side by side |

---

## Before you start: keep each VM in its own folder

Each VM is not one file, it is **many files** (`.vmx`, `.vmdk`, `.nvram`, `.vmsd`...).
If you did not choose a folder when creating the VM, VMware put them in `Documents\Virtual Machines`.
Make one folder per server, e.g.:

```
D:\VMs\WS2019\
D:\VMs\WS2022\
D:\VMs\WS2025\
```

## Optional trick: hide everything except the `.vmx` file

The `.vmx` file is the one you double-click to open the VM. Hiding the rest keeps the folder clean,
so you (or anyone else) cannot click the wrong file by mistake. It does **not** add security, it is just tidiness.

1. Open File Explorer, click the **three dots (...)** > **Options** > **View** tab.
2. **Untick** "Hide extensions for known file types" > **OK**. Now you can see `.vmx`, `.vmdk`, etc.
3. Open the VM's folder. Press **Ctrl + A** (select all).
4. Hold **Ctrl** and click the `.vmx` file to **un-select** it.
5. Press **Alt + Enter** (Properties), tick **Hidden**, **OK**.

Now only the `.vmx` file is visible. While the VM is running, VMware creates some extra files
(e.g. `.lck` lock folders); that is normal.

---

## Method 1: Copy the folder (the "jugaad" way)

1. **Power off** the VM and **close VMware Workstation**.
2. Make a lab folder, e.g. `E:\Wintel Lab` (any drive is fine; you can name it after the lab, like `DNS-Lab`).
3. **Copy** (not cut!) the VM folders (WS2019, WS2022, WS2025) and **paste** them into the lab folder.
   Copying a folder also copies the hidden files, so nothing is lost.
4. Open the **copy's** `.vmx` file and power it on.
5. VMware may ask: **"Did you move it or copy it?"** Choose **"I Copied It"**.
   This gives the copy a new identity (new MAC address), so it does not clash with the original on the network.
6. Do your lab.
7. When the lab is finished, **delete the copy** (in VMware: right-click the VM > **Manage > Delete from Disk**, or delete the lab folder).
   **Never delete the original.**

Downside: each copy is a full copy, so it uses a lot of disk space and takes time to copy.

---

## Method 2: Snapshots (the professional way)

A **snapshot** is a "save point", like in a video game. You can always go back to it.

### Step A: Take the "Fresh Server" snapshot (only once)

Right after you finish building the server:

1. **VM** menu > **Snapshot** > **Take Snapshot...**
2. Name: `Fresh Server`, description: today's date (e.g. 28-11-2026).
3. Click **Take Snapshot**. It only takes a few seconds.

### Step B: Take a snapshot for each lab

1. **VM** > **Snapshot** > **Snapshot Manager**. You will see `Fresh Server`.
2. Click **Take Snapshot**, name it after the lab: `DNS`.
3. Close the manager and do your DNS lab.

### Step C: When the lab is done, go back to Fresh

> **Small but important correction:** in the clip it sounds like *deleting* the DNS snapshot wipes the DNS work.
> In VMware it actually works the other way:
>
> - **Delete snapshot** = "I don't need this save point any more". VMware **keeps** your current work and merges it in. Your DNS settings stay!
> - **Revert / Go To snapshot** = "take me back to that save point". This is what **throws away** the lab changes.
>
> So to get a clean server back, you **revert first**, then delete.

The correct order:

1. **VM** > **Snapshot** > **Snapshot Manager**.
2. Click **`Fresh Server`** > **Go To** (or **VM > Snapshot > Revert to Snapshot** if it is the latest one). Confirm.
   Now the server is exactly as it was when fresh. The DNS work is gone.
3. (Optional, to free disk space) Click the **`DNS`** snapshot > **Delete**.

Next day, doing DHCP? Do **not** take another Fresh snapshot. Just take a new snapshot named `DHCP`,
do the lab, go back to Fresh, delete `DHCP`. Same for `VPN` and every other lab.

Tip: if you **want to keep** a lab's result to look at later, just keep its snapshot instead of deleting it.

Remember: snapshots use some disk space, and they are **not a backup**. If the original VM files are damaged, snapshots go with them.
For a real backup, also keep a copy of the fresh VM folder (Method 1) on another drive.

---

## Method 3: VMware's built-in Clone

1. Power off the VM.
2. Right-click it > **Manage** > **Clone...** > Next.
3. Choose **The current state** (or a snapshot, e.g. `Fresh Server`).
4. Choose the type:
   - **Linked clone**: small and fast to make, but it **needs the original VM** to work. Do not delete or move the original.
   - **Full clone**: a complete independent copy, needs as much space as the original.
5. Give it a name and folder (e.g. `WS2019-DNS-Lab`) > **Finish**.
6. Delete the clone when done: right-click > **Manage** > **Delete from Disk**.

VMware gives the clone a new identity automatically, so original and clone can run at the same time.

---

## Quick check: test yourself

1. Why should you never practise on the original VM?
2. In Method 1, should you **copy** or **cut** the folder? What do you answer when VMware asks "moved or copied"?
3. You finished the DNS lab and want a clean server. Do you click **Delete** on the DNS snapshot, or **Go To** on Fresh Server?
4. What is the difference between a **linked** clone and a **full** clone?

<details><summary>Answers</summary>

1. If the lab breaks something, your original build is ruined and you must rebuild it.
2. Copy. "I Copied It".
3. **Go To** Fresh Server (revert). Deleting the DNS snapshot alone keeps the DNS changes.
4. Linked = small, depends on the original. Full = independent, takes full disk space.
</details>
