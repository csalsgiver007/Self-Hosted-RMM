# Self-Hosted NetLock RMM Deployment & Zero-Trust Hardening

![network-diagram](network-diagram.jpeg)
*Networking Topology*
* **Platform:** NetLock RMM v3.3.0.12b (Community Edition)
* **Hypervisor & OS:** Proxmox VE / Ubuntu 22.04 LTS (`10.40.40.31`)
* **Domain Scope:** `example.company.com`
* **Perimeter & Edge:** pfSense DMZ + Cloudflare Tunnel & Zero Trust

---

## 1. Project Summary

I built this project as in exercise in self hosting, network segmentation, Zero Trust edge routing / WAF, as well as the practicality of easy Desktop Remote Support and administration of friends, relatives, and associates, home computers and devices.This report documents the end-to-end engineering, deployment, and security hardening of a self-hosted Remote Monitoring and Management (RMM) infrastructure built for `example.company.com`.  

The completed environment hosts NetLock RMM v3.3.0.12b on a dedicated Ubuntu 22.04 LTS virtual machine inside an isolated DMZ subnet (`10.40.40.0/24`) on my home residential ISP connection. All external ingress is brokered exclusively through an outbound-only Cloudflare Tunnel (`cloudflared`) with zero inbound WAN firewall ports opened. Administrative console access is gated by Cloudflare Zero Trust Access requiring verified email identity and United States geolocation, while automated agent telemetry endpoints are shielded by custom Web Application Firewall (WAF) geo-blocking rules.

| Infrastructure Layer | Technology & Host Details | Operational & Security Function |
| :--- | :--- | :--- |
| **Network Perimeter** | pfSense Firewall, Dedicated DMZ VLAN (`10.40.40.0/24`) | Enforces strict east-west isolation via RFC1918 block rules and drops all unsolicited inbound WAN traffic. |
| **Virtualization & OS** | Proxmox VE VM (`10.40.40.31`), Ubuntu 22.04 LTS | Isolates RMM compute/RAM resources and supports quiescent hypervisor snapshots via `qemu-guest-agent`. |
| **Container & Proxy** | Docker Engine, Traefik v3, MySQL, NetLock v3.3.0.12b | Executes backend, SSR console, and database services under non-root UID/GID `1654:1654` with persistent storage. |
| **Zero-Trust Edge** | Cloudflare Tunnel, Zero Trust Access, Zone WAF | Routes `nl-webconsole`, `nl-backend`, and `nl-relay` over outbound encrypted tunnels with split-path security. |
| **Endpoint Agents** | Cross-platform binaries (Win, Linux, macOS x64/ARM64) | Delivers outbound telemetry, policy automation, remote shell, screen control, file transfer, and tray support. |

---

## 2. Architectural Strategy & Design Rationale

Every infrastructure decision was driven by the need to balance MSP operational responsiveness—such as persistent WebSocket streams for remote screen control and rapid binary installer distribution—against the high-value risk profile of an RMM control plane.

### DMZ VLAN Segmentation (`10.40.40.0/24`)
An RMM server exercises privileged system-level control over every enrolled client endpoint. Hosting the RMM stack on a shared internal LAN creates an unacceptable lateral-movement vector if an upstream software vulnerability is ever exploited. By placing the RMM host inside a dedicated DMZ Subnet with explicit RFC1918 destination block rules, the virtual machine has zero network reachability to internal management interfaces, hypervisors, or administrative workstations.

### Dedicated Virtual Machine Isolation (`10.40.40.31`)
NetLock RMM compiles and caches cross-platform agent installer binaries in memory and relies on low-latency WebSocket relays for interactive remote desktop and terminal sessions. Isolating the stack on its own Ubuntu 22.04 LTS virtual machine on Proxmox VE eliminates resource contention with unrelated workloads and enables atomic, host-level `vzdump` snapshot backups prior to upgrades or schema changes.

![proxvm](proxvm.png)

*Proxmox Ubuntu 22.04 Guest*

### Outbound-Only Cloudflare Tunnel vs. Traditional Port Forwarding
Exposing ports 80 and 443 directly on a WAN firewall reveals the origin public IP address to internet-wide vulnerability scanners and requires ongoing firewall NAT maintenance. Using an outbound-initiated `cloudflared` tunnel eliminates every inbound WAN firewall rule, masks origin IP addressing behind Cloudflare's edge network, and terminates TLS cleanly without exposing internal reverse proxy ports.

