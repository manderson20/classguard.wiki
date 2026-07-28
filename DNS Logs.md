# DNS Logs

> **Category:** DNS & Network  
> **In-app location:** **Admin ▸ DNS ▸ Logs** (`/admin/dns/logs`)

> _Last reviewed **2026-07-28** · ClassGuard **v0.17.0**_

The raw per-query log of everything ClassGuard's DNS resolver has seen — every domain, every device, the allow/block decision, and why. Backed by TimescaleDB to handle high query volume (4M+ queries/day).

This is the most granular, lowest-level record in the system. Browser History, Filter Bypass Alerts, and several Reports are all effectively built on top of what this table captures.

**Retention:** entries older than the retention window (the browsing-log retention setting under **Settings**) are pruned automatically each night. Unset or `0` keeps logs forever.

---
_[[Home]] · [[🌐 DNS & Network|Home#dns--network]] · ClassGuard Help Center_
