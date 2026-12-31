# Cybersecurity & Networking Homelab

This homelab runs virtualized inside Oracle VirtualBox on a Windows 10 host machine (16 GB RAM). I built it to get practical experience with network segmentation, firewall rule design, Windows Active Directory, Snort IDS/IPS, and Splunk log ingestion without needing paid software or physical gear.

## Roadmap

- [x] **Phase 1:** VirtualBox networking, pfSense CE setup, subnetting, and firewall rules
- [x] **Phase 2:** Ubuntu Server DMZ (OpenSSH and DVWA), Windows Server AD Domain Controller, Windows 10 client with Sysmon
- [x] **Phase 3:** Snort IDS/IPS tuning, custom `local.rules`, and Splunk log ingestion and alerting
- [x] **Phase 4:** Controlled attack testing (Kali Linux and Atomic Red Team) and incident write-ups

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

---

## Phase 3: Snort IDS and Splunk SIEM Deployment

In Phase 3, I set up Snort on pfSense in alert-only IDS mode to watch `DMZ` traffic and added custom detection rules. I also built a Splunk Enterprise VM on the `MGMT` subnet to collect logs from pfSense, Snort, Ubuntu (`DMZ`), `DC01`, and `WS01` (including Sysmon). Once logs were flowing in, I moved the detection logic from my `Python-Auth-Log-Analyzer` project into scheduled Splunk SPL alerts and a SOC overview dashboard.

### Snort IDS and Custom Rules (`pfSense`)

After installing the `snort` package on pfSense, I turned on the Emerging Threats Open ruleset and assigned Snort to the `DMZ` interface in IDS mode, keeping **Block Offenders** turned off while tuning. I also enabled **Send Alerts to System Logs** so pfSense forwards Snort alerts to Splunk alongside the regular firewall logs. From there, I added four custom rules (`sid:1000001` through `sid:1000004`) to catch Nmap SYN scans, SSH brute-force spikes, oversized outbound ICMP payloads, and oversized outbound DNS queries.

```text
alert tcp any any -> 10.0.20.0/24 any (msg:"CUSTOM: Possible Nmap SYN Scan against DMZ"; flags:S; detection_filter:track by_src, count 15, seconds 5; sid:1000001; rev:1;)
alert tcp any any -> 10.0.20.10 22 (msg:"CUSTOM: Possible SSH Brute-Force Spike to DMZ"; flags:S; detection_filter:track by_src, count 5, seconds 30; sid:1000002; rev:1;)
alert icmp 10.0.20.0/24 any -> any any (msg:"CUSTOM: Large Outbound ICMP Payload from DMZ (Possible Exfil)"; dsize:>100; sid:1000003; rev:1;)
alert udp 10.0.20.0/24 any -> any 53 (msg:"CUSTOM: Oversized Outbound DNS Query from DMZ"; dsize:>120; sid:1000004; rev:1;)
```

### Splunk Enterprise and Log Ingestion

| Component | Configuration |
| :--- | :--- |
| **OS** | Ubuntu Server 24.04 LTS (64-bit) |
| **Resources** | 3-4 GB RAM (2 GB during install), 2 vCPUs, 30 GB VDI |
| **Network** | `Host-Only Adapter` (`10.0.99.5/24`, static DHCP mapping on `MGMT`) |
| **Indexes** | `firewall`, `ids`, `linux`, `windows` |
| **Inputs** | UDP `5140` (`syslog` for pfSense/Snort via `props.conf` & `transforms.conf` routing), TCP `9997` (Universal Forwarders) |

