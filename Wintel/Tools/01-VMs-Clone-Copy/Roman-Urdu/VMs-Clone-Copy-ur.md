# VMs Clone / Copy: Apni Original VMs Ko Mehfooz Rakhein

**Video:** https://youtu.be/k-ZUgzpushU

## Yeh kyun zaroori hai

Aap ne ghanton laga kar Windows Server 2019, 2022 aur 2025 banaye hain. Agar aap lab (DNS, DHCP, VPN...)
seedha unhi par karein aur kuch kharab ho jaye, to dobara banana parega. Is liye rule yeh hai:

> **Original VMs par kabhi lab na karein. Hamesha ek "disposable" (phenk dene wali) copy par kaam karein.**

Iske teen tareeqe hain. Koi ek chun lein.

| Tareeqa | Mehnat | Disk space | Kis ke liye behtar |
|--------|--------|-----------|----------|
| 1. Folder copy | Aasaan | Zyada (poori copy) | Beginners, jaldi shuru |
| 2. Snapshots | Seekhne ke baad aasaan | Kam se darmiyana | Rozana labs (professional tareeqa) |
| 3. VMware Clone | Aasaan | Linked: kam, Full: zyada | Original aur copy ek saath chalana |

---

## Shuru karne se pehle: har VM apne folder mein

Har VM ek file nahi, **bohat si files** hoti hai (`.vmx`, `.vmdk`, `.nvram`, `.vmsd`...).
Agar VM banate waqt folder nahi chuna tha, to VMware ne `Documents\Virtual Machines` mein rakh di hongi.
Har server ka alag folder banayein, maslan:

```
D:\VMs\WS2019\
D:\VMs\WS2022\
D:\VMs\WS2025\
```

## Optional trick: `.vmx` ke ilawa sab files hide kar dein

`.vmx` woh file hai jis par double-click karke VM khulti hai. Baqi files hide karne se folder saaf rehta hai,
aur aap (ya koi aur) ghalat file par click nahi karta. Yeh **security nahi** hai, sirf safai aur ghalti se bachao hai.

1. File Explorer kholein, **teen dots (...)** > **Options** > **View** tab.
2. "Hide extensions for known file types" ko **untick** karein > **OK**. Ab `.vmx`, `.vmdk` waghera nazar aayengi.
3. VM ka folder kholein. **Ctrl + A** dabayein (sab select).
4. **Ctrl** daba kar `.vmx` file par click karein taake woh **un-select** ho jaye.
5. **Alt + Enter** (Properties), **Hidden** tick karein, **OK**.

Ab sirf `.vmx` file nazar aayegi. Jab VM chal rahi hoti hai to VMware kuch extra files banata hai
(jaise `.lck` lock folders); yeh normal hai.

---

## Tareeqa 1: Folder copy karna ("jugaad" tareeqa)

1. VM ko **Power off** karein aur **VMware Workstation band** kar dein.
2. Ek lab folder banayein, maslan `E:\Wintel Lab` (koi bhi drive chalegi; lab ke naam par bhi rakh sakte hain, jaise `DNS-Lab`).
3. VM folders (WS2019, WS2022, WS2025) ko **Copy** karein (Cut nahi!) aur lab folder mein **Paste** karein.
   Folder copy karne se hidden files bhi saath copy hoti hain, kuch miss nahi hota.
4. **Copy** wali `.vmx` file kholein aur power on karein.
5. VMware pooch sakta hai: **"Did you move it or copy it?"** Jawab: **"I Copied It"**.
   Is se copy ko nayi pehchan (naya MAC address) milti hai, taake network par original se takraav na ho.
6. Apni lab karein.
7. Lab khatam hone par **copy delete karein** (VMware mein: VM par right-click > **Manage > Delete from Disk**, ya lab folder delete kar dein).
   **Original kabhi delete na karein.**

Nuqsaan: har copy poori copy hoti hai, is liye disk space zyada leti hai aur copy hone mein waqt lagta hai.

---

## Tareeqa 2: Snapshots (professional tareeqa)

**Snapshot** ek "save point" hai, bilkul video game ki tarah. Aap kabhi bhi us par wapas ja sakte hain.

