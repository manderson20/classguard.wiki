# ClassGuard Help Center

Welcome to the ClassGuard wiki — the documentation home for administrators, teachers, and contributors. These guides mirror the in-app **Help Center**; each page notes the in-app location it documents and when it was last reviewed.

> New here? Start with **[[Dashboard]]**, then browse by area. Operations and contributor docs are in the sidebar under **Operations**; page freshness is on **[[Doc Status]]**.


## 📊 Overview

- **[[Dashboard]]** — The landing page after logging in as an admin.
- **[[Screen Time]]** — Aggregated device and browser activity duration per student.
- **[[Staff Analytics]]** — Teacher usage and classroom activity over the last 30 days — which teachers are actively running lessons, using Lockd…
- **[[Users]]** — The full directory of every account in ClassGuard — students, teachers, admins, and superadmins.

## 🎓 Classroom

- **[[Lockdown Tests]]** — Locks selected students to a single test page — typically a Google Form — for the duration of a test, so they can't b…
- **[[My Classes]]** — Your classes and live class sessions: start a class, see what students are browsing, restrict or lock their browsers,…
- **[[My Filters]]** — My Filters is where you save lists of allowed websites for Focus mode.
- **[[Penalty Box]]** — Penalty Box blocks a student's web browsing until someone releases them.
- **[[Phone Directory]]** — A searchable list of staff phone extensions, so you can look up a colleague, classroom or office without leaving Clas…

## 🛡️ Policies & Safety

