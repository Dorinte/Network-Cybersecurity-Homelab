# Cybersecurity & Networking Homelab

This homelab runs virtualized inside Oracle VirtualBox on a Windows 10 host machine (16 GB RAM). I built it to get practical experience with network segmentation, firewall rule design, Windows Active Directory, Snort IDS/IPS, and Splunk log ingestion without needing paid software or physical gear.

## Roadmap

- [x] **Phase 1:** VirtualBox networking, pfSense CE setup, subnetting, and firewall rules
- [x] **Phase 2:** Ubuntu Server DMZ (OpenSSH and DVWA), Windows Server AD Domain Controller, Windows 10 client with Sysmon
- [ ] **Phase 3:** Snort IDS/IPS tuning, custom `local.rules`, and Splunk log ingestion and alerting
- [ ] **Phase 4:** Controlled attack testing (Kali Linux and Atomic Red Team) and incident write-ups

---

## Phase 1: Core Network and Firewall Segmentation

In Phase 1, I set up pfSense CE to handle routing and firewall filtering across three isolated internal subnets. Once the rules were in place, I used an Ubuntu Server test VM to confirm that traffic between the networks was segmented properly.

### Hardware and Virtualization Setup

| Component | Configuration |
| :--- | :--- |
| **Hypervisor** | Oracle VirtualBox 7.2.22 (Windows 10 Host, 16 GB RAM) |
| **Router / Firewall** | pfSense CE (FreeBSD 64-bit, UFS/GPT, 1.5 GB RAM, 2 vCPUs, 20 GB VDI) |
| **Virtual NIC Driver** | `Intel PRO/1000 MT Desktop` on all 4 adapters |

### Interface and Subnet Plan

| Interface | VirtualBox Mode | Network Name | Subnet / IP | DHCP Range | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `WAN` (`em0`) | NAT Network | `Lab-WAN` | DHCP | N/A | External / internet access and future Kali attack box |
| `MGMT` (`em1`) | Host-Only Adapter | `VirtualBox Host-Only` | `10.0.99.1/24` | `10.0.99.10` to `10.0.99.100` | pfSense WebGUI (`10.0.99.1`) and Splunk (`10.0.99.2` host) |
| `CORP` (`em2`) | Internal Network | `corp` | `10.0.10.1/24` | `10.0.10.100` to `10.0.10.200` | Corporate Windows AD Domain Controller and clients |
| `DMZ` (`em3`) | Internal Network | `dmz` | `10.0.20.1/24` | `10.0.20.100` to `10.0.20.200` | Public-facing Ubuntu Server targets (OpenSSH, DVWA) |

*Note: I disabled VirtualBox's built-in DHCP server on the Host-Only adapter so pfSense handles every DHCP lease instead.*

---

### Firewall Rules and Segmentation

I set up an `RFC1918` IP alias covering `10.0.0.0/8`, `172.16.0.0/12`, and `192.168.0.0/16`. This allowed me to block the DMZ from reaching any private internal subnet with a single rule.

#### `MGMT` Rules

| Action | Protocol | Source | Destination | Port | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Pass | Any | `MGMT subnets` | `Any` | Any | Full admin access to pfSense and lab subnets |

#### `CORP` Rules

| Action | Protocol | Source | Destination | Port | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Pass | TCP/UDP | `CORP subnets` | `CORP address` | `53` | DNS queries to pfSense |
| Pass | TCP | `CORP subnets` | `DMZ subnets` | `22, 80, 443` | Allow SSH and HTTP/HTTPS to DMZ only |
| Block | Any | `CORP subnets` | `MGMT subnets` | Any | Keep corporate machines off the pfSense WebGUI |
| Pass | Any | `CORP subnets` | `Any` | Any | Outbound internet access |

#### `DMZ` Rules

| Action | Protocol | Source | Destination | Port | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Pass | TCP/UDP | `DMZ subnets` | `DMZ address` | `53` | DNS queries to pfSense |
| Block (Logged) | Any | `DMZ subnets` | `RFC1918` | Any | Block all DMZ to Corp/Mgmt traffic and log drops |
| Pass | Any | `DMZ subnets` | `Any` | Any | Outbound internet access for `apt` and Docker |

---

### Issues I Ran Into and Fixes

