# Blocklists

> **Category:** Policies & Safety  
> **In-app location:** **Admin ▸ Blocklists** (`/admin/blocklists`)

> _Last reviewed **2026-09-29** · ClassGuard **v0.17.11**_

URL-based domain blocklists (e.g. Steven Black hosts, OISD) — large third-party lists of known-bad domains (ads, malware, adult-content aggregators) refreshed on a schedule, layered on top of your own Categories and Policies rules.

**Formats.** Pick the list's format when adding a source (it can be changed later):
- **Plain domain list** — one domain per line.
- **Hosts file** — `0.0.0.0 example.com`.
- **Dnsmasq** — `address=/example.com/`.
- **URL patterns** — entries such as `*.example.com/` or full URLs. DNS filtering works on whole hostnames, so entries limited to a specific path are skipped rather than blocking the entire site.

Domains are de-duplicated when a list is imported, so the domain count shown matches what is actually enforced.

These exist for bulk coverage you don't want to maintain by hand; for anything specific to your district, use Categories or a per-policy exception instead.

---
_[[Home]] · [[🛡️ Policies & Safety|Home#policies--safety]] · ClassGuard Help Center_
