# Lost Mode

> **Category:** System  
> **In-app location:** **Admin ▸ Lost-mode** (`/admin/lost-mode`)

> _Last reviewed **2026-06-25** · ClassGuard **v0.13.1**_

Find and lock a lost or stolen Chromebook via the Google Admin SDK — disable or re-enable it remotely, and see its last known network info (access point/SSID) if it has one, via the same data Network Infra uses.

Two real limits worth knowing before relying on this:
- **No GPS or geolocation data** is exposed for ChromeOS devices by any Google API — this can tell you the last AP it was seen on, not a location on a map.
- The **lock-screen message is a single static, domain-wide setting**, configured once in Google Admin Console — this page can't customize the message per incident.

---
_[[Home]] · [[⚙️ System|Home#system]] · ClassGuard Help Center_