- **64-bit boot and storage errors (`CPU doesn't support long mode` / no valid disk):** VirtualBox's "Other 64-bit" template defaulted the virtual drive size to only 2 GB, which caused the pfSense installer to fail. Changing the VM version profile to FreeBSD (64-bit) and expanding `pfSense.vdi` to 20 GB using Virtual Media Manager resolved the issue.
- **NIC compatibility:** The installer kernel and network interfaces `em1` through `em3` failed to initialize cleanly until I changed all four virtual network adapters to `Intel PRO/1000 MT Desktop`.
- **Ubuntu 24.04 installer crash and DHCP lease conflicts:** The Ubuntu Server live installer repeatedly ran out of memory and crashed with only 1 GB allocated, so I temporarily bumped it up to 2 GB during installation before bringing it back down to 1 GB. Later on, when moving the test VM between `corp` and `dmz`, `dhclient` ended up assigning duplicate IP addresses to the same adapter. I switched over to managing it through `systemd-networkd` and running `netplan apply` whenever swapping networks.
- **VirtualBox NAT ICMP behavior:** Running `ping 1.1.1.1` failed from behind VirtualBox's NAT network due to ICMP handling, even though web requests via `curl -I https://example.com` resolved immediately. This confirmed that DNS, outbound routing, and NAT were functioning properly. Local ICMP traffic between internal subnets still operated as expected, which allowed me to use standard ping tests to confirm firewall drops.

### Segmentation Test Results

- **From `CORP` (`10.0.10.100`):** Outbound HTTPS web traffic succeeded (`curl -I https://example.com`), while ICMP pings destined for `10.0.99.1` (`MGMT`) were completely blocked.
- **From `DMZ` (`10.0.20.100`):** Outbound HTTPS traffic worked properly, and pings toward `10.0.10.1` (`CORP`) and `10.0.99.1` (`MGMT`) were dropped and recorded in the pfSense system logs.

---

### Screenshots

<details>
<summary><strong>VirtualBox VM Hardware &amp; Network Adapters (8)</strong></summary>

- **VM Name &amp; OS:**<br>
  <img src="Screenshots/Phase%201/pfSense/pfSense-name-and-OS.png" alt="pfSense Name and OS">
- **Virtual Hardware (CPU &amp; RAM):**<br>
  <img src="Screenshots/Phase%201/pfSense/pfSense-virtual-hardware.png" alt="pfSense Virtual Hardware">
- **Virtual Disk Setup:** `pfSense-disc-usage.png`<br>
  <img src="Screenshots/Phase%201/pfSense/pfSense-disc-usage.png" alt="pfSense Disk Usage">
- **Adapter 1 (WAN - NAT Network):**<br>
  <img src="Screenshots/Phase%201/pfSense/pfSense-adapter-1.png" alt="pfSense Adapter 1">
- **Adapter 2 (MGMT - Host-Only):**<br>
  <img src="Screenshots/Phase%201/pfSense/pfSense-adapter-2.png" alt="pfSense Adapter 2">
- **Adapter 3 (CORP - Internal Network):**<br>
  <img src="Screenshots/Phase%201/pfSense/pfSense-adapter-3.png" alt="pfSense Adapter 3">
- **Adapter 4 (DMZ - Internal Network):**<br>
  <img src="Screenshots/Phase%201/pfSense/pfSense-adapter-4.png" alt="pfSense Adapter 4">
- **Console Interface Assignments:**<br>
  <img src="Screenshots/Phase%201/pfSense/pfSense-WAN-and-LAN-assignments.png" alt="pfSense WAN and LAN Assignments">

</details>

<details>
<summary><strong>Interface Subnets &amp; DHCP Pools (5)</strong></summary>

- **All Interfaces Configured:**<br>
  <img src="Screenshots/Phase%201/pfSense/pfSense-all-interfaces-set.png" alt="All Interfaces Set">
- **CORP Interface Static IP:**<br>
  <img src="Screenshots/Phase%201/pfSense/Corp-vlan-set-web.png" alt="CORP Interface Set">
- **CORP DHCP Range:**<br>
  <img src="Screenshots/Phase%201/pfSense/Corp-dhcp-range-web.png" alt="CORP DHCP Range">