### Split-Path Edge Security (Human Console vs. Agent Telemetry)
Human administrators and autonomous endpoint binaries require fundamentally different edge authentication mechanisms. Placing interactive Zero Trust authentication (One-time PIN) in front of `nl-webconsole.example.company.com` stops unauthorized human visitors before requests ever reach Traefik. Conversely, `nl-backend.example.company.com` and `nl-relay.example.company.com` cannot be placed behind login screens or browser JavaScript challenges without breaking automated agent check-ins; those endpoints are instead protected by country-level WAF Block rules that allow legitimate US-based binary traffic to pass uninterrupted.

![cloudflare-tunnel](cloudflare-tunnel.png)

*Cloudflare Tunnel (cloudflared service)*

<br>

---

## 3. Step-by-Step Implementation & Configuration

### Phase 1: DMZ Network Segmentation & VM Provisioning
1. **DMZ Interface & Firewall Rules:** Configured a dedicated DMZ interface on pfSense firewall assigned to `10.40.40.0/24`. Authored firewall rules explicitly blocking outbound traffic from the DMZ to all RFC1918 private address space aliases while permitting outbound DNS, NTP, and HTTPS/QUIC connectivity for OS package updates, container registry pulls, and Cloudflare Tunnel establishment.
2. **Temporary Bootstrap Access Control:** During initial provisioning, added a temporary static route (`10.40.40.0`) and firewall pass rule so SSH administration could be performed locally from the management workstation, scheduling immediate removal once Cloudflare Tunnel ingress was verified.
3. **Ubuntu 22.04 LTS Virtual Machine Setup:** Deployed a clean Ubuntu 22.04 LTS guest at `10.40.40.31` on Proxmox VE, enabled `qemu-guest-agent` for clean filesystem quiescing during hypervisor snapshots, installed Docker Engine alongside the Docker Compose plugin, and staged the runtime directory structure under `/home/netlock`.

### Phase 2: Containerized NetLock RMM & Traefik Stack
1. **Multi-Container Stack Initialization:** Deployed the NetLock RMM v3.3.0.12b Docker Compose environment comprising the NetLock Server (backend API, agent communication, update service, and remote relay roles), the Server-Side Rendered (SSR) Web Console, a dedicated MySQL database container, and Traefik v3 as the internal reverse proxy.
2. **Traefik Proxy & Stream Timeout Tuning:** Configured Traefik routing rules to forward client headers unmodified and extended `respondingTimeouts.readTimeout` to `24h`. Increasing the idle read timeout prevents Traefik's default 60-second threshold from terminating large agent package downloads or long-running remote shell and screen-sharing WebSocket streams.
3. **Least-Privilege Runtime Ownership:** Aligned host bind-mounted configuration and persistent storage directories to non-root UID/GID `1654:1654` and restricted environment files containing database credentials and tunnel tokens to `root:root` with `chmod 600`.

### Phase 3: Multi-Tenant RBAC, Policies & Endpoint Onboarding
1. **Tenant & Administrative Hierarchy:** Accessed `https://nl-webconsole.example.company.com`, completed the initial platform bootstrap pointing endpoint agents to `https://nl-backend.example.company.com`, provisioned a dedicated administrative account, and structured the organizational tree (`Company tenant → main location → Default Group`).
2. **Policy Authoring & Automation Binding:** Created `Default Policy` under Policies, explicitly enabling Remote Control (screen sharing), Remote Shell, File Browser, Task Manager, and the white-label system tray support tool branded for `example.company.com` (providing end-user support ticket submission and live chat intake). Configured an Automation rule targeting the tenant and main location so all enrolled devices inherit the policy automatically.
3. **Cross-Platform Installer Verification & Test Enrollment:** Verified that all six 1-click platform installer packages (`win-x64`, `win-arm64`, `linux-x64`, `linux-arm64`, `osx-x64`, `osx-arm64`) compiled to `Ready` status. Executed the Windows x64 installer on test workstation `DESKTOP-*****`, authorized the pending device under `Devices → Unauthorized`, and validated real-time telemetry, interactive remote shell execution, and remote screen control.

