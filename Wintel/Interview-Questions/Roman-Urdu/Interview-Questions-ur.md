# Wintel Interview Questions (Vergank Panchal ke lectures se)

**Zabaan:** [English](../English/Interview-Questions.md) | Roman Urdu

Is file mein sirf woh sawal hain jin ke baare mein teacher ne khud kaha ke yeh interview mein poochhe jaate hain. Koi sawal apni taraf se nahi banaya gaya. Har jawab chhota rakha hai taake aap interview mein bol sakein.

Is file ko kaise use karein:
1. Pehle sawal parhein aur khud jawab dene ki koshish karein.
2. Phir jawab parhein.
3. Jahan ⚠️ ho, wahan teacher ke alfaaz official jawab se thore mukhtalif the. Official jawab yaad karein, lekin teacher ne kya kaha woh bhi jaan lein.

---

## Day 05: DNS (Domain Name System)

### 1. DNS ki full form kya hai?
**Jawab:** DNS ka matlab hai **Domain Name System**.

⚠️ Teacher ne "Domain Naming System" kaha. Official naam **Domain Name System** hai. Unhon ne yeh bhi kaha ke log kabhi "Domain Name Server" ya "Domain Name Services" bolte hain. Teacher ki tip: DNS explain karte waqt **System** bolein.

*Teacher ne kaha ke entry level par DNS ka "sab se pehla general sawal" yahi hota hai.*

### 2. Hosts file kahan hoti hai? (Default path kya hai?)
**Jawab:** `C:\Windows\System32\drivers\etc\hosts`

Hosts file purana tareeqa hai jis mein har computer par haath se computer ke naam aur IP address likhe jaate the. DNS ne iski jagah le li.

*Teacher: "Trust me, aap se yeh zaroor poochha jaata hai ke hosts file ka default path kahan hai." Unhon ne kaha isay notebook mein likh kar us ke gird box bana lein.*

### 3. SAM file kahan hoti hai? (Path kya hai?)
**Jawab:** `C:\Windows\System32\config\SAM`

SAM (Security Account Manager) woh file hai jis mein Windows local users aur un ke passwords (mehfooz, hashed shakal mein) rakhta hai.

*Teacher: "SAM file aur hosts file, in ke path aksar poochhe jaate hain." SAM file unhon ne Day 04 mein users banate waqt dikhayi thi.*

### 4. Top-Level Domain (TLD) kya hota hai?
**Jawab:** Top-Level Domain domain naam ka **aakhri hissa** hota hai, yani aakhri dot ke baad wala hissa. Misaal: `.com`, `.org`, `.net`, `.edu`, `.gov`. Mulkon wale jaise `.in`, `.us`, `.pk` bhi top-level domain hain.

Jab DNS shuru hua tha to **7** top-level domains the. Aaj bohat zyada hain (jaise `.ai`, `.xyz`, `.info`).

*Teacher: "Jab bhi aap DNS ka interview dete ho, wahan yeh poochha jaata hai: what is top-level domain? Agar aap ne khud nahi bataya to interviewer zaroor poochhega."*

### 5. Forward Lookup Zone aur Reverse Lookup Zone mein kya farq hai?
**Jawab:**
- **Forward lookup zone:** **naam ko IP address** mein badalta hai (naam → IP).
- **Reverse lookup zone:** **IP address ko naam** mein badalta hai (IP → naam). Is mein PTR (pointer) records hote hain.

**Teacher ki yaad rakhne wali trick:** DNS console dekhein. Forward zone mein **pehle naam** aata hai, phir IP. Reverse zone mein **pehle IP** aata hai, phir naam.

*Teacher ne bataya ke fresher hote hue woh khud interviews mein in dono ko mix kar dete the, is liye isay achhi tarah yaad karein.*

### 6. Kya aap ne kabhi kisi server ki DNS suffix entry ki hai? Yeh kyun karte hain?
**Jawab:** Ji haan. DNS suffix entry tab karte hain jab server **workgroup** mein hi rehta hai (domain join nahi hota) lekin hum chahte hain ke woh domain naam use kare, jaise `server02.asnetworkzone.com`.