- **DMZ Interface Static IP:**<br>
  <img src="Screenshots/Phase%201/pfSense/DMZ-vlan-set-web.png" alt="DMZ Interface Set">
- **DMZ DHCP Range:**<br>
  <img src="Screenshots/Phase%201/pfSense/DMZ-dhcp-range-web.png" alt="DMZ DHCP Range">

</details>

<details>
<summary><strong>Firewall Aliases &amp; Segmentation Rules (4)</strong></summary>

- **RFC1918 IP Alias:**<br>
  <img src="Screenshots/Phase%201/pfSense/firewall-rfc1918-web.png" alt="RFC1918 Alias">
- **WAN Firewall Rules:**<br>
  <img src="Screenshots/Phase%201/pfSense/WAN-firewall-rules-web.png" alt="WAN Firewall Rules">
- **CORP Firewall Rules:**<br>
  <img src="Screenshots/Phase%201/pfSense/Corp-firewall-rules-web.png" alt="CORP Firewall Rules">
- **DMZ Firewall Rules:**<br>
  <img src="Screenshots/Phase%201/pfSense/DMZ-firewall-rules-web.png" alt="DMZ Firewall Rules">

</details>

<details>
<summary><strong>Ubuntu Test VM &amp; Segmentation Verification (5)</strong></summary>

- **Ubuntu Adapter 1 (Internal Network):**<br>
  <img src="Screenshots/Phase%201/Ubuntu/Ubuntu-adapter1.png" alt="Ubuntu Adapter 1">
- **Ubuntu RAM Allocation:**<br>
  <img src="Screenshots/Phase%201/Ubuntu/ubuntu-RAM.png" alt="Ubuntu RAM">
- **CORP Segmentation Test:**<br>
  <img src="Screenshots/Phase%201/pfSense/Corp-segmentation-test.png" alt="CORP Segmentation Test">
- **DMZ Segmentation Test:**<br>
  <img src="Screenshots/Phase%201/pfSense/DMZ-segmentation-test.png" alt="DMZ Segmentation Test">
- **pfSense Firewall Block Logs:**<br>
  <img src="Screenshots/Phase%201/pfSense/pfsense-firewall-block-logs.png" alt="pfSense Firewall Block Logs">

</details>

---

## Phase 2: Enterprise Endpoints and DMZ Targets

### DMZ Server (Ubuntu 24.04 LTS)

I configured the Ubuntu Server VM on `10.0.20.10` as the DMZ target, pinned through a static DHCP mapping in pfSense. On this machine, I set up OpenSSH (leaving password authentication enabled so I can use it for brute-force testing in Phase 4) along with Damn Vulnerable Web Application (DVWA) running in a Docker container on port 80.

| Setting | Value |
| :--- | :--- |
| **OS** | Ubuntu Server 24.04 LTS (64-bit) |
| **Resources** | 1 GB RAM (2 GB during install), 2 vCPUs, 25 GB VDI |
| **Network** | `Internal Network: dmz` (MAC-pinned in pfSense) |
| **Services** | OpenSSH, DVWA Docker container |

#### Issues I Ran Into and Fixes

- **Reaching the DMZ from the Windows 10 Host (`MGMT`):** The VirtualBox Host-Only adapter on Windows (`10.0.99.2`) does not have a default gateway configured, so connection attempts to `10.0.20.10` were routing out through my physical Wi-Fi adapter rather than pfSense. To resolve this, I added persistent static routes in Windows (`route -p add 10.0.20.0 mask 255.255.255.0 10.0.99.1` and `route -p add 10.0.10.0 mask 255.255.255.0 10.0.99.1`). This directed traffic bound for the lab subnets through `10.0.99.1`, which allowed DVWA to load properly in the browser at `http://10.0.20.10`.

<details>
<summary><strong>DMZ Server &amp; DVWA Screenshots (3)</strong></summary>

- **Static IP, OpenSSH, and Docker Status:**<br>
  <img src="Screenshots/Phase%202/DMZ/DMZ-static-ip-ssh-docker.png" alt="DMZ Static IP, OpenSSH, and Docker">
- **DVWA Login &amp; Web Reachability from Host:**<br>
  <img src="Screenshots/Phase%202/DMZ/DMZ-dvwa-web-access.png" alt="DVWA Web Access">
