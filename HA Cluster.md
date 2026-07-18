# HA Cluster

> **Category:** System  
> **In-app location:** **Admin ▸ HA** (`/admin/ha`)

> _Last reviewed **2026-06-25** · ClassGuard **v0.13.1**_

Multi-server cluster management — node list, VRRP role (MASTER/BACKUP), the shared floating IP, database replication lag, and scheduling a version update to push out to other nodes.

Failover uses `nopreempt`: once a backup node takes MASTER during a failover, a returning primary does **not** automatically reclaim the role just because it has a higher priority. Reclaiming MASTER requires an uncontested election window, not merely being back online — this was the cause of a real ~15-minute VIP role-flip incident, not a bug.

---
_[[Home]] · [[⚙️ System|Home#system]] · ClassGuard Help Center_
