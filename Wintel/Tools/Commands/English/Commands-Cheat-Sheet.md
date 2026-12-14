# My Commands Cheat Sheet

Handy commands I learn in class, with simple explanations.

**How to add a new command:** find the right category below (or make a new `##` heading),
then copy the template and fill it in. Add the same entry to the Roman-Urdu file too.

```
### Short name of the command
- **Command:** `the command here`
- **What it does:** one line
- **Where to run it:** PowerShell / CMD / Git Bash, normal or "Run as administrator"
- **Explanation:** simple words, what each part means
- **Notes:** warnings, tips, alternatives
```

## Contents
- [Quick index (all commands)](#-quick-index-all-commands)
- [Licensing](#licensing)
- [Networking](#networking)
- [Disk](#disk)
- [Users and Groups](#users-and-groups)
- [System Info](#system-info)
- [Services](#services)
- [DNS Server](#dns-server)
- [DHCP Server](#dhcp-server)
- [Firewall](#firewall)
- [Quick Shortcuts (.msc and more)](#quick-shortcuts-msc-and-more)

---

## 🔎 Quick index (all commands)

Find the task, click its name to jump to the full explanation.

| Category | Task | Command | What it does |
| --- | --- | --- | --- |
| Licensing | [Show the Windows product key stored in the laptop's BIOS](#show-the-windows-product-key-stored-in-the-laptops-bios) | `OA3xOriginalProductKey` | Shows the original Windows product key that the laptop maker saved inside the… |
| Networking | [See your IP address (quick)](#see-your-ip-address-quick) | `ipconfig` | Shows the IPv4 address, subnet mask and default gateway of each network card. |
| Networking | [See full network details](#see-full-network-details) | `ipconfig /all` | Everything from `ipconfig` plus MAC address (Physical Address), DNS servers, DHCP… |
| Networking | [Get a new IP from DHCP](#get-a-new-ip-from-dhcp) | `ipconfig /release` | `/release` gives the IP back to the DHCP server, `/renew` asks for a new one. |
| Networking | [Clear the DNS cache](#clear-the-dns-cache) | `ipconfig /flushdns` | Forgets the names Windows has already looked up, so the next lookup asks the DNS… |
| Networking | [Check if another computer replies](#check-if-another-computer-replies) | `ping 192.168.0.102` | Sends 4 small test messages. "Reply from..." means the other computer is reachable. |
| Networking | [See the path to another computer](#see-the-path-to-another-computer) | `tracert 8.8.8.8` | Lists every router (hop) the traffic passes through on the way. |
| Networking | [Ask DNS for a name](#ask-dns-for-a-name) | `nslookup google.com` | Asks the DNS server "what is the IP of this name?" and shows which DNS server answered. |
| Networking | [See open connections and ports](#see-open-connections-and-ports) | `netstat -ano` | Lists connections and listening ports. `-a` all, `-n` numbers instead of names, `-o`… |
| Networking | [Test a port on another server](#test-a-port-on-another-server) | `Test-NetConnection` | Like ping, but also checks if a specific port is open. Look for `TcpTestSucceeded : True`. |
| Networking | [List IP addresses (PowerShell)](#list-ip-addresses-powershell) | `Get-NetIPAddress` | PowerShell way of `ipconfig`. `Get-NetIPConfiguration` also shows gateway and DNS. |
| Networking | [Open Network Connections window](#open-network-connections-window) | `ncpa.cpl` | Opens the adapter list directly, where you right-click > Properties > IPv4 to set a… |
| Disk | [Open Disk Management](#open-disk-management) | `diskmgmt.msc` | Opens the Disk Management window (Lab 03): new disks, partitions, drive letters. |
| Disk | [List disks](#list-disks) | `Get-Disk` | Shows each physical/virtual disk with number, size and partition style (GPT/MBR). |
| Disk | [List volumes and free space](#list-volumes-and-free-space) | `Get-Volume` | Shows each drive letter, label, file system (NTFS) and free space. |
| Disk | [Check a drive for errors](#check-a-drive-for-errors) | `chkdsk D:` | `chkdsk D:` only checks (read-only). `/f` also fixes errors. |
| Disk | [Disk tool in the command line](#disk-tool-in-the-command-line) | `diskpart` | Opens DiskPart, a text-based Disk Management. `list disk` and `list volume` are safe… |
| Users and Groups | [Open Local Users and Groups](#open-local-users-and-groups) | `lusrmgr.msc` | Opens the window from Lab 01 to create users and groups. |
| Users and Groups | [Who am I logged in as?](#who-am-i-logged-in-as) | `whoami` | Shows `COMPUTER\username`. `/groups` lists the groups you are in. |
| Users and Groups | [List users / see one user](#list-users--see-one-user) | `net user` | `net user` lists local users. With a name it shows details: active or not, last logon,… |
| Users and Groups | [Groups and adding a member](#groups-and-adding-a-member) | `net localgroup` | Lists groups, shows the members of one group, and adds a user to a group. |
| Users and Groups | [Users and groups in PowerShell](#users-and-groups-in-powershell) | `Get-LocalUser` | PowerShell versions of the commands above, with neat columns (Name, Enabled, Description). |
| System Info | [Computer name](#computer-name) | `hostname` | Prints the computer's name (e.g. WINSRVASNZ01). |
| System Info | [Full system details](#full-system-details) | `systeminfo` | Windows version, install date, last boot time, RAM, domain, hotfixes. |
| System Info | [Windows version (quick)](#windows-version-quick) | `winver` | Small window with the Windows edition and build number. |
| System Info | [Restart / shut down](#restart--shut-down) | `shutdown /r /t 0` | `/r` restart, `/s` shut down, `/t 0` means wait 0 seconds. |
| System Info | [Check and fix the time zone](#check-and-fix-the-time-zone) | `Get-TimeZone` | `Get-TimeZone` shows the zone, `Get-Date` shows the date and time, `Set-TimeZone`… |
| System Info | [Running programs](#running-programs) | `tasklist` | `tasklist` lists running programs with their PID. `taskkill` force-closes one by PID. |
| Services | [Open Services window](#open-services-window) | `services.msc` | List of all background services (DNS Server, DHCP Server...) with Start/Stop buttons. |
| Services | [Check, start, restart a service](#check-start-restart-a-service) | `Get-Service` | Shows whether a service is Running or Stopped, and restarts it. Last line lists only… |
| DNS Server | [Point the server's DNS to an IP](#point-the-servers-dns-to-an-ip) | `Set-DnsClientServerAddress` | Same as `ncpa.cpl` > IPv4 > Preferred DNS server. |
| DNS Server | [Install the DNS Server role / check it](#install-the-dns-server-role--check-it) | `Install-WindowsFeature` | Installs DNS (same as Add Roles and Features > DNS Server). `Get-WindowsFeature` shows… |
| DNS Server | [Create a primary zone (forward and reverse)](#create-a-primary-zone-forward-and-reverse) | `Add-DnsServerPrimaryZone` | First line = forward lookup zone (name → IP). Second line = reverse lookup zone (IP →… |
| DNS Server | [See the zone file (the phone book itself)](#see-the-zone-file-the-phone-book-itself) | `Get-ChildItem` | Lists the DNS folder, then shows the zone file as text (SOA, NS and the records). |
| DNS Server | [Add an A record (with PTR) / list records](#add-an-a-record-with-ptr--list-records) | `Add-DnsServerResourceRecordA` | Adds a name → IP record, and `-CreatePtr` also adds the IP → name record in the… |
| DNS Server | [Test DNS](#test-dns) | `nslookup WinSrvAsNZ02` | Name → IP and IP → name. The first lines of `nslookup` show **which DNS server** answered. |
| DHCP Server | [Install / remove the DHCP Server role](#install--remove-the-dhcp-server-role) | `Install-WindowsFeature` | Installs DHCP (same as Add Roles and Features), checks it (`[X]` = installed), removes it. |
| DHCP Server | [Finish setup (the yellow flag)](#finish-setup-the-yellow-flag) | `Add-DhcpServerSecurityGroup` | Creates the **DHCP Administrators** and **DHCP Users** groups, restarts the service,… |
| DHCP Server | [Create a scope with exclusions and options](#create-a-scope-with-exclusions-and-options) | `Add-DhcpServerv4Scope` | Same as the New Scope wizard: range, exclusions, lease, gateway (003), DNS (006),… |
| DHCP Server | [Check the scope, exclusions, options and leases](#check-the-scope-exclusions-options-and-leases) | `Get-DhcpServerv4Scope` | Shows the scope (State Active?), the excluded ranges, the options (3, 6, 15, 51) and… |
| Firewall | [Open firewall settings](#open-firewall-settings) | `wf.msc` | `wf.msc` opens Windows Defender Firewall with Advanced Security (inbound/outbound… |
| Firewall | [Allow ping without turning the firewall off](#allow-ping-without-turning-the-firewall-off) | `New-NetFirewallRule` | Creates the same "allow ping" rule you made by hand in Lab 02. |

---

## Before you start: CMD, PowerShell and "admin"

- **CMD**: press Win + R, type `cmd`, Enter. Old but simple.
- **PowerShell**: press Win + X > Terminal / Windows PowerShell. It can run almost all CMD commands too, plus the `Get-...` style ones.
- **Run as administrator**: right-click CMD/PowerShell > *Run as administrator*. Needed when a command *changes* something on the server. The window title then starts with "Administrator:".
- **Win + R**: the Run box. Type an `.msc`/`.cpl` name to open that tool directly.
- In the examples, change IPs and names (like `192.168.0.102`, `khalid`) to your own.

---

## Licensing

### Show the Windows product key stored in the laptop's BIOS
- **Command:**
  ```powershell
  powershell "(Get-WmiObject -Query 'SELECT * FROM SoftwareLicensingService').OA3xOriginalProductKey"
  ```
- **What it does:** Shows the original Windows product key that the laptop maker saved inside the BIOS/UEFI chip.
- **Where to run it:** CMD or PowerShell. Admin not needed.
- **Explanation:**
  - `SoftwareLicensingService` is the part of Windows that handles activation and licences.
  - `Get-WmiObject -Query 'SELECT * ...'` asks Windows for information about it (like asking a database).
  - `.OA3xOriginalProductKey` picks just one field: the key the manufacturer (OEM) stored in the BIOS.
  - The outer `powershell "..."` lets you run it from CMD too.
- **Notes:**
  - **Prints nothing** on a VM, a custom-built PC, or a PC that never came with Windows. That is normal, not an error.
  - **Keep the key private.** Do not post it in screenshots, GitHub or WhatsApp.
  - Newer alternative (works in PowerShell 7 too, where `Get-WmiObject` no longer exists):
    ```powershell
    (Get-CimInstance SoftwareLicensingService).OA3xOriginalProductKey
    ```

---

## Networking

### See your IP address (quick)
- **Command:**
  ```
  ipconfig
  ```
- **What it does:** Shows the IPv4 address, subnet mask and default gateway of each network card.
- **Where to run it:** CMD or PowerShell. Admin not needed.
- **Notes:** First command to run when "the network is not working".

### See full network details
- **Command:**
  ```
  ipconfig /all
  ```
- **What it does:** Everything from `ipconfig` plus MAC address (Physical Address), DNS servers, DHCP on/off and lease time.
- **Where to run it:** CMD or PowerShell. Admin not needed.
- **Notes:** Use it in the DHCP and DNS labs to check which DNS server and DHCP server the PC got.

### Get a new IP from DHCP
- **Command:**
  ```
  ipconfig /release
  ipconfig /renew
  ```
- **What it does:** `/release` gives the IP back to the DHCP server, `/renew` asks for a new one.
- **Where to run it:** CMD or PowerShell. Run as administrator is safest.
- **Notes:** Only works on a DHCP (automatic) adapter, not on a static IP. Over Remote Desktop, `/release` will disconnect you!

### Clear the DNS cache
- **Command:**
  ```
  ipconfig /flushdns
  ```
- **What it does:** Forgets the names Windows has already looked up, so the next lookup asks the DNS server again.
- **Where to run it:** CMD or PowerShell. Admin not needed.
- **Notes:** Use it after you change a DNS record in the DNS lab and the old answer still shows.

### Check if another computer replies
- **Command:**
  ```
  ping 192.168.0.102
  ```
- **What it does:** Sends 4 small test messages. "Reply from..." means the other computer is reachable.
- **Where to run it:** CMD or PowerShell. Admin not needed.
- **Notes:** "Request timed out" often means the other server's firewall blocks ping (remember Lab 02). Use `ping -t` to ping non-stop, stop with Ctrl + C.

### See the path to another computer
- **Command:**
  ```
  tracert 8.8.8.8
  ```
- **What it does:** Lists every router (hop) the traffic passes through on the way.
- **Where to run it:** CMD or PowerShell. Admin not needed.
- **Notes:** Helps find *where* the connection breaks.

### Ask DNS for a name
- **Command:**
  ```
  nslookup google.com
  nslookup server2022.wintel.local
  ```
- **What it does:** Asks the DNS server "what is the IP of this name?" and shows which DNS server answered.
- **Where to run it:** CMD or PowerShell. Admin not needed.
- **Notes:** Your main test in the DNS lab. PowerShell version: `Resolve-DnsName google.com`

### See open connections and ports
- **Command:**
  ```
  netstat -ano
  ```
- **What it does:** Lists connections and listening ports. `-a` all, `-n` numbers instead of names, `-o` the process ID (PID).
- **Where to run it:** CMD or PowerShell. Admin not needed.
- **Notes:** Find a port: `netstat -ano | findstr :3389` (3389 = Remote Desktop).

### Test a port on another server
- **Command:**
  ```
  Test-NetConnection 192.168.0.102 -Port 3389
  ```
- **What it does:** Like ping, but also checks if a specific port is open. Look for `TcpTestSucceeded : True`.
- **Where to run it:** PowerShell. Admin not needed.
- **Notes:** Short name: `tnc 192.168.0.102 -Port 3389`. Common ports: 53 DNS, 80 HTTP, 443 HTTPS, 445 file share, 3389 RDP.

### List IP addresses (PowerShell)
- **Command:**
  ```
  Get-NetIPAddress -AddressFamily IPv4
  Get-NetIPConfiguration
  ```
- **What it does:** PowerShell way of `ipconfig`. `Get-NetIPConfiguration` also shows gateway and DNS.
- **Where to run it:** PowerShell. Admin not needed.
- **Notes:** Network adapters list: `Get-NetAdapter`

### Open Network Connections window
- **Command:**
  ```
  ncpa.cpl
  ```
- **What it does:** Opens the adapter list directly, where you right-click > Properties > IPv4 to set a static IP.
- **Where to run it:** Win + R, CMD or PowerShell.
- **Notes:** Fastest way to reach the screen from Lab 02.

---

## Disk

### Open Disk Management
- **Command:**
  ```
  diskmgmt.msc
  ```
- **What it does:** Opens the Disk Management window (Lab 03): new disks, partitions, drive letters.
- **Where to run it:** Win + R, CMD or PowerShell. Needs admin (it asks).
- **Notes:** Shortcut: Win + X > Disk Management.

### List disks
- **Command:**
  ```
  Get-Disk
  ```
- **What it does:** Shows each physical/virtual disk with number, size and partition style (GPT/MBR).
- **Where to run it:** PowerShell as administrator.
- **Notes:** A brand-new disk shows `RAW` and `Offline` until you initialize it.

### List volumes and free space
- **Command:**
  ```
  Get-Volume
  ```
- **What it does:** Shows each drive letter, label, file system (NTFS) and free space.
- **Where to run it:** PowerShell. Admin not needed.
- **Notes:** Partitions of disk 1: `Get-Partition -DiskNumber 1`

### Check a drive for errors
- **Command:**
  ```
  chkdsk D:
  chkdsk D: /f
  ```
- **What it does:** `chkdsk D:` only checks (read-only). `/f` also fixes errors.
- **Where to run it:** CMD or PowerShell as administrator.
- **Notes:** `/f` on C: cannot run while Windows is using it, so it asks to run at the next restart. Can take a long time on big disks.

### Disk tool in the command line
- **Command:**
  ```
  diskpart
  list disk
  list volume
  exit
  ```
- **What it does:** Opens DiskPart, a text-based Disk Management. `list disk` and `list volume` are safe (only show).
- **Where to run it:** CMD as administrator.
- **Notes:** **Careful:** commands like `clean` or `delete` erase data with no undo. In class, only use the `list` commands unless the lab says otherwise.

---

## Users and Groups

### Open Local Users and Groups
- **Command:**
  ```
  lusrmgr.msc
  ```
- **What it does:** Opens the window from Lab 01 to create users and groups.
- **Where to run it:** Win + R. Needs admin.
- **Notes:** On a Domain Controller this does not work; there you use `dsa.msc` (Active Directory Users and Computers).

### Who am I logged in as?
- **Command:**
  ```
  whoami
  whoami /groups
  ```
- **What it does:** Shows `COMPUTER\username`. `/groups` lists the groups you are in.
- **Where to run it:** CMD or PowerShell. Admin not needed.
- **Notes:** Quick way to check if you are really the Administrator.

### List users / see one user
- **Command:**
  ```
  net user
  net user khalid
  ```
- **What it does:** `net user` lists local users. With a name it shows details: active or not, last logon, groups.
- **Where to run it:** CMD or PowerShell. Admin not needed to read.
- **Notes:** Create a user (admin): `net user ali /add *` (the `*` asks for the password, so it isn't shown on screen).

### Groups and adding a member
- **Command:**
  ```
  net localgroup
  net localgroup Administrators
  net localgroup "Network Team" ali /add
  ```
- **What it does:** Lists groups, shows the members of one group, and adds a user to a group.
- **Where to run it:** CMD or PowerShell. Admin needed to add.
- **Notes:** Put quotes around group names with spaces.

### Users and groups in PowerShell
- **Command:**
  ```
  Get-LocalUser
  Get-LocalGroup
  Get-LocalGroupMember Administrators
  ```
- **What it does:** PowerShell versions of the commands above, with neat columns (Name, Enabled, Description).
- **Where to run it:** PowerShell. Admin not needed to read.

---

## System Info

### Computer name
- **Command:**
  ```
  hostname
  ```
- **What it does:** Prints the computer's name (e.g. WINSRVASNZ01).
- **Where to run it:** CMD or PowerShell. Admin not needed.
- **Notes:** Rename (admin, then restart): `Rename-Computer -NewName SRV2022 -Restart`

### Full system details
- **Command:**
  ```
  systeminfo
  ```
- **What it does:** Windows version, install date, last boot time, RAM, domain, hotfixes.
- **Where to run it:** CMD or PowerShell. Admin not needed.
- **Notes:** Only the OS lines: `systeminfo | findstr /B /C:"OS"`

### Windows version (quick)
- **Command:**
  ```
  winver
  ```
- **What it does:** Small window with the Windows edition and build number.
- **Where to run it:** Win + R.

### Restart / shut down
- **Command:**
  ```
  shutdown /r /t 0
  shutdown /s /t 0
  ```
- **What it does:** `/r` restart, `/s` shut down, `/t 0` means wait 0 seconds.
- **Where to run it:** CMD or PowerShell.
- **Notes:** PowerShell: `Restart-Computer` / `Stop-Computer`. If someone else is still logged in, add `-Force` (`Stop-Computer -Force`). Run it **inside the VM**: it is a clean Windows shutdown, safer than VMware's *Power Off* (that is like pulling the plug).

### Check and fix the time zone
- **Command:**
  ```
  Get-TimeZone
  Get-Date
  Set-TimeZone -Id "Central Standard Time"
  ```
- **What it does:** `Get-TimeZone` shows the zone, `Get-Date` shows the date and time, `Set-TimeZone` changes the zone.
- **Where to run it:** PowerShell. `Set-TimeZone` needs **admin**.
- **Explanation:** `-Id` is the Windows name of the zone. Central = `(UTC-06:00) Central Time (US & Canada)`. List all names: `Get-TimeZone -ListAvailable`.
- **Notes:** GUI: `timedate.cpl` → Change time zone. All servers must show the same time: leases, logs and later **Active Directory** depend on it (AD logins fail if clocks differ by more than 5 minutes). I found 2025 was 2 hours behind because its lease times didn't match 2022 (Lab 06).

### Running programs
- **Command:**
  ```
  tasklist
  taskkill /PID 1234 /F
  ```
- **What it does:** `tasklist` lists running programs with their PID. `taskkill` force-closes one by PID.
- **Where to run it:** CMD or PowerShell. Admin may be needed to kill.
- **Notes:** PowerShell: `Get-Process`. Match the PID from `netstat -ano` to see which program uses a port.

---

## Services

### Open Services window
- **Command:**
  ```
  services.msc
  ```
- **What it does:** List of all background services (DNS Server, DHCP Server...) with Start/Stop buttons.
- **Where to run it:** Win + R.

### Check, start, restart a service
- **Command:**
  ```
  Get-Service DNS
  Restart-Service DNS
  Get-Service | Where-Object Status -eq Running
  ```
- **What it does:** Shows whether a service is Running or Stopped, and restarts it. Last line lists only running services.
- **Where to run it:** PowerShell as administrator (to start/stop).
- **Notes:** Service names: `DNS` (DNS Server), `DHCPServer` (DHCP Server). CMD version: `sc query DNS`, `net stop DNS`, `net start DNS`.

---

## DNS Server

Commands from Lab 07 (DNS). Run them on the DNS server in **PowerShell as administrator**.

### Point the server's DNS to an IP
- **Command:**
  ```
  Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.0.101
  ```
- **What it does:** Same as `ncpa.cpl` > IPv4 > Preferred DNS server.
- **Where to run it:** PowerShell (admin).
- **Explanation:** `-InterfaceAlias` = the network card's name (see it with `Get-NetAdapter`). Give two IPs for preferred + alternate: `-ServerAddresses 192.168.0.102,192.168.0.101`.
- **Notes:** Check with `ipconfig /all` (look at *DNS Servers*).

### Install the DNS Server role / check it
- **Command:**
  ```
  Install-WindowsFeature DNS -IncludeManagementTools
  Get-WindowsFeature DNS
  ```
- **What it does:** Installs DNS (same as Add Roles and Features > DNS Server). `Get-WindowsFeature` shows if it is installed.
- **Where to run it:** PowerShell (admin).
- **Explanation:** `-IncludeManagementTools` adds the DNS Manager console (`dnsmgmt.msc`). In the result, `[X]` = installed, `[ ]` = not installed.
- **Notes:** Remove it with `Uninstall-WindowsFeature DNS -IncludeManagementTools`.

### Create a primary zone (forward and reverse)
- **Command:**
  ```
  Add-DnsServerPrimaryZone -Name "asnetworkzone.com" -ZoneFile "asnetworkzone.com.dns" -DynamicUpdate NonsecureAndSecure
  Add-DnsServerPrimaryZone -NetworkId "192.168.0.0/24" -ZoneFile "0.168.192.in-addr.arpa.dns" -DynamicUpdate NonsecureAndSecure
  ```
- **What it does:** First line = forward lookup zone (name → IP). Second line = reverse lookup zone (IP → name).
- **Where to run it:** PowerShell (admin), on the primary DNS server.
- **Explanation:** `-DynamicUpdate NonsecureAndSecure` = the middle option in the wizard (the teacher's choice).
- **Notes:** List all zones: `Get-DnsServerZone`.

### See the zone file (the phone book itself)
- **Command:**
  ```
  Get-ChildItem C:\Windows\System32\dns
  Get-Content C:\Windows\System32\dns\asnetworkzone.com.dns
  ```
- **What it does:** Lists the DNS folder, then shows the zone file as text (SOA, NS and the records).
- **Where to run it:** PowerShell (admin).
- **Notes:** Copy the `.dns` file somewhere safe = a backup of the zone.

### Add an A record (with PTR) / list records
- **Command:**
  ```
  Add-DnsServerResourceRecordA -ZoneName "asnetworkzone.com" -Name "WinSrvAsNZ02" -IPv4Address 192.168.0.102 -CreatePtr
  Get-DnsServerResourceRecord -ZoneName "asnetworkzone.com"
  ```
- **What it does:** Adds a name → IP record, and `-CreatePtr` also adds the IP → name record in the reverse zone.
- **Where to run it:** PowerShell (admin), on the primary.
- **Notes:** The reverse zone must exist first, or the PTR part fails.

### Test DNS
- **Command:**
  ```
  nslookup WinSrvAsNZ02
  nslookup 192.168.0.103
  Resolve-DnsName WinSrvAsNZ02
  ```
- **What it does:** Name → IP and IP → name. The first lines of `nslookup` show **which DNS server** answered.
- **Where to run it:** CMD or PowerShell.
- **Notes:** Ask one server directly: `nslookup WinSrvAsNZ01 192.168.0.102`. Full study note: Lab 07, Step 5.

---

## DHCP Server

Commands from Lab 06 (DHCP on 2025). Run them on the DHCP server in **PowerShell as administrator**.

### Install / remove the DHCP Server role
- **Command:**
  ```
  Install-WindowsFeature DHCP -IncludeManagementTools
  Get-WindowsFeature DHCP*
  Uninstall-WindowsFeature DHCP -IncludeManagementTools -Restart
  ```
- **What it does:** Installs DHCP (same as Add Roles and Features), checks it (`[X]` = installed), removes it.
- **Where to run it:** PowerShell (admin).
- **Notes:** `-IncludeManagementTools` adds the DHCP console (`dhcpmgmt.msc`).

### Finish setup (the yellow flag)
- **Command:**
  ```
  Add-DhcpServerSecurityGroup
  Restart-Service DHCPServer
  Get-Service DHCPServer
  ```
- **What it does:** Creates the **DHCP Administrators** and **DHCP Users** groups, restarts the service, checks it's **Running**.
- **Where to run it:** PowerShell (admin).
- **Notes:** Same as Server Manager flag → Complete DHCP configuration → Commit. In a domain you'd also **authorize** the server in AD; not needed in a workgroup.

### Create a scope with exclusions and options
- **Command:**
  ```
  Add-DhcpServerv4Scope -Name "ASNetworkZone Lab" -StartRange 192.168.0.1 -EndRange 192.168.0.254 -SubnetMask 255.255.255.0 -LeaseDuration 0.09:00:00 -State Active
  Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.1 -EndRange 192.168.0.20
  Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.101 -EndRange 192.168.0.103
  Set-DhcpServerv4OptionValue -ScopeId 192.168.0.0 -Router 192.168.0.1 -DnsServer 192.168.0.101,192.168.0.102 -DnsDomain asnetworkzone.com
  ```
- **What it does:** Same as the New Scope wizard: range, exclusions, lease, gateway (003), DNS (006), domain (015).
- **Where to run it:** PowerShell (admin), on the DHCP server.
- **Explanation:** `0.09:00:00` = 0 days, 9 hours. `-ScopeId` = the network address (`192.168.0.0`).
- **Notes:** Don't run it if the scope already exists (error). Delete a scope: `Remove-DhcpServerv4Scope -ScopeId 192.168.0.0 -Force`.

### Check the scope, exclusions, options and leases
- **Command:**
  ```
  Get-DhcpServerv4Scope
  Get-DhcpServerv4ExclusionRange
  Get-DhcpServerv4OptionValue -ScopeId 192.168.0.0
  Get-DhcpServerv4Lease -ScopeId 192.168.0.0
  ```
- **What it does:** Shows the scope (State Active?), the excluded ranges, the options (3, 6, 15, 51) and which PCs borrowed which IP.
- **Where to run it:** PowerShell (admin).
- **Notes:** Option **51** = lease in seconds (9 h = 32400). On the client, `ipconfig /all` shows **DHCP Server** and **Lease Obtained / Expires**.

---

## Firewall

### Open firewall settings
- **Command:**
  ```
  wf.msc
  firewall.cpl
  ```
- **What it does:** `wf.msc` opens Windows Defender Firewall with Advanced Security (inbound/outbound rules). `firewall.cpl` opens the simple on/off page.
- **Where to run it:** Win + R. Admin needed for changes.

### Allow ping without turning the firewall off
- **Command:**
  ```
  New-NetFirewallRule -DisplayName "Allow ICMPv4 Ping" -Protocol ICMPv4 -IcmpType 8 -Direction Inbound -Action Allow
  ```
- **What it does:** Creates the same "allow ping" rule you made by hand in Lab 02.
- **Where to run it:** PowerShell as administrator.
- **Notes:** Never turn the firewall fully off on a server (Lab 02 lesson). Check status: `Get-NetFirewallProfile | Select Name, Enabled`

---

## Quick Shortcuts (.msc and more)

Type these in **Win + R** (or CMD/PowerShell) to open a tool directly.

| Type this | Opens |
|---|---|
| `servermanager` | Server Manager |
| `compmgmt.msc` | Computer Management (disks, users, services in one place) |
| `diskmgmt.msc` | Disk Management |
| `lusrmgr.msc` | Local Users and Groups |
| `services.msc` | Services |
| `eventvwr.msc` | Event Viewer (error logs) |
| `dnsmgmt.msc` | DNS Manager (after DNS role is installed) |
| `dhcpmgmt.msc` | DHCP Manager (after DHCP role is installed) |
| `dsa.msc` | Active Directory Users and Computers (on a DC) |
| `ncpa.cpl` | Network Connections |
| `wf.msc` | Firewall with Advanced Security |
| `sysdm.cpl` | System Properties (computer name, domain, Remote Desktop) |
| `taskmgr` | Task Manager |
| `control` | Control Panel |
| `mstsc` | Remote Desktop Connection |
| `sconfig` | Server Configuration menu (Windows Server, in CMD/PowerShell) |
