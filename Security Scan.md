# Security Scan

> **Category:** System  
> **In-app location:** **Admin ▸ Security-scan** (`/admin/security-scan`)

Runs `npm audit` against the backend's own dependency tree and surfaces anything with a known CVE, so a vulnerable dependency doesn't sit unnoticed for months.

Known gap: frontend build-tooling dependencies (e.g. Vite/esbuild, which only run at build time and are never shipped to a browser) aren't covered by this scan yet. That's a tracked limitation, not something silently ignored.

---
_[[Home]] · [[⚙️ System|Home#system]] · ClassGuard Help Center_
