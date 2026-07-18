# Integrations

> **Category:** System  
> **In-app location:** **Admin ▸ Integrations** (`/admin/integrations`)

> _Last reviewed **2026-06-25** · ClassGuard **v0.13.1**_

Connect external systems — MDM, helpdesk, inventory, and IP management.

All credentials configured here live in the database and are editable from this UI, never in a `.env` file — specifically so they can be rotated by an admin without a deploy, and so a dedicated scoped service account can be swapped in over a personal one.

This is also where Google Workspace domain-wide delegation, Mosyle, and Snipe-IT are connected. Most device-facing features elsewhere (Lost Mode, the device matching behind Network Infra and Filter Bypass Alerts) depend on at least one of these being configured here first.

---
_[[Home]] · [[⚙️ System|Home#system]] · ClassGuard Help Center_
