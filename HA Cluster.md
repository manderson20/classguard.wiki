# HA Cluster

> **Category:** System  
> **In-app location:** **Admin ▸ HA** (`/admin/ha`)

> _Last reviewed **2026-09-29** · ClassGuard **v0.17.11**_

Multi-server cluster management — node list, VRRP role (MASTER/BACKUP), the shared floating IP, database replication lag, and scheduling a version update to push out to other nodes.

**Filtering on every node.** Each node answers DNS from its own local cache, and every node, standby included, keeps that cache filled — shortly after it starts and every 10 minutes afterwards:
- **Website categories** and **local DNS records** are rebuilt from the node's replicated database, so they match the primary.
- **Blocklists** are downloaded by each node from their sources: a missing list is fetched at startup, and all lists refresh on the regular blocklist schedule. A standby's copy can briefly lag the primary's after a list changes, and refreshing it needs internet access to the list sources.

Failover uses `nopreempt`: once a backup node takes MASTER during a failover, a returning primary does **not** automatically reclaim the role just because it has a higher priority. Reclaiming MASTER requires an uncontested election window, not merely being back online — this was the cause of a real ~15-minute VIP role-flip incident, not a bug.

---
_[[Home]] · [[⚙️ System|Home#system]] · ClassGuard Help Center_
