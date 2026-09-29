# Penalty Box

> **Category:** Classroom  
> **In-app location:** **Penalty-box** (`/penalty-box`)

> _Last reviewed **2026-09-29** · ClassGuard **v0.17.12**_

Penalty Box blocks a student's web browsing until someone releases them. It's a behavioral step, separate from the test lock in **Lockdown Tests**.

**What the student experiences.**
- Every website is blocked. The student sees a page titled **Your Internet Access Is Restricted** that tells them to see their teacher.
- Google sign-in pages still work, so the student can still sign in to their account.
- The ClassGuard browser extension shows the student's status as **Restricted**.

**Restricting a student.**
- Open a class from **My Classes**, or go to the live class view, and click **Restrict** next to the student. It takes effect within moments. You can only restrict students in your own classes.
- There's no timer and no reason to fill in. The student stays restricted, across class periods and days, until someone releases them.

**Releasing a student.**
- Click **Release** next to the student on the class page or live class view (restricted students show **Restricted**), or on the **Penalty Box** page. Their normal filtering comes back right away.

**What the page shows.**
- Every student who is currently restricted, with how long ago they were restricted and by whom. The list refreshes every 30 seconds.
- **Allow site…** asks an admin to let the student reach one site while they're restricted. Enter a **Domain or URL** (a full web address is reduced to its site) and an optional **Reason**, then click **Submit request**. It appears in the admins' **Unblock Requests** queue tagged **Penalty Box**; once an admin approves it, the student can reach that site until they're released. A later restriction starts without it. Only one request per site can be waiting for a given student.

**Who can see whom.**
- Teachers see restricted students who are enrolled in any of their classes, including students another teacher or an admin restricted. Teachers can release those students.
- Admins can see and release every restricted student.

**Tests and class sessions.**
- A **Lockdown Tests** test lock takes priority over the Penalty Box. During the test the student can reach the test page. When the test ends, the Penalty Box restriction applies again.
- The Penalty Box takes priority over a class in **Focus** mode: a restricted student stays restricted during Focus classes too, and can't reach the class's allowed sites unless an admin approved them through **Allow site…**.

---
_[[Home]] · [[🎓 Classroom|Home#classroom]] · ClassGuard Help Center_
