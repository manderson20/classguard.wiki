# DNS Logs

> **Category:** DNS & Network  
> **In-app location:** **Admin ▸ DNS ▸ Logs** (`/admin/dns/logs`)

> _Last reviewed **2026-06-25** · ClassGuard **v0.13.1**_

The raw per-query log of everything ClassGuard's DNS resolver has seen — every domain, every device, the allow/block decision, and why. Backed by TimescaleDB to handle high query volume (4M+ queries/day).

This is the most granular, lowest-level record in the system. Browser History, Filter Bypass Alerts, and several Reports are all effectively built on top of what this table captures.

---
_[[Home]] · [[🌐 DNS & Network|Home#dns--network]] · ClassGuard Help Center_
