# Lab: DHCP on your VMware servers (one server, then 80/20 with two)

**Language:** English | [Roman Urdu](../Roman-Urdu/Lab-DHCP-Split-Scope-ur.md)

This lab repeats what we did in class on Day 06, then does the homework: two DHCP servers sharing one network with the **80/20 rule**, and a test where one server goes down. Take it slowly; every step says what you should see.

## What you will build

| VM | IP (static) | Role in this lab |
| --- | --- | --- |
| Windows Server 2019 | `192.168.0.101` | **DHCP Server 01** (gives 80% of the addresses) + our DNS server from Day 05 |
| Windows Server 2022 | `192.168.0.102` | **DHCP Server 02** (gives 20%) |
| Windows Server 2025 (or any Windows 10/11 VM) | changes to **automatic** for the test | **Client** |

**The address plan** (network `192.168.0.0/24`, mask `255.255.255.0`):

| Range | Used for |
| --- | --- |
| `192.168.0.1` | Gateway (router) |
| `192.168.0.2 – .120` | Fixed IPs: our servers (.101–.103) and room for future servers |
| `192.168.0.121 – .200` | Handed out by **Server 01** (80 addresses = 80%) |
| `192.168.0.201 – .220` | Handed out by **Server 02** (20 addresses = 20%) |
| `192.168.0.221 – .254` | Spare, not handed out |

Both servers get the **same scope** (`192.168.0.1 – 192.168.0.254`). **Exclusions** decide which part each one gives out, so they never hand out the same IP.

## Before you start (5 minutes)

1. **Take a snapshot** of each VM: VMware → right-click the VM → **Snapshot → Take Snapshot** → name it `before-DHCP`. If anything goes wrong you can go back.
2. On the client VM (Server 2025), run `ipconfig /all` and **write down** its IP, mask, gateway and DNS. You'll put them back at the end, because it's your stub DNS server from Day 05.
3. Make sure all three VMs use **Host-only** networking: VM → **Settings → Network Adapter → Host-only**.

## Step 1 — Turn off VMware's own DHCP (on your host PC)

VMware has its own little DHCP server on the Host-only network. If you leave it on, your client gets an address like `192.168.126.128` from VMware instead of from your Windows server (this happened in class).

1. VMware Workstation → **Edit → Virtual Network Editor**.
2. Click **Change Settings** (needs admin; click Yes).
3. Select **VMnet1** (Host-only).
4. **Untick** "Use local DHCP service to distribute IP address to VMs".
5. **Apply → OK**.

> Remember: VMnet0 = Bridged, VMnet1 = Host-only, VMnet8 = NAT.

## Step 2 — Install DHCP on Server 2019 (Server 01)