![deployment-agents](deployment-agents.png)
*Deployment Agents (Installers, Scripts, Copy-Commands)*

<br>

![authorized-devices](authorized-devices.png)
*Devices*

### Phase 4: Cloudflare Tunnel, Zero Trust Access & Perimeter Sealing
1. **Cloudflare Tunnel Public Hostname Routing:** Mapped `nl-webconsole.example.company.com`, `nl-backend.example.company.com`, and `nl-relay.example.company.com` inside the Cloudflare Zero Trust tunnel configuration to internal Traefik endpoints, setting the default catch-all rule to `http_status: 404` so unmapped hostnames are rejected immediately at the edge.
2. **Zero Trust Access Gate on `nl-webconsole.company.com`:**
   * Created a self-hosted Access application protecting `nl-webconsole.example.company.com` with browser-based SSH/VNC rendering disabled, automatic `cloudflared` origin JWT verification enabled, and a 24-hour session duration to prevent mid-session token expiration during remote support work.
   * Authored an Allow policy combining an **Include (OR)** rule for the authorized administrator email address with a **Require (AND)** rule for `Country: United States`, restricting authentication strictly to Cloudflare's instant One-time PIN (OTP) provider.

   ![zero-trust-gate](zero-trust-gate.png)
   *Cloudflare Zero-Trust Gate to Web Console*

3. **Zone WAF Geo-Fencing on `nl-backend` & `nl-relay`:** Created a custom Cloudflare WAF rule targeting `nl-backend.company.com` and `nl-relay.company.com` that executes a hard **Block** action for any request originating outside the United States, avoiding JavaScript or Managed Challenges that would break non-browser agent binaries.

   ![geofence-WAF](geofence-WAF.png)
   *GeoFence-WAF Rule for Backend*
4. **Final Perimeter Sealing & Backup Automation:** Removed temporary deployment scripts (`/tmp/install.sh`) and static workstation routes (`route delete 10.40.40.0`), re-enabled pfSense RFC1918 DMZ isolation rules, removed temporary WAN firewall rules, and scheduled nightly MySQL database dumps paired with automated Proxmox `vzdump` VM snapshots.

---

## 4. Technical Challenges Overcome

Several configuration and platform-specific edge cases surfaced during deployment and hardening. Each issue was diagnosed at the container, database, or policy layer and permanently resolved.

| Challenge Encountered | Root Cause Analysis | Engineering Resolution |
| :--- | :--- | :--- |
| **Container Startup & Volume Permission Errors** | NetLock RMM v3.3.0.12b runs server and web console processes under unprivileged UID/GID `1654:1654`, whereas host bind-mounted directories were initially created under `root:root`. | Recursively updated host volume ownership to `1654:1654` and isolated secret environment files with `chmod 600` so containers start cleanly without root privileges. |
| **Stalled Agent Builds & NULL Database State** | Following initial container bootstrap, agent installer builds remained stalled because `files_api_key` and `public_console_url` were `NULL` in the MySQL `settings` table, preventing the internal File Server from authenticating against the backend. | Generated a cryptographically random API key, updated the MySQL `settings` record directly with the API key and public console URL, and restarted the stack—immediately bringing all six platform builds to `Ready`. |
| **"No Policy Assigned" Blocking Remote Tools** | NetLock disables remote shell, screen control, and file browsing by default until explicitly enabled in a policy, and v3.3.0.12b assigns policies through global defaults or Automations rather than a direct dropdown on the tenant edit page. | Enabled the required remote modules inside `Default Policy`, bound policy assignment via Automations for the tenant and main location, and forced an endpoint sync to unlock all remote management features. |


> **Operational Verification Summary:** Post-hardening validation confirmed that unauthenticated requests to `https://nl-webconsole.example.company.com` are intercepted at the Cloudflare edge by the Zero Trust email PIN prompt, non-US probes against `nl-backend.example.company.com` and `nl-relay.company.com` are dropped by the zone WAF, internal east-west traffic from `10.40.40.31` to RFC1918 subnets is blocked by pfSense, and test endpoint `DESKTOP-******` maintains persistent telemetry, remote shell, and screen control connectivity.

![endpoint-tools](endpoint-tools.png)
*Remote Endpoint Administration Tools*
<br>
<br>

![dashboard](dashboard.png)
*RMM Dashboard*