- **pfSense & Snort:** I set pfSense remote logging to point at `10.0.99.5:5140` over `MGMT`. On Splunk, `props.conf` and `transforms.conf` regex rules sort `snort[` events into `index=ids` and firewall logs into `index=firewall`.
- **DMZ Server (`ubuntuworkstation`):** The Linux Universal Forwarder ships `/var/log/auth.log` and `/var/log/syslog` to `index=linux`. On `DMZ`, I placed a `Pass` rule above `Block RFC1918` that only allows TCP `9997` to `10.0.99.5`.
- **Windows Endpoints (`DC01` & `WS01`):** Both machines run the Windows Universal Forwarder (allowed through a `CORP -> 10.0.99.5:9997` `Pass` rule) to send `Security`, `System`, `Application`, `Microsoft-Windows-PowerShell/Operational`, and `Microsoft-Windows-Sysmon/Operational` logs into `index=windows`.

### Scheduled SPL Alerts and SOC Dashboard

I recreated three scheduled alerts (`*/15 * * * *` cron schedule) modeled after `Python-Auth-Log-Analyzer` and put together a 4-panel `Homelab SOC Overview` dashboard. The panels show log volume by index and host, Snort IDS alert trends, failed vs. accepted SSH logins, and the top Sysmon process executions on `WS01`.

- **SSH Brute-Force Spike (5+ failed attempts from one IP):**
  ```spl
  index=linux sourcetype=linux_secure ("Failed password" OR "Invalid user")
  | rex field=_raw "from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
  | stats count as failed_attempts, values(user) as targeted_users by src_ip
  | where failed_attempts >= 5
  ```
- **SSH Success After Multiple Failures:**
  ```spl
  index=linux sourcetype=linux_secure ("Failed password" OR "Accepted password" OR "Accepted publickey")
  | rex field=_raw "from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
  | eval is_fail=if(like(_raw,"%Failed password%"),1,0), is_success=if(like(_raw,"%Accepted %"),1,0)
  | stats sum(is_fail) as failed_count, sum(is_success) as success_count, values(user) as users by src_ip
  | where failed_count >= 3 AND success_count >= 1
  ```
- **Off-Hours SSH Login (before 08:00 or after 18:00):**
  ```spl
  index=linux sourcetype=linux_secure ("Accepted password" OR "Accepted publickey")
  | rex field=_raw "for (?:invalid user )?(?<user>\S+) from (?<src_ip>\d{1,3}(?:\.\d{1,3}){3})"
  | eval hour=tonumber(strftime(_time,"%H"))
  | where hour < 8 OR hour >= 18
  | table _time, host, user, src_ip, _raw
  ```

### Issues Run Into and Fixes

- **Splunk startup failure (`MinFreeSpace=5000`):** Ubuntu Server's default LVM layout left most of the 30 GB virtual disk unallocated, so `/` only had 868 MB free and `splunkd` exited on startup. To fix this, I expanded `/dev/ubuntu-vg/ubuntu-lv` with `lvextend` and `resize2fs` and lowered `minFreeSpace` to `500` in `/opt/splunk/etc/system/local/server.conf`.
- **Static DHCP IP conflict on `MGMT`:** pfSense rejected `10.0.99.10` because static mappings have to sit outside the dynamic DHCP pool (`10.0.99.10` to `10.0.99.100`). I assigned `10.0.99.5` to the Splunk VM instead.
- **Sysmon `errorCode=5` (Access Denied) and clock skew on `WS01`:** The Windows Universal Forwarder could not subscribe to `Microsoft-Windows-Sysmon/Operational` under its default service account, and `WS01`'s clock was ~2.5 hours behind, which hid new events from recent searches. I switched the `SplunkForwarder` service to `LocalSystem` (`sc.exe config SplunkForwarder obj= LocalSystem`), resynced the clock (`w32tm /resync /force`), and disabled `wuauserv` and `SysMain` to stop `TiWorker.exe` from thrashing the disk, which got Sysmon events coming through.
- **Real-time search timeout (`rt_`):** Running a real-time search on the Splunk VM hit a 77-second config initialization timeout. I cleared the active `rt_` jobs and switched to fixed time windows (`Last 15 minutes` / `Last 24 hours`) with `*/15 * * * *` scheduled alerts, and the timeouts stopped.

### Screenshots

