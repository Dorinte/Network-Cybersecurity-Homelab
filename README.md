# Cybersecurity & Networking Homelab

This is a virtualized cybersecurity and networking homelab running in Oracle VirtualBox on a Windows 10 host (16 GB RAM). My goal is to move beyond simulations and get hands-on practice with network segmentation, firewall rule design, Windows Active Directory, Snort IDS/IPS, and Splunk log analysis using free software.

## Roadmap

- [x] **Phase 1:** VirtualBox networking, pfSense CE setup, subnetting, and firewall rules
- [ ] **Phase 2:** Ubuntu Server DMZ (OpenSSH and DVWA), Windows Server AD Domain Controller, Windows 10 client with Sysmon
- [ ] **Phase 3:** Snort IDS/IPS tuning, custom `local.rules`, and Splunk log ingestion and alerting
- [ ] **Phase 4:** Controlled attack testing (Kali Linux and Atomic Red Team) and incident write-ups

---

## Phase 1: Core Network and Firewall Segmentation

In Phase 1, I set up pfSense CE as the central router and firewall for three separate internal subnets, isolated them with firewall rules, and verified that traffic is properly segmented using an Ubuntu Server test VM.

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

*Note: VirtualBox's built-in DHCP server on the Host-Only adapter is disabled so pfSense handles all DHCP leases.*

---

### Firewall Rules and Segmentation

I created an **`RFC1918` IP Alias** (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) so the DMZ can be blocked from reaching any private subnet in a single rule. pfSense evaluates rules from top to bottom.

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

### Issues Run Into and Fixes

- **64-bit boot and storage errors (`CPU doesn't support long mode` / no valid disk):** VirtualBox's `Other 64-bit` preset defaulted the virtual disk to 2 GB, which the pfSense installer rejected. Switching the VM profile to 64-bit and resizing `pfSense.vdi` to 20 GB in Virtual Media Manager fixed both.
- **NIC compatibility:** The pfSense installer daemon and `em1` through `em3` would not initialize cleanly until all four adapters were set to `Intel PRO/1000 MT Desktop`.
- **Ubuntu 24.04 installer crash and DHCP renewal:** Ubuntu Server's live installer crashed at 1 GB RAM, so I bumped it to 2 GB for the install and dropped it back to 1 GB afterward. When switching the test VM between `corp` and `dmz`, `dhclient` created duplicate IPs on the NIC, so I used `systemd-networkd` / `netplan apply` instead.
- **VirtualBox NAT ICMP behavior:** `ping 1.1.1.1` failed behind VirtualBox's double-NAT even though `curl -I https://example.com` succeeded, confirming DNS, routing, and NAT were working. Internal `ping` tests between subnets still worked normally to verify firewall drops.

### Segmentation Test Results
- **From `CORP` (`10.0.10.100`):** Outbound HTTPS (`curl -I https://example.com`) succeeded, and pings to `10.0.99.1` (`MGMT`) were blocked.
- **From `DMZ` (`10.0.20.100`):** Outbound HTTPS succeeded, and pings to both `10.0.10.1` (`CORP`) and `10.0.99.1` (`MGMT`) were dropped and logged in pfSense.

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

I configured the Ubuntu Server VM as the DMZ target on `10.0.20.10`, pinned via a static DHCP mapping in pfSense. It runs OpenSSH (with password authentication left enabled for baseline brute-force testing in Phase 4) and Damn Vulnerable Web Application (DVWA) inside a Docker container on port 80.

| Setting | Value |
| :--- | :--- |
| **OS** | Ubuntu Server 24.04 LTS (64-bit) |
| **Resources** | 1 GB RAM (2 GB during install), 2 vCPUs, 25 GB VDI |
| **Network** | `Internal Network: dmz` (MAC-pinned in pfSense) |
| **Services** | OpenSSH , DVWA Docker container  |

#### Issues Run Into and Fixes
- **Reaching the DMZ from the Windows 10 Host (`MGMT`):** Because my Windows 10 Host-Only adapter (`10.0.99.2`) has no default gateway, requests to `10.0.20.10` were leaving through my home Wi-Fi router instead of pfSense. Adding persistent static routes on Windows 10 (`route -p add 10.0.20.0 mask 255.255.255.0 10.0.99.1` and `10.0.10.0`) routed `MGMT` traffic straight through `10.0.99.1`, allowing DVWA to load at `http://10.0.20.10`.

<details>
<summary><strong>DMZ Server &amp; DVWA Screenshots (3)</strong></summary>

- **Static IP, OpenSSH, and Docker Status:**<br>
  <img src="Screenshots/Phase%202/DMZ/DMZ-static-ip-ssh-docker.png" alt="DMZ Static IP, OpenSSH, and Docker">
- **pfSense Static DHCP Mapping:**<br>
  <img src="Screenshots/Phase%202/DMZ/pfSense-dmz-static-mapping.png" alt="pfSense DMZ Static Mapping">
- **DVWA Accessible from MGMT:**<br>
  <img src="Screenshots/Phase%202/DMZ/DMZ-dvwa-web-access.png" alt="DVWA Web Access">

</details>

┌────────────────────┬──────────────────────────────────────────────────────────────────────┐
  │ Component          │ Configuration                                                        │
  ├────────────────────┼──────────────────────────────────────────────────────────────────────┤
  │ Hypervisor         │ Oracle VirtualBox 7.2.22 (Windows 10 Host, 16 GB RAM)                │
  │ Router / Firewall  │ pfSense CE (FreeBSD 64-bit, UFS/GPT, 1.5 GB RAM, 2 vCPUs, 20 GB VDI) │
  │ Virtual NIC Driver │ Intel PRO/1000 MT Desktop on all 4 adapters                          │
  └────────────────────┴──────────────────────────────────────────────────────────────────────┘
  Interface and Subnet Plan