- **pfSense DMZ Static DHCP Mapping:**<br>
  <img src="Screenshots/Phase%202/DMZ/pfSense-dmz-static-mapping.png" alt="pfSense DMZ Static Mapping">

</details>

---

### Active Directory Domain Controller (`DC01`)

I set up a Windows Server 2022 Evaluation VM on the `CORP` network (`10.0.10.10`) and promoted it to domain controller for `corp.homelab.lan`. After getting AD DS and internal DNS running, I pointed a DNS forwarder back to pfSense (`10.0.10.1`) for external resolution. From there, I updated pfSense's `CORP` DHCP scope to hand out `10.0.10.10` as the primary DNS server to client machines, set up dedicated standard and administrative domain accounts, and configured Group Policy auditing for PowerShell and process creation events.

| Setting | Value |
| :--- | :--- |
| **OS** | Windows Server 2022 Standard Evaluation (Desktop Experience) |
| **Resources** | 2 GB RAM |
| **Network** | `Internal Network: corp` (`10.0.10.10/24`, Gateway `10.0.10.1`) |
| **Domain / Services** | `corp.homelab.lan` (AD DS, DNS, Auditing GPO) |

<details>
<summary><strong>Domain Controller (`DC01`) Screenshots (7)</strong></summary>

- **Static IP &amp; Hostname Configuration:**<br>
  <img src="Screenshots/Phase%202/DC01/DC01-static-ip-hostname.png" alt="DC01 Static IP and Hostname">
- **Server Manager (AD DS):**<br>
  <img src="Screenshots/Phase%202/DC01/DC01-server-manager-ad-ds.png" alt="DC01 Server Manager AD DS">
- **Server Manager (DNS):**<br>
  <img src="Screenshots/Phase%202/DC01/DC01-server-manager-dns.png" alt="DC01 Server Manager DNS">
- **Admin Domain Account:**<br>
  <img src="Screenshots/Phase%202/DC01/DC01-admin-user.png" alt="DC01 Admin User">
- **Standard Domain Account:**<br>
  <img src="Screenshots/Phase%202/DC01/DC01-standard-user.png" alt="DC01 Standard User">
- **PowerShell Auditing GPO:**<br>
  <img src="Screenshots/Phase%202/DC01/DC01-gpo-powershell.png" alt="DC01 PowerShell GPO">
- **Process Creation Auditing GPO:**<br>
  <img src="Screenshots/Phase%202/DC01/DC01-gpo-auditing.png" alt="DC01 Process Auditing GPO">

</details>

---

### Windows 10 Client (`WS01`) and Sysmon

I installed a Windows 10 Pro workstation VM on the `CORP` subnet, joined it to `corp.homelab.lan`, and deployed Sysinternals Sysmon using the SwiftOnSecurity configuration profile (`sysmon64.exe -accepteula -i sysmonconfig-export.xml`). This gives the lab visibility into process creation, network connections, and file creation events, generating the endpoint telemetry needed for SIEM ingestion in Phase 3.

| Setting | Value |
| :--- | :--- |
| **OS** | Windows 10 Pro (64-bit) |
| **Network** | `Internal Network: corp` (DHCP from pfSense, DNS `10.0.10.10`) |
| **Domain** | `corp.homelab.lan` |
| **Telemetry** | Sysinternals Sysmon (SwiftOnSecurity config) |

#### Issues Run Into and Fixes

- **Domain join failure after renaming the workstation:** Trying to join `corp.homelab.lan` right after changing the computer name failed with a domain error. A reboot was required first so the new hostname could register with Windows, after which the machine joined the domain with no issues.
- **Broken CSS rendering in legacy Edge:** The default Edge browser packaged with this Windows 10 image could not render stylesheets properly, breaking page layouts. Installing Firefox resolved the display issues.

<details>
<summary><strong>Windows 10 Client (`WS01`) &amp; Sysmon Screenshots (2)</strong></summary>

- **Domain Join Verification:**<br>
  <img src="Screenshots/Phase%202/WS01/WS01-domain-joined.png" alt="WS01 Domain Joined">
- **Sysmon Event Logs:**<br>
  <img src="Screenshots/Phase%202/WS01/WS01-sysmon-event-logs.png" alt="WS01 Sysmon Event Logs">

</details>