- **[[AI Classifier]]** — Classifies websites as educational, time-wasting, or productive using an AI model, to help populate Categories withou…
- **[[Blocklists]]** — URL-based domain blocklists (e.g. Steven Black hosts, OISD) — large third-party lists of known-bad domains (ads, malw…
- **[[Browser History]]** — Persisted page navigations reported by the Chrome extension — the raw per-student browsing trail, independent of whet…
- **[[Categories]]** — Website taxonomy for DNS filtering — block, allow, or monitor by category per policy.
- **[[Chat Audit]]** — Every message exchanged between staff and students in the in-app chat feature — including ones a participant later de…
- **[[Device View Audit]]** — Every time an admin viewed a student's live browser feed or screenshots — append-only by design.
- **[[Filter Bypass Alerts]]** — Detects a Chromebook on school WiFi that's generating zero traffic through ClassGuard's own DNS filter — the signatur…
- **[[Filter Simulator]]** — Answers "would this URL be blocked for this student, right now" without visiting the site or waiting for a real query…
- **[[Groups]]** — Named collections of students or devices — e.g. "Elementary," "Staff Laptops," "9th Grade" — that Policies, Blocklist…
- **[[Impersonation Audit]]** — Every "View as this teacher" session — who started it, every change made while it was active, and when it ended.
- **[[Policies]]** — The actual content-filtering rule sets — what's allowed, blocked, or time-limited, and for whom.
- **[[Safety Alerts]]** — Configures who gets emailed (and paged in-app, via the red banner) when a safety event is flagged in Screenshots abov…
- **[[Screenshots]]** — Safety evidence — keyword matches, proactive (non-text) risk-based captures, and teacher-requested captures — each sc…
- **[[Unblock Requests]]** — Students and staff can request access to a blocked site directly from the block page.

## 🌐 DNS & Network

- **[[DHCP]]** — ISC Kea integration — subnets, reservations, and active leases exactly as Kea itself currently sees them.
- **[[DNS Logs]]** — The raw per-query log of everything ClassGuard's DNS resolver has seen — every domain, every device, the allow/block …
- **[[DNS Records]]** — Custom DNS records that ClassGuard's resolver answers directly — internal hostnames, overrides, and similar entries.
- **[[DNS Stats]]** — Aggregated, pre-computed rollups of DNS Logs via a TimescaleDB continuous aggregate — trend lines and top-domain/cate…
- **[[IPAM]]** — Full IP address management — Subnets, VLANs, VRFs, Sections, BGP, NAT, Locations, Multicast, plus a subnet Calculator…
- **[[Network Infra]]** — Unified client view across UniFi, Meraki, Aruba, and Ruckus — every known device's access point, switch, and port, no…
- **[[Network Tools]]** — Ping, traceroute, and outbound public IP — run directly from whichever node is actually serving your request, not fro…
- **[[Phone System]]** — Manages the district's phone numbers and extensions, including bulk import via an Excel template.
- **[[RADIUS / NAC|RADIUS NAC]]** — FreeRADIUS integration for WiFi authentication and network access control — which device or user is allowed onto whic…

## ⚙️ System

- **[[Backup & Restore|Backup and Restore]]** — Encrypted export and import of the full system configuration, for migrating to new hardware or recovering from a lost…
- **[[Bell Schedule]]** — Defines the school day's period times, so other features can eventually reason about "is this 3rd period right now" r…
- **[[HA Cluster]]** — Multi-server cluster management — node list, VRRP role (MASTER/BACKUP), the shared floating IP, database replication …
- **[[Integrations]]** — Connect external systems — MDM, helpdesk, inventory, and IP management.
- **[[IPv6]]** — For districts whose ISP doesn't offer native IPv6 — provides IPv6 connectivity via tunneling rather than requiring na…
- **[[Lost Mode]]** — Find and lock a lost or stolen Chromebook via the Google Admin SDK — disable or re-enable it remotely, and see its la…
- **[[NTP]]** — Time synchronization status for every configured NTP server, plus visibility into which devices on the network are ac…
- **[[Reports]]** — On-demand PDF reports for things that aren't just live filtering data — currently IPAM utilization, DNS filtering sum…
- **[[Roles & Permissions|Roles and Permissions]]** — Defines exactly which permission keys (Policies, Screenshots, Backup & Restore, etc.) a given admin has, layered on t…
- **[[Roster Sync]]** — Auto-populates classes and rosters from Google Classroom, or your SIS via OneRoster, instead of building class lists …
- **[[Security Scan]]** — Runs npm audit against the backend's own dependency tree and surfaces anything with a known CVE, so a vulnerable depe…
- **[[Settings]]** — District-wide configuration that doesn't have its own dedicated page — branding, the school name shown on the block p…
- **[[System Health]]** — Live status and version for every service ClassGuard depends on (Postgres, Redis, the DNS engine, etc.), pinned to wh…
- **[[VPN]]** — Self-hosted IKEv2 VPN over the VRRP floating IP, for remote access into the district network.

## 🔗 In-app page reference

Every admin page links to its help article. This table maps the in-app path to its wiki page.

| In-app location | Path | Wiki page |
|---|---|---|
| Admin | `/admin` | [[Dashboard]] |
| Admin ▸ AI | `/admin/ai` | [[AI Classifier]] |
| Admin ▸ Backup | `/admin/backup` | [[Backup & Restore|Backup and Restore]] |
| Admin ▸ Bell-schedule | `/admin/bell-schedule` | [[Bell Schedule]] |
| Admin ▸ Blocklists | `/admin/blocklists` | [[Blocklists]] |
| Admin ▸ Browser-history | `/admin/browser-history` | [[Browser History]] |
| Admin ▸ Categories | `/admin/categories` | [[Categories]] |
| Admin ▸ Chat | `/admin/chat` | [[Chat Audit]] |
| Admin ▸ Custom-roles | `/admin/custom-roles` | [[Roles & Permissions|Roles and Permissions]] |
| Admin ▸ Device-view-audit | `/admin/device-view-audit` | [[Device View Audit]] |
| Admin ▸ Dhcp | `/admin/dhcp` | [[DHCP]] |
| Admin ▸ DNS ▸ Logs | `/admin/dns/logs` | [[DNS Logs]] |
| Admin ▸ DNS ▸ Records | `/admin/dns/records` | [[DNS Records]] |
| Admin ▸ DNS ▸ Stats | `/admin/dns/stats` | [[DNS Stats]] |
| Admin ▸ Filter-bypass | `/admin/filter-bypass` | [[Filter Bypass Alerts]] |
| Admin ▸ Groups | `/admin/groups` | [[Groups]] |
| Admin ▸ HA | `/admin/ha` | [[HA Cluster]] |
| Admin ▸ Impersonation-audit | `/admin/impersonation-audit` | [[Impersonation Audit]] |
| Admin ▸ Integrations | `/admin/integrations` | [[Integrations]] |
| Admin ▸ IPAM | `/admin/ipam` | [[IPAM]] |
| Admin ▸ IPv6 | `/admin/ipv6` | [[IPv6]] |
| Admin ▸ Lost-mode | `/admin/lost-mode` | [[Lost Mode]] |
| Admin ▸ Network | `/admin/network` | [[Network Infra]] |
| Admin ▸ Network-tools | `/admin/network-tools` | [[Network Tools]] |
| Admin ▸ NTP | `/admin/ntp` | [[NTP]] |
| Admin ▸ Phones | `/admin/phones` | [[Phone System]] |
| Admin ▸ Policies | `/admin/policies` | [[Policies]] |
| Admin ▸ Policy-simulator | `/admin/policy-simulator` | [[Filter Simulator]] |
| Admin ▸ RADIUS | `/admin/radius` | [[RADIUS / NAC|RADIUS NAC]] |
| Admin ▸ Reports | `/admin/reports` | [[Reports]] |
| Admin ▸ Roster | `/admin/roster` | [[Roster Sync]] |
| Admin ▸ Safety-alerts | `/admin/safety-alerts` | [[Safety Alerts]] |
| Admin ▸ Screen-time | `/admin/screen-time` | [[Screen Time]] |
| Admin ▸ Screenshots | `/admin/screenshots` | [[Screenshots]] |
| Admin ▸ Security-scan | `/admin/security-scan` | [[Security Scan]] |
| Admin ▸ Settings | `/admin/settings` | [[Settings]] |
| Admin ▸ Staff-analytics | `/admin/staff-analytics` | [[Staff Analytics]] |
| Admin ▸ System-health | `/admin/system-health` | [[System Health]] |
| Admin ▸ Unblock-requests | `/admin/unblock-requests` | [[Unblock Requests]] |
| Admin ▸ Users | `/admin/users` | [[Users]] |
| Admin ▸ VPN | `/admin/vpn` | [[VPN]] |
| Classes | `/classes` | [[My Classes]] |
| Filters | `/filters` | [[My Filters]] |
| Lockdown | `/lockdown` | [[Lockdown Tests]] |
| Penalty-box | `/penalty-box` | [[Penalty Box]] |
| Phone-directory | `/phone-directory` | [[Phone Directory]] |
