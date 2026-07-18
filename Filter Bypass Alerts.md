# Filter Bypass Alerts

> **Category:** Policies & Safety  
> **In-app location:** **Admin ▸ Filter-bypass** (`/admin/filter-bypass`)

> _Last reviewed **2026-06-25** · ClassGuard **v0.13.1**_

Detects a Chromebook on school WiFi that's generating **zero traffic through ClassGuard's own DNS filter** — the signature of a student having routed around the content filter entirely (switched DNS servers, tunneled, etc.). This check is independent of the Chrome extension, so it still catches a bypass even if the extension itself has been disabled.

Automatically excludes:
- Shared/kiosk/cart accounts (any "assigned" account mapped to more than one device)
- Staff accounts (only `role = 'student'` is checked)
- Devices not currently on school WiFi at all (there's nothing to observe on a network the system never sees)

Only runs during a configurable **active-hours window** (default weekdays 7am–4pm, editable right on this page) to avoid false positives from idle overnight/weekend devices. Requires two consecutive detections roughly 15 minutes apart before actually alerting.

---
_[[Home]] · [[🛡️ Policies & Safety|Home#policies--safety]] · ClassGuard Help Center_