<details>
<summary><strong>Snort IDS &amp; Custom Rules Screenshots (4)</strong></summary>

- **Snort Rule Updates:**<br>
  <img src="Screenshots/Phase%203/Snort/Snort-updates.png" alt="Snort Rule Updates">
- **Snort DMZ Interface Running (IDS Mode):**<br>
  <img src="Screenshots/Phase%203/Snort/Snort-interfaces.png" alt="Snort Interfaces">
- **Custom Snort Rules (`local.rules`):**<br>
  <img src="Screenshots/Phase%203/Snort/Snort-custom-rules.png" alt="Snort Custom Rules">
- **Snort Alerts Verification:**<br>
  <img src="Screenshots/Phase%203/Snort/Snort-alerts.png" alt="Snort Alerts">

</details>

<details>
<summary><strong>pfSense Firewall &amp; Remote Logging Screenshots (3)</strong></summary>

- **pfSense Remote Logging to Splunk (`10.0.99.5:5140`):**<br>
  <img src="Screenshots/Phase%203/pfSense/pfSense-remote-logging.png" alt="pfSense Remote Logging">
- **DMZ Firewall Pass Rule (`TCP 9997`):**<br>
  <img src="Screenshots/Phase%203/pfSense/pfSense-dmz-rule.png" alt="pfSense DMZ Rule">
- **CORP Firewall Pass Rule (`TCP 9997`):**<br>
  <img src="Screenshots/Phase%203/pfSense/pfSense-CORP-TCP-9997.png" alt="pfSense CORP TCP 9997 Rule">

</details>

<details>
<summary><strong>Splunk Indexes, Ingestion &amp; SOC Dashboard Screenshots (10)</strong></summary>

- **Splunk Indexes (`firewall`, `ids`, `linux`, `windows`):**<br>
  <img src="Screenshots/Phase%203/Splunk/Splunk-indexes.png" alt="Splunk Indexes">
- **Forwarder Receiving Port (`TCP 9997`):**<br>
  <img src="Screenshots/Phase%203/Splunk/Splunk-receive-data.png" alt="Splunk Receive Data">
- **Syslog UDP Listener (`5140`):**<br>
  <img src="Screenshots/Phase%203/Splunk/Splunk-syslog-udp.png" alt="Splunk Syslog UDP">
- **DMZ Active Universal Forwarder Check:**<br>
  <img src="Screenshots/Phase%203/Splunk/Splunk-active-forwarders.png" alt="Splunk Active Forwarders">
- **Snort Alert Ingestion (`index=ids`):**<br>
  <img src="Screenshots/Phase%203/Splunk/Splunk-snort-alert.png" alt="Splunk Snort Alert">
- **DMZ `auth.log` Ingestion (`index=linux`):**<br>
  <img src="Screenshots/Phase%203/Splunk/Splunk-auth-log.png" alt="Splunk Auth Log">
- **`DC01` and pfSense Log Ingestion:**<br>
  <img src="Screenshots/Phase%203/Splunk/SplunkDC01andpfSenseAlerts.png" alt="Splunk DC01 and pfSense Logs">
- **All Four Indexes Live (`firewall`, `ids`, `linux`, `windows`):**<br>
  <img src="Screenshots/Phase%203/Splunk/Splunk-all-custom-alerts.png" alt="Splunk All Indexes Live">
- **Scheduled SSH SPL Alerts:**<br>
  <img src="Screenshots/Phase%203/Splunk/Splunk-custom-ssh-alerts.png" alt="Splunk Custom SSH Alerts">
- **Homelab SOC Overview Dashboard:**<br>
  <img src="Screenshots/Phase%203/Splunk/Splunk-dashboard-complete.png" alt="Splunk SOC Dashboard Complete">

</details>

## Phase 4: Controlled Attack Testing and Detection Verification

