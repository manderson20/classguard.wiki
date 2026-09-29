# Penalty Box

> **Category:** Classroom  
> **In-app location:** **Penalty-box** (`/penalty-box`)

> _Last reviewed **2026-09-29** · ClassGuard **v0.17.11**_

Penalty Box blocks a student's web browsing until someone releases them. It's a behavioral step, separate from the test lock in **Lockdown Tests**.

**What the student experiences.**
- Every website is blocked. The student sees a page titled **Your Internet Access Is Restricted** that tells them to see their teacher.
- Google sign-in pages still work, so the student can still sign in to their account.
- The ClassGuard browser extension shows the student's status as **Restricted**.

**Restricting a student.**
- Open a class from **My Classes**, or go to the live class view, and click **Restrict** next to the student. It takes effect within moments.
- There's no timer and no reason to fill in. The student stays restricted, across class periods and days, until someone releases them.

**Releasing a student.**
- Open **Penalty Box** and click **Release** next to the student. Their normal filtering comes back right away.

**What the page shows.**
- Every student who is currently restricted, with how long ago they were restricted and by whom. The list refreshes every 30 seconds.
- **Allow site…** asks an admin to let the student reach one site. Enter a **Domain or URL** and an optional **Reason**, then click **Submit request**. The request is recorded in the admins' **Unblock Requests** queue for review; it doesn't change what the student can reach. Only one request per site can be waiting for a given student.

**Who can see whom.**
- Teachers see restricted students who are enrolled in any of their classes, including students another teacher or an admin restricted. Teachers can release those students.
- Admins can see and release every restricted student.

**Tests and class sessions.**
- A **Lockdown Tests** test lock takes priority over the Penalty Box. During the test the student can reach the test page. When the test ends, the Penalty Box restriction applies again.
- A class in **Focus** mode also takes priority. While the class is in Focus, a restricted student can reach the class's allowed sites like everyone else. The Penalty Box applies during **Monitor only** classes and outside class time.

---
_[[Home]] · [[🎓 Classroom|Home#classroom]] · ClassGuard Help Center_
