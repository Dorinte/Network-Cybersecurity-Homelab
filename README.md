# Virtualized Cybersecurity & Enterprise Network Homelab

A zero-cost, segmented virtual enterprise lab built in **Oracle VirtualBox** using **pfSense CE**, **Snort IDS/IPS**, **Splunk Enterprise**, **Active Directory**, and **Ubuntu Server**. Designed to mirror real-world network segmentation, firewall policy enforcement, and SOC detection engineering.

---

## Phase 1: Core Network & Firewall Segmentation

### Objectives
- Isolate internal enterprise networks from external/untrusted traffic using a dedicated pfSense CE firewall/router.
- Enforce least-privilege inter-subnet firewall rules (`RFC1918` isolation) and restrict firewall management access to a dedicated Management subnet.
- Establish a repeatable baseline with VirtualBox snapshots before deploying endpoints and security monitoring.

---

### Virtual Hardware & Network Topology

| Component | Configuration |
| :--- | :--- |
| **Hypervisor** | Oracle VirtualBox 7.2.22 (Windows 10 Host, 16 GB RAM) |
| **Firewall / Router** | pfSense CE (64-bit FreeBSD, UFS/GPT, 1.5 GB RAM, 2 vCPUs, 20 GB VDI) |
| **NIC Driver** | `Intel PRO/1000 MT Desktop` across all 4 virtual adapters |

#### Interface & Subnet Plan

| pfSense Interface | VirtualBox Mode | Network Name | Subnet / IP | DHCP Pool | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `WAN` (`em0`) | NAT Network | `Lab-WAN` | DHCP (VirtualBox NAT) | — | Simulated external/internet & Kali attack interface |
| `MGMT` (`em1`) | Host-Only Adapter | `VirtualBox Host-Only` | `10.0.99.1/24` | `10.0.99.10–10.0.99.100` | Admin WebGUI (`10.0.99.1`) & Splunk SIEM (`10.0.99.2` host) |
| `CORP` (`em2`) | Internal Network | `corp` | `10.0.10.1/24` | `10.0.10.100–10.0.10.200` | Corporate Windows AD Domain Controller & workstations |
| `DMZ` (`em3`) | Internal Network | `dmz` | `10.0.20.1/24` | `10.0.20.100–10.0.20.200` | Public-facing Ubuntu Server targets (OpenSSH, DVWA) |

*Note: VirtualBox's built-in Host-Only DHCP server is disabled so pfSense manages all internal addressing without conflict.*

---

### Firewall Policy & Segmentation

An **`RFC1918` IP Alias** (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) is used to cleanly block lateral movement from untrusted zones into any private subnet.

#### `MGMT` Rules
| Action | Protocol | Source | Destination | Port | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Pass | Any | `MGMT subnets` | `Any` | Any | Full administrative access to pfSense and lab subnets |

#### `CORP` Rules (Top-to-Bottom)
| Action | Protocol | Source | Destination | Port | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Pass | TCP/UDP | `CORP subnets` | `CORP address` | `53` | DNS resolution via pfSense |
| Pass | TCP | `CORP subnets` | `DMZ subnets` | `22, 80, 443` | Allow SSH and HTTP/HTTPS to DMZ services only |
| Block | Any | `CORP subnets` | `MGMT subnets` | Any | Prevent corporate hosts from reaching pfSense WebGUI |
| Pass | Any | `CORP subnets` | `Any` | Any | Outbound internet access |

#### `DMZ` Rules (Top-to-Bottom)
| Action | Protocol | Source | Destination | Port | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Pass | TCP/UDP | `DMZ subnets` | `DMZ address` | `53` | DNS resolution via pfSense |
| Block (Logged) | Any | `DMZ subnets` | `RFC1918` | Any | **Zero trust:** block all DMZ → Corp/Mgmt lateral traffic |
| Pass | Any | `DMZ subnets` | `Any` | Any | Outbound internet access for package/Docker updates |

---

### Verification & Troubleshooting Log
- **64-bit Kernel Boot (`CPU doesn't support long mode`):** Switched VM OS profile to 64-bit and expanded the default 2 GB VDI to 20 GB in VirtualBox Virtual Media Manager so the installer recognized `ada0`.
- **Virtual NIC Compatibility:** Switched all 4 virtual adapters to `Intel PRO/1000 MT Desktop` so the pfSense installer daemon and all interfaces (`em0`–`em3`) initialized cleanly.
**Segmentation Verification (Passed):** Verified from Ubuntu Server that `CORP` (`10.0.10.100`) and `DMZ` (`10.0.20.100`) both reach outbound HTTPS (`curl -I https://example.com`), while cross-subnet traffic to `MGMT` (`10.0.99.1`) and `CORP` (`10.0.10.1`) is dropped and logged by pfSense.
- **RAM Usage:** Almost nuked my laptop trying to install Ubuntu Server with my firefox tabs open. Closed unnecessary apps and delegated Ubuntu 1/2GB less RAM.

---

### Screenshots

<details>
<summary><strong>VirtualBox VM Hardware &amp; Network Adapters (8)</strong></summary>

- **VM Name &amp; OS:**<br>
  <img src="Screenshots/Phase%201/pfSense/pfSense-name-and-OS.png" alt="pfSense Name and OS">
- **Virtual Hardware (CPU &amp; RAM):**<br>
  <img src="Screenshots/Phase%201/pfSense/pfSense-virtual-hardware.png" alt="pfSense Virtual Hardware">
- **Virtual Disk Setup:**<br>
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

- **Ubuntu Adapter 1 (Internal Network):** `Ubuntu-adapter1.png`<br>
  <img src="Screenshots/Phase%201/Ubuntu/Ubuntu-adapter1.png" alt="Ubuntu Adapter 1">
- **Ubuntu RAM Allocation:** `ubuntu-RAM.png`<br>
  <img src="Screenshots/Phase%201/Ubuntu/ubuntu-RAM.png" alt="Ubuntu RAM">
- **CORP Segmentation Test:** `Corp-segmentation-test.png`<br>
  <img src="Screenshots/Phase%201/pfSense/Corp-segmentation-test.png" alt="CORP Segmentation Test">
- **DMZ Segmentation Test:** `DMZ-segmentation-test.png`<br>
  <img src="Screenshots/Phase%201/pfSense/DMZ-segmentation-test.png" alt="DMZ Segmentation Test">
- **pfSense Firewall Block Logs:** `pfSense-firewall-block-logs.png`<br>
  <img src="Screenshots/Phase%201/pfSense/pfSense-firewall-block-logs.png" alt="pfSense Firewall Block Logs">

</details>

---

## Roadmap
- [x] **Phase 1:** VirtualBox networking, pfSense CE deployment, subnetting, and least-privilege firewall rules
- [ ] **Phase 2:** Ubuntu Server DMZ (OpenSSH + DVWA), Windows Server 2022 AD DC, Windows 10 + Sysmon
- [ ] **Phase 3:** Snort IDS/IPS tuning, custom `local.rules`, Splunk SIEM ingestion & SPL alerts
- [ ] **Phase 4:** Purple-team attack simulation (Kali + Atomic Red Team) & MITRE ATT&CK incident write-ups
