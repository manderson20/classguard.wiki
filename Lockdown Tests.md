# Lockdown Tests

> **Category:** Classroom  
> **In-app location:** **Lockdown** (`/lockdown`)

> _Last reviewed **2026-09-29** · ClassGuard **v0.17.11**_

Locks selected students to a single test page — typically a Google Form — for the duration of a test, so they can't browse anywhere else.

**Starting a test.** On the **Active Lesson** page, select the students (or none for the whole class), click **Lockdown Test**, paste the test URL and optionally set a duration in minutes. Each student's device is pinned to that page: other tabs and windows are closed, new ones are closed as they open, and only the test page (plus the Google resources it needs) loads.

**What the teacher sees.** Every escape attempt — a new tab or window, switching tabs, closing the test tab, or switching to another app — is corrected where possible and logged live on the student's card, with a running count.

**Ending a test.** A lockdown ends when the teacher clicks **End** on the student's card, when its duration runs out, or from the district-wide **Lockdown Tests** page (active tests with time remaining and an **End Lockdown** button), which is also where to release a student if a lockdown needs to end early.

**Reliability.**
- If a device is offline when the time runs out, it releases the lock by itself at the end time and returns to normal filtering, rather than waiting to reconnect.
- If a Chromebook's lid is closed mid-test, the lock's protections resume when it wakes.

**Limits.** This is a *soft* lock enforced by the ClassGuard browser extension: it controls the browser, but it can't stop a student switching to another application — that is detected and reported instead. It applies to devices running the ClassGuard extension.

Independent of **Penalty Box** — this is a deliberate, time-boxed restriction for an assessment, not a disciplinary action.

---
_[[Home]] · [[🎓 Classroom|Home#classroom]] · ClassGuard Help Center_