I deployed a pre-built Kali Linux VirtualBox VM (`Lab-WAN`) outside pfSense as an external attack host and ran three controlled attacks against `DMZ` and `CORP`. After each run, I checked pfSense, Snort IDS, Windows Sysmon, and Splunk to confirm alerts fired, verify logs lined up, and note any blind spots.

### Attack Box Setup (`Kali Linux`)

| Component | Configuration |
| :--- | :--- |
| **OS** | Kali Linux 2026.3 (Pre-built VirtualBox 64-bit VM) |
| **Resources** | 2 GB RAM, default virtual disk on secondary drive |
| **Network** | `NAT Network: Lab-WAN` (`Intel PRO/1000 MT Desktop`) |
| **pfSense `WAN` Changes** | Unchecked **Block private networks**; added temporary NAT port forwards for TCP `22` and `80` to `10.0.20.10` |

### Scenario 1: Nmap SYN Scan and Hydra SSH Brute Force vs. `DMZ`

From Kali on `Lab-WAN`, I ran an Nmap SYN scan and a short Hydra password burst against pfSense's `WAN` IP (forwarded to `10.0.20.10` on ports `22` and `80`).

```bash
sudo nmap -sS -p 1-100 <PFSENSE_WAN_IP>
printf "wrong1\nwrong2\nwrong3\npassword\n123456\ntestpass\nadmin123\nletmein\n" > /tmp/pass.txt
hydra -l <DMZ_USER> -P /tmp/pass.txt ssh://<PFSENSE_WAN_IP> -t 4
```

- **Detection & Verification:** Snort fired custom alerts `sid:1000001` (SYN scan threshold) and `sid:1000002` (SSH brute-force spike) on pfSense. Both the `Failed password` logs and Snort alerts showed up in Splunk (`index=ids` and `index=linux`).
- **Takeaway / Mitigation:** Snort only sat on `DMZ`, so it missed scans pfSense dropped at `WAN`. Monitoring `WAN` as well closes that gap. On the SSH side, switching from password auth to SSH keys and adding rate limits or Fail2ban cuts down exposure.

### Scenario 2: Web Reconnaissance and Exploitation vs. `DVWA`

I ran a Nikto scan against the forwarded `DVWA` server (`http://<PFSENSE_WAN_IP>/`, set to **Low** security), then followed up with manual SQL injection (`' OR '1'='1`) and command injection (`127.0.0.1; id`) tests.

```bash
nikto -h http://<PFSENSE_WAN_IP>/ -Tuning 123b
```

- **Detection & Verification:** Nikto and the DVWA tests triggered HTTP scanner and exploit alerts in Splunk across `index=ids` and `index=firewall`.
- **Takeaway / Mitigation:** In a production DMZ, web apps need parameterized queries, strict input validation, non-default credentials, and a reverse proxy or WAF in front of them instead of direct port forwards.

### Scenario 3: Encoded PowerShell, File Drop, and Outbound Network Test on `WS01`

I ran a benign UTF-16LE Base64 `-EncodedCommand` script on `WS01` to test MITRE ATT&CK `T1059.001` (PowerShell) and `T1027` (Obfuscated Commands) without disabling Windows Defender. The script also wrote a marker file to `%TEMP%\art_test.txt` and made an outbound connection.

```powershell
$cmd = 'whoami; hostname; Get-Date'
$b64 = [Convert]::ToBase64String([Text.Encoding]::Unicode.GetBytes($cmd))
powershell.exe -NoProfile -EncodedCommand $b64

"atomic-style test $(Get-Date)" | Out-File -FilePath "$env:TEMP\art_test.txt" -Encoding ascii
Invoke-WebRequest -Uri "[https://example.com](https://example.com)" -UseBasicParsing | Select-Object StatusCode
```