**Steps:** This PC → Properties → Change settings → **Change** → **More...** → "Primary DNS suffix" mein domain naam likhein (jaise `asnetworkzone.com`) → OK → OK → server **restart** karein.

*Teacher: "Kai baar interviewer poochh leta hai: have you done any DNS suffix entry for any server? Ya kyun karte hain?"*

---

## Day 06: DHCP (Dynamic Host Configuration Protocol)

### 7. Windows Server 2025 mein DHCP ka version kya hai?
**Teacher ka jawab:** Windows Server 2008 se 2025 tak "DHCP version 6 (6.0)" hai. 2008 se pehle DHCP console mein sirf IPv4 hota tha. 2008 se IPv4 aur IPv6 dono support hote hain.

⚠️ **Behtar jawab yeh bolein:** "DHCP 6.0" naam ka koi product nahi hai. Windows Server 2008 aur us ke baad DHCP Server role **do protocols support karta hai: DHCPv4 (IPv4 ke liye) aur DHCPv6 (IPv6 ke liye)**. Isi liye DHCP console mein IPv4 aur IPv6 dono nazar aate hain.

*Teacher: "Bara common sawal hai, zyada tar freshers se poochha jaata hai. Ghabrana nahi."*

### 8. Scope kya hota hai?
**Jawab:** Scope **IP addresses ki ek range** hai jo DHCP server ek network ke computers ko de sakta hai, saath mein settings jaise subnet mask, gateway, DNS server aur lease time.

*Teacher ne kaha interview mein teeno ikatthe poochhe ja sakte hain: "Pehla, scope kya hota hai? Doosra, superscope kya hota hai? Teesra, multicast scope kya hota hai?"*

### 9. Superscope kya hota hai?
**Jawab:** Superscope **scopes ka collection (group)** hai. Jab aap ke paas ek se zyada IP ranges hon, to unhein ek group mein rakh dete hain. Is se manage karna aur pehchanna aasaan ho jaata hai.

Kaise banayein: **IPv4** par right-click → **New Superscope** → naam dein → **Ctrl** daba kar kam az kam do scopes select karein → Next → Finish.

*Extra (bolna achha hai):* asal technical faida tab hai jab **ek hi physical network par do ya zyada subnets chal rahe hon**, taake ek DHCP server dono ranges se IP de sake.

*Teacher: "Kai baar interviews mein poochha jaata hai: what is super scope?"*

### 10. Multicast scope kya hota hai?
**Jawab:** Multicast scope **Class D (multicast) IP addresses** deta hai, `224.0.0.0` se `239.255.255.255` tak. Yeh sirf tab use hota hai jab company mein aise devices ya applications hon jo **multicasting** karte hain (ek bhejne wala, bohat se lene wale ek saath). Companies mein bohat kam use hota hai.

---

## Class mein bataya gaya, lekin interview sawal nahi kaha gaya

Yeh lecture mein aaya aur kaam ka hai, lekin teacher ne isay interview sawal **nahi** kaha:

- **DHCP ports (Day 06):** DHCP **server** **UDP port 67** par kaam karta hai. **Client** (jo computer IP leta hai) **UDP port 68** par kaam karta hai.

---

## Sources (kya check kiya gaya)

| Day | File | Interview sawal mile |
|---|---|---|
| Day 04 (Users, groups, disks, NTFS) | upload ki hui transcript (Urdu script) | Koi nahi |
| Day 05 (DNS) | upload ki hui transcript (Urdu script) | Sawal 1 se 6 |
| Day 06 (DHCP) | `vergank-wintel-quizzes/Wintel/Day-06-.../Wintel-day-06.txt` | Sawal 7 se 10 |
| VM clone/copy | `Tools/01-VMs-Clone-Copy/transcript/` | Koi nahi |

Day 03 ki transcript project files mein nahi hai, is liye woh is mein shamil nahi. Jab aap naye din ki transcript upload karein, us ke sawal aakhri din ke neeche add kiye ja sakte hain.
