# Dashboard

> **Category:** Overview  
> **In-app location:** **Admin** (`/admin`)

> _Last reviewed **2026-06-25** · ClassGuard **v0.13.1**_

The landing page after logging in as an admin.

- **System status** — live backend health, which node you're on, and its version. Auto-refreshes every 60 seconds.
- **DNS stats** — total/allowed/blocked queries for the last 24 hours, plus a trend chart.

If System ever shows anything other than green "All systems operational," check **System Health** and **HA Cluster** before assuming the worst — that banner has had at least one real bug where it showed red while everything was actually fine (a routing gap meant the browser's health check never reached the backend over HTTPS).

---
_[[Home]] · [[📊 Overview|Home#overview]] · ClassGuard Help Center_
