# Backup & Restore

> **Category:** System  
> **In-app location:** **Admin ▸ Backup** (`/admin/backup`)

> _Last reviewed **2026-07-28** · ClassGuard **v0.17.0**_

Encrypted export and import of the full system configuration, for migrating to new hardware or recovering from a lost server.

**Manual export** downloads an encrypted `.cgbk` file protected by a passphrase you choose. There is no way to recover the file without that passphrase.

**Scheduled backups** (superadmin-only) run automatically on the primary server — daily or weekly at a configured time — and old files are pruned to a configurable keep-N retention. Set the encryption passphrase and schedule in the Scheduled Backups section; the file table lets you download or delete stored backups, and **Back Up Now** creates one on demand. Scheduled files always include the server identity keys, so a restore from one is complete — and for the same reason, access to them is superadmin-only. Backups are stored on the server itself: download copies somewhere safe regularly, since a backup that only exists on the machine it's meant to rebuild won't survive losing that machine.

Restore is **fresh-server-only by design** — it's meant for standing up a replacement server, not for merging or rolling back state on a server that's already running and actively in use.

---
_[[Home]] · [[⚙️ System|Home#system]] · ClassGuard Help Center_
