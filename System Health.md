# System Health

> **Category:** System  
> **In-app location:** **Admin ▸ System-health** (`/admin/system-health`)

> _Last reviewed **2026-06-25** · ClassGuard **v0.13.1**_

Live status and version for every service ClassGuard depends on (Postgres, Redis, the DNS engine, etc.), pinned to what's actually running right now — not what's supposed to be running.

Check this page (and HA Cluster's per-node version) before assuming a "Degraded" indicator elsewhere is real. Dashboard's own System banner has had a real bug before where it showed red for a routing reason that had nothing to do with actual backend health.

---
_[[Home]] · [[⚙️ System|Home#system]] · ClassGuard Help Center_
