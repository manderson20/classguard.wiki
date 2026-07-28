# Browser History

> **Category:** Policies & Safety  
> **In-app location:** **Admin ▸ Browser-history** (`/admin/browser-history`)

> _Last reviewed **2026-07-28** · ClassGuard **v0.17.0**_

Persisted page navigations reported by the Chrome extension — the raw per-student browsing trail, independent of whether anything was ever blocked or flagged.

Use this for "what did this student actually visit" look-backs. Use **DNS Logs** instead for "what did this network resolve" — DNS Logs also covers non-Chrome traffic and devices the extension isn't running on, which this page can't see at all.

**Retention:** page-visit history follows the same browsing-log retention setting as DNS logs (under **Settings**) and is pruned nightly past the configured window. Unset or `0` keeps history forever.

---
_[[Home]] · [[🛡️ Policies & Safety|Home#policies--safety]] · ClassGuard Help Center_