1. **Server Manager → Manage → Add Roles and Features**.
2. Next → **Role-based or feature-based installation** → Next → select this server → Next.
3. Tick **DHCP Server** → **Add Features** → Next, Next, Next → **Install**. No restart is needed.
4. When it finishes, click the **yellow flag** in Server Manager → **Complete DHCP configuration** → Next → **Commit** → Close. (This creates the DHCP Administrators and DHCP Users groups. In a workgroup there's nothing to authorize.)
5. Open the console: `Win + R` → **`dhcpmgmt.msc`**.

**You should see:** your server name with **IPv4** and **IPv6** under it.

<details><summary>Same thing in PowerShell (optional)</summary>

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
```
</details>

## Step 3 — Create the scope on Server 01

Right-click **IPv4 → New Scope** → Next.

| Wizard page | What to enter |
| --- | --- |
| Scope Name | Name: `ASNZ-Lab` · Description: today's date (in a company: the CTASK number) |
| IP Address Range | Start `192.168.0.1` · End `192.168.0.254` · Length `24` · Mask `255.255.255.0` |
| Add Exclusions | `192.168.0.1` – `192.168.0.120` → **Add**, then `192.168.0.201` – `192.168.0.254` → **Add** |
| Lease Duration | 0 days, **9** hours, 0 minutes |
| Configure DHCP Options | **Yes, I want to configure these options now** |
| Router (Default Gateway) | `192.168.0.1` → **Add** |
| Domain Name and DNS Servers | Parent domain `asnetworkzone.com` · IP address `192.168.0.101` → **Add** (if "Resolve" by name fails, just type the IP: we're in a workgroup) |
| WINS Servers | leave empty → Next |
| Activate Scope | **Yes, I want to activate this scope now** |

Click **Finish**.

**You should see:** `Scope [192.168.0.0] ASNZ-Lab` with no red arrow. Open **Address Pool**: it shows the range and your two exclusions.

<details><summary>Same thing in PowerShell (optional)</summary>

```powershell
Add-DhcpServerv4Scope -Name "ASNZ-Lab" -StartRange 192.168.0.1 -EndRange 192.168.0.254 -SubnetMask 255.255.255.0 -LeaseDuration 0.09:00:00 -State Active
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.1   -EndRange 192.168.0.120
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.201 -EndRange 192.168.0.254
Set-DhcpServerv4OptionValue -ScopeId 192.168.0.0 -Router 192.168.0.1 -DnsServer 192.168.0.101 -DnsDomain asnetworkzone.com -Force
```
</details>

## Step 4 — Test from the client

On the client VM (Server 2025):

1. `Win + R` → `ncpa.cpl` → right-click the adapter → **Properties** → **Internet Protocol Version 4** → **Obtain an IP address automatically** and **Obtain DNS server address automatically** → OK → Close.
2. Open **Command Prompt as administrator** and run:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

**You should see:**

- IPv4 Address `192.168.0.121` (the first free address after the exclusions)
- DHCP Enabled: **Yes**
- DHCP Server: **192.168.0.101**
- Default Gateway `192.168.0.1`, DNS Servers `192.168.0.101`
- Lease Obtained / Lease Expires 9 hours apart

On Server 01, click **Address Leases** (press F5): the client is listed with its IP and MAC address.

## Step 5 — Practice: reservation, filter, backup

**Reservation**

1. Address Leases → right-click the client → **Add to Reservation**. *Or* Reservations → **New Reservation**: name `Boss-PC`, IP `192.168.0.150`, MAC address (copy it from `ipconfig /all` "Physical Address"; dashes are fine), Supported types **Both** → Add.
2. On the client: `ipconfig /release` then `ipconfig /renew` → it now gets the reserved IP.

**Deny filter**

1. **Filters → Deny** → right-click → **Enable**.
2. Right-click Deny → **New Filter** → paste the client's MAC → Add.
3. On the client: `ipconfig /release` and `ipconfig /renew` → **it fails** (and may show a `169.254.x.x` address).
4. Delete the filter and disable Deny again, then renew: the client gets its IP back.

**Backup and restore**

1. Right-click the server name → **Backup** → keep `C:\Windows\System32\dhcp\backup` → OK.
2. Delete the reservation you made.
3. Right-click the server → **Restore** → same folder → OK → **Yes** (the DHCP service restarts).
4. Refresh: the reservation is back.

## Step 6 — Add Server 02 on Server 2022 (the 20%)

1. On Server 2022, install the DHCP role exactly as in **Step 2**.
2. Create the **same** scope as in **Step 3** (same name, range `192.168.0.1 – .254`, `/24`, 9 hours, same router and DNS), but use these **exclusions** instead:
   - `192.168.0.1` – `192.168.0.200`
   - `192.168.0.221` – `192.168.0.254`

   So Server 02 can only give out `192.168.0.201 – .220`.

<details><summary>PowerShell for Server 02 (optional)</summary>

```powershell
Install-WindowsFeature DHCP -IncludeManagementTools
Add-DhcpServerv4Scope -Name "ASNZ-Lab" -StartRange 192.168.0.1 -EndRange 192.168.0.254 -SubnetMask 255.255.255.0 -LeaseDuration 0.09:00:00 -State Active
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.1   -EndRange 192.168.0.200
Add-DhcpServerv4ExclusionRange -ScopeId 192.168.0.0 -StartRange 192.168.0.221 -EndRange 192.168.0.254
Set-DhcpServerv4OptionValue -ScopeId 192.168.0.0 -Router 192.168.0.1 -DnsServer 192.168.0.101 -DnsDomain asnetworkzone.com -Force
```
</details>

> **Good to know:** a reservation lives on **one** server. In a company, create the same reservation on **both** DHCP servers so the device still gets its fixed IP if one server is down.

## Step 7 — The real test: Server 01 goes down

1. First remove the reservation from Server 01 (so the client is a normal client again).
2. On **Server 2019** stop DHCP: open PowerShell as admin → `Stop-Service DHCPServer` (or shut the VM down).
3. On the **client**:

```cmd
ipconfig /release
ipconfig /renew
ipconfig /all
```

**You should see:** an address between `192.168.0.201` and `192.168.0.220`, and **DHCP Server: 192.168.0.102**. Server 02 took over. 🎉

4. Start Server 01 again: `Start-Service DHCPServer`.

**Think about it:** what would happen if 25 new laptops joined while Server 01 was down? Only 20 would get an address. That's why some companies choose 70/30 or 60/40, or use **DHCP Failover** (Windows Server 2012+) so both servers share the whole range.

## Verification checklist

| Check | Expected |
| --- | --- |
| Client `ipconfig /all`, both servers up | IP in `.121 – .200` (or `.201 – .220` if Server 02 answered first), DHCP Server = `.101` or `.102` |
| Server 01 stopped | IP in `.201 – .220`, DHCP Server = `192.168.0.102` |
| Address Leases on each server | Shows the client with its MAC and lease expiry |
| No VMware address | Never `192.168.126.x` (VMnet1 DHCP is off) |

## Troubleshooting

| Problem | Likely cause and fix |
| --- | --- |
| Client gets `192.168.126.x` | VMware's DHCP on VMnet1 is still on. Do **Step 1**, then disable/enable the client's adapter. |
| Client gets `169.254.x.x` | No DHCP server answered: scope not **activated** (red arrow), DHCP service stopped, a **Deny** filter on its MAC, or the VMs are on different networks (check all are **Host-only**). |
| Scope shows a red down-arrow | Right-click the scope → **Activate**. |
| "Resolve" can't find `asnetworkzone.com` in the DNS page | Normal in a workgroup. Type the DNS server's IP and click **Add**. |
| Client got an IP but no internet | Expected: Host-only has no internet, and `192.168.0.1` is only a pretend gateway in this lab. |
| `Set-DhcpServerv4OptionValue` complains about the DNS server | Add `-Force` (skips the check), or make sure the DNS service is running on `192.168.0.101`. |
| Restore says the service will stop | Normal. It stops and restarts DHCP. In a company, do it only with approval. |

## Cleanup

1. On the client, put back the **static** IP, mask, gateway and DNS you wrote down at the start.
2. Keep the DHCP role on both servers if you like (it's useful later), or **revert to the `before-DHCP` snapshot**.
3. If you'll use Bridged or NAT networks for other labs, you can turn VMnet1's DHCP back on. Our Windows DHCP only works on the network its servers are on.

---

[← Day 06 notes](Wintel-day-06-12-05-26.md)