- **Detection & Verification:** Splunk correlated **Sysmon Event ID 1** (encoded `powershell.exe` process creation), **Event ID 11** (`art_test.txt` file creation), and **Event ID 3** (outbound TCP connection) in `index=windows` for host `WS01`:
  ```spl
  index=windows host="WS01" source="WinEventLog:Microsoft-Windows-Sysmon/Operational"
  EventCode IN (1, 3, 11)
  | search ("EncodedCommand" OR "art_test.txt" OR "1.1.1.1" OR "example.com" OR "powershell.exe")
  | table _time, EventCode, Image, CommandLine, TargetFilename, DestinationIp, DestinationPort
  | sort _time
  ```
- **Takeaway / Mitigation:** Putting Sysmon process, file, and network events into one query catches suspicious `-EncodedCommand` runs even when no network IDS rule fires.

### Issues Run Into and Fixes

- **Blocked `WAN` ports bypassing `DMZ` Snort:** Only ports `22` and `80` were forwarded, so pfSense dropped the other 98 ports from the Nmap scan at `WAN`. `DMZ` only saw 2 SYN packets, well under `sid:1000001`'s threshold of 15 in 5 seconds. Running fast SYN tests against forwarded ports, monitoring `WAN` directly, or both got the scan alert firing.
- **Dashboard `Snort IDS Alerts Over Time` panel displaying 5 pages of zeroes:** The `timechart span=15m count` query was saved as a **Statistics Table** instead of a chart, so page 1 showed the oldest 5-hour block of empty buckets. Switching the visualization to a chart and checking raw events with `index=ids | head 10` confirmed alerts were coming in.
- **DNS resolution failures on `WS01` during Scenario 3:** With `DC01` (`10.0.10.10`) powered off to save host RAM, `WS01` couldn't resolve `example.com` since its primary DNS points to `DC01`. Booting `DC01` restored resolution (testing directly by IP with `Test-NetConnection` also works) and generated the outbound **Sysmon Event ID 3** event.

### Screenshots

<details>
<summary><strong>Scenario 1: Kali Nmap &amp; Hydra SSH Brute Force (3)</strong></summary>

- **Kali Hydra SSH Brute-Force Output:**<br>
  <img src="Screenshots/Phase%204/Kali-hydra-script.png" alt="Kali Hydra Output">
- **pfSense Snort Alerts (Nmap &amp; SSH):**<br>
  <img src="Screenshots/Phase%204/Snort-kali-alerts-sshnmap.png" alt="Snort Kali Alerts">
- **Splunk Correlated Kali Alerts:**<br>
  <img src="Screenshots/Phase%204/Splunk-kali-alerts.png" alt="Splunk Kali Alerts">

</details>

<details>
<summary><strong>Scenario 2: DVWA Web Scan &amp; Injection Tests (4)</strong></summary>

- **Kali Nikto Scan Results:**<br>
  <img src="Screenshots/Phase%204/Kali-nikto-results.png" alt="Kali Nikto Results">
- **DVWA SQL Injection:**<br>
  <img src="Screenshots/Phase%204/DVWA-sql-injection.png" alt="DVWA SQL Injection">
- **DVWA Command Injection:**<br>
  <img src="Screenshots/Phase%204/DVWA-command-injection.png" alt="DVWA Command Injection">
- **Splunk Post-Nikto &amp; Web Alerts:**<br>
  <img src="Screenshots/Phase%204/Splunk-post-nikto-alerts.png" alt="Splunk Post-Nikto Alerts">

</details>

<details>
<summary><strong>Scenario 3: `WS01` PowerShell &amp; Sysmon Correlation (3)</strong></summary>

- **`WS01` Encoded PowerShell Test (Part 1):**<br>
  <img src="Screenshots/Phase%204/WS01-powershell-script-1.png" alt="WS01 PowerShell Script 1">
- **`WS01` Outbound Connection Test (Part 2):**<br>
  <img src="Screenshots/Phase%204/WS01-powershell-script-2.png" alt="WS01 PowerShell Script 2">
- **Splunk Sysmon Event IDs 1, 3, and 11 Correlation:**<br>
  <img src="Screenshots/Phase%204/Splunk-post-powershell-scripts.png" alt="Splunk Post-PowerShell Alerts">

</details>
````