### Step A: "Fresh Server" snapshot lein (sirf ek dafa)

Server banane ke foran baad:

1. **VM** menu > **Snapshot** > **Take Snapshot...**
2. Naam: `Fresh Server`, description: aaj ki date (maslan 28-11-2026).
3. **Take Snapshot** par click. Sirf chand seconds lagte hain.

### Step B: Har lab ke liye snapshot lein

1. **VM** > **Snapshot** > **Snapshot Manager**. Wahan `Fresh Server` nazar aayega.
2. **Take Snapshot** par click, lab ka naam dein: `DNS`.
3. Manager band karein aur DNS lab karein.

### Step C: Lab khatam ho to Fresh par wapas jayein

> **Chhoti si magar zaroori tasheeh (correction):** clip mein lagta hai ke DNS snapshot *delete* karne se DNS ka kaam mit jata hai.
> VMware mein asal mein ulta hota hai:
>
> - **Delete snapshot** = "mujhe yeh save point ab nahi chahiye". VMware aap ka **mojooda kaam rakh leta hai** aur merge kar deta hai. DNS settings baqi rehti hain!
> - **Revert / Go To snapshot** = "mujhe us save point par wapas le chalo". Yehi lab ki changes **khatam** karta hai.
>
> Is liye saaf server wapas chahiye to **pehle revert**, phir delete.

Sahi tarteeb:

1. **VM** > **Snapshot** > **Snapshot Manager**.
2. **`Fresh Server`** par click > **Go To** (ya agar woh aakhri snapshot hai to **VM > Snapshot > Revert to Snapshot**). Confirm karein.
   Ab server bilkul fresh wali halat mein hai. DNS ka kaam khatam.
3. (Optional, disk space bachane ke liye) **`DNS`** snapshot par click > **Delete**.

Agle din DHCP? Dobara Fresh snapshot **na** lein. Bas naya snapshot `DHCP` naam se lein,
lab karein, Fresh par wapas jayein, `DHCP` delete karein. `VPN` aur har lab ke liye yehi.

Tip: agar kisi lab ka result baad mein dekhne ke liye **rakhna** ho, to us ka snapshot delete na karein.

Yaad rakhein: snapshots kuch disk space lete hain, aur yeh **backup nahi** hain. Agar original VM files kharab ho jayein to snapshots bhi saath jate hain.
Asli backup ke liye fresh VM folder ki ek copy (Tareeqa 1) doosri drive par bhi rakhein.

---

## Tareeqa 3: VMware ka built-in Clone

1. VM power off karein.
2. Right-click > **Manage** > **Clone...** > Next.
3. **The current state** chunein (ya koi snapshot, jaise `Fresh Server`).
4. Type chunein:
   - **Linked clone**: chhota aur jaldi banta hai, magar **original VM ke baghair nahi chalta**. Original ko delete ya move na karein.
   - **Full clone**: poori alag copy, original jitni space leti hai.
5. Naam aur folder dein (maslan `WS2019-DNS-Lab`) > **Finish**.
6. Kaam khatam ho to clone delete karein: right-click > **Manage** > **Delete from Disk**.

VMware clone ko khud nayi pehchan deta hai, is liye original aur clone ek saath chal sakte hain.

---

## Quick check: khud ko test karein

1. Original VM par practice kyun nahi karni chahiye?
2. Tareeqa 1 mein folder **copy** karna hai ya **cut**? VMware "moved or copied" pooche to kya jawab dena hai?
3. DNS lab khatam, saaf server chahiye. DNS snapshot par **Delete** karenge ya Fresh Server par **Go To**?
4. **Linked** aur **full** clone mein kya farq hai?

<details><summary>Jawabat</summary>

1. Agar lab mein kuch toot jaye to original build kharab ho jata hai aur dobara banana parta hai.
2. Copy. "I Copied It".
3. Fresh Server par **Go To** (revert). Sirf DNS snapshot delete karne se DNS changes baqi rehti hain.
4. Linked = chhota, original par depend karta hai. Full = alag, poori disk space leta hai.
</details>
