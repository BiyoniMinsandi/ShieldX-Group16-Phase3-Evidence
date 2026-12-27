# Reviews and comments of the pull requests (exported from the GitHub API)

Review text is copied exactly as written on GitHub. Fix pull requests (action plan) first, then the control pull requests.

## Fix pull requests (action plan)

### PR #6: R4: do not log login codes in production (CWE-532)

Author: Sansiluni (R4). Items: CR-02. Merge commit: `5805893`.

**Review: APPROVED** by Minsandi (R1, leader), 2026-12-24 15:37 UTC

> Approved. Fixes CR-02 (CWE-532): admin MFA codes and phone OTPs are no longer printed to the server console in production; development still prints them. Tested on a local merge with main and a separate test database: type check, tests (R2 7/7, R3 33/33, R5 11/11) and build pass; production run printed 0 code lines. Lint could not run because of an existing ESLint/eslint-config-next version mismatch on main (not caused by this PR); recorded as a new finding.

### PR #8: Implement booking enhancements and validation tests

Author: Imasha (R5). Items: CR-26, CR-28, CR-29. Merge commit: `a10e6d2`.

**Review: APPROVED** by Minsandi (R1, leader), 2026-12-26 08:37 UTC

> Approved. Fixes CR-26 (expired, inactive or used-up coupons are rejected and a coupon use is claimed in one atomic update), CR-28 (room rows are locked and overlaps checked inside one transaction, so a second overlapping booking gets HTTP 409) and CR-29 (unfinished PayHere uploads are capped and no longer block a signed notice). The duplicate CR-27 date and guest checks were removed; validation stays in validateBookingInput. lib/validation.ts (R3's file) gets one extra check that rejects an explicitly blank coupon code, related to CR-26; Rooma (R3, owner of lib/validation.ts) has confirmed this change is okay. Tested on a local merge with main and a separate test database: before the fix an expired 50% coupon gave the discount and two overlapping bookings were both saved; after it the expired coupon returns 400, a valid coupon still works, overlapping bookings give one 200 and one 409, and a signed notice is processed with 12 unfinished uploads waiting (503 before). Type check, tests (R2 7/7, R3 33/33, R5 12/12, R5 booking validation 24/24) and build pass. Lint could not run because of the existing ESLint/eslint-config-next version mismatch on main (not caused by this PR).

### PR #14: R2: fixes from action plan

Author: Sandanima (R2). Items: SAST-07, CR-09. Merge commit: `8a784e4`.

**Review: APPROVED** by Minsandi (R1, leader), 2026-12-24 16:43 UTC

> Approved. Fixes SAST-07 (S7773: new Date(NaN) replaced with Number.NaN) and CR-09 (CWE-20: server-side limits of 100 characters for the transaction reference and 1,000 for notes). Note: the PR description's AP-07 and AP-18 are SAST-07 and CR-09 in the action plan register. Tested on a local merge with main and a separate test database: before the fix a 101/1,001-character receipt was accepted (HTTP 200); after it, over-length input returns HTTP 400 and is not saved, while normal input and values at the limits are accepted (HTTP 200). Type check, tests (R2 7/7, R3 33/33, R5 11/11) and build pass. Lint could not run because of the existing ESLint/eslint-config-next version mismatch on main (not caused by this PR).

### PR #19: R3: fixes from action plan

Author: Perera (R3). Items: SAST-10, CR-17, DAST-04, DAST-05, DAST-06. Merge commit: `46ff820`.

**Review: APPROVED** by Minsandi (R1, leader), 2026-12-24 18:15 UTC

> Approved. Fixes SAST-10 (S3516: one return in logValidationFailure), CR-17 (empty phone stored as null), DAST-04 (Permissions-Policy), DAST-05 (COOP and CORP same-origin, also on /api responses; COEP intentionally left out) and DAST-06 (X-Powered-By removed). Not in this PR: DAST-14 (worker-src in the CSP), DAST-16 (strict CSP on /api responses), DAST-17 (contact form method="post"), CR-30 and CR-31; these are expected in a follow-up PR by 27 Dec. Most of the app/api/auth/register/route.ts diff is re-indentation, and one existing comment was removed; there is no change in behaviour apart from the phone fix. Tested on a local merge with main and a separate test database in production mode: the headers are present on /, /contact and /api/contact, X-Powered-By is gone, two sign-ups without a phone both succeed with phone stored as null, and the Google Maps frame, Cloudinary images, Google sign-in redirect and PayHere sandbox redirect all still work. Type check, tests (R2 7/7, R3 33/33, R5 11/11) and build pass. Lint could not run because of the existing ESLint/eslint-config-next version mismatch on main (not caused by this PR).

### PR #20: Fix SAST-11: ZAP log written to the job work folder

Author: Minsandi (R1, leader). Items: SAST-11. Merge commit: `b0562ad`.

**Review: APPROVED** by Sandanima (R2), 2026-12-24 17:33 UTC

> Reviewed the SAST-11 fix. The hardcoded /tmp directory has been replaced with the existing WRK variable, which is defined as /zap/wrk. This addresses the shared temporary directory concern while keeping the change limited to the ZAP log output path. No unrelated changes were identified. Approved following code review, with issue closure to be verified through the next SonarQube scan.

### PR #21: Fix SCA-07 and SCA-09: npm audit fix (no --force)

Author: Minsandi (R1, leader). Items: SCA-07, SCA-09. Merge commit: `d67ca9b`.

**Review: APPROVED** by Perera (R3), 2026-12-25 12:37 UTC

> Independently reviewed and tested commit `27c04fc` in an isolated Git worktree.
> 
> **Verification results:**
> - Confirmed that only `package-lock.json` was modified.
> - `git diff --check`: Passed.
> - `npm ci`: Successful.
> - `npm audit`: Confirmed 17 remaining vulnerabilities (1 critical, 9 high, 7 moderate), matching the reported results.
> - Confirmed `cross-spawn@7.1.2` is installed and no longer flagged by the audit.
> - TypeScript validation: Passed.
> - R2 regression tests: 7/7 passed.
> - R3 regression tests: 33/33 passed.
> - R5 regression tests: 11/11 passed using an isolated local PostgreSQL database and provider fixtures.
> - Production build: Passed with exit code 0.
> - Working tree remained clean.
> 
> SCA-07 remediation is verified. SCA-09 is partially remediated, with remaining vulnerabilities requiring separate follow-up. The existing linting limitation reported under NEW-01 remains unresolved.
> 
> Approved for the defined remediation scope. Remaining vulnerabilities must continue to be tracked in the action plan register.

### PR #22: R3: CSP hardening, contact form privacy and security regression tests

Author: Perera (R3). Items: DAST-14, DAST-16, DAST-17, CR-30, CR-31. Merge commit: `0f0f779`.

**Review: CHANGES_REQUESTED** by Minsandi (R1, leader), 2026-12-26 09:15 UTC

> Thanks Rooma. I tested this PR on a local merge with main (a10e6d2) in production mode with a separate test database, before and after. Almost everything passes; one change is needed before I can approve.
> 
> **Passed**
> - **DAST-14:** `worker-src 'self' blob:` is present in the page CSP on /, /home, /contact and /booking (none before). `blob:` is a small widening, needed for in-page workers.
> - **DAST-16:** every /api response now has `default-src 'none'; frame-ancestors 'none'` (/api/contact, /api/rooms, /api/auth/*, the PayHere notify route and the receipt upload); none before.
> - **DAST-17:** with JavaScript turned off, the contact form now sends **POST** with the data only in the body; before it sent GET with the email and phone in the URL.
> - **CR-30:** your SafeText tests pass, and I also checked it end to end: a logged-in test admin opened /admin/messages with a test message containing `<script>` and an `onerror` image; it was shown as text and no script ran.
> - **CR-31:** your policy tests pass; with test-only Google/PayHere values the Google sign-in redirect and the PayHere sandbox checkout redirect still start. A check with the real keys can only be done on the live site.
> - **No CSP violations** on /, /home, /contact, /booking, /admin/dashboard, /admin/messages, /admin/reviews and /admin/settings (before and after). Google Maps frames, Cloudinary images, receipt upload and the PayHere notify route still work.
> - Type check, tests (R3 **43/43** including your new CR-30/CR-31 tests, R2 7/7, R5 12/12, R5 booking validation 24/24) and build pass. Lint cannot run because of the existing ESLint version mismatch on main (not caused by this PR).
> 
> **Change needed**
> `/api/auth/signout` and `/api/auth/error` are NextAuth's built-in HTML pages. With `default-src 'none'` the browser blocks their inline style, so they now show as plain unstyled text (1 CSP violation each; evidence AF_91 before vs AF_92 after). They still work, but guests see the error page when a sign-in fails.
> 
> Please **keep a CSP on /api/auth/*** (DAST-16 was raised because /api/auth had none), but give those NextAuth pages their own policy that allows their inline style, for example:
> 
> ```
> default-src 'none'; style-src 'unsafe-inline'; img-src 'self' data:; form-action 'self' https://accounts.google.com; frame-ancestors 'none'; base-uri 'none'
> ```
> 
> and keep `default-src 'none'; frame-ancestors 'none'` on all other /api routes.
> 
> Note: make sure /api/auth/* gets **only one** CSP header. If both the `/api/:path*` rule and an `/api/auth/:path*` rule send a Content-Security-Policy, the browser applies both and the stricter one still blocks the styles. For example, exclude auth from the general rule's `source` (a path-to-regexp pattern such as `/api/:path((?!auth/).*)`) and add the separate `/api/auth/:path*` rule.
> 
> When you push the fix I will re-check the /api/auth pages, the Google sign-in redirect and the /api headers.

**Review: APPROVED** by Minsandi (R1, leader), 2026-12-26 16:33 UTC

> Approved. All five items work (DAST-14, DAST-16, DAST-17, CR-30, CR-31; see the earlier review for test results). The NextAuth default pages /api/auth/signout and /api/auth/error lose their inline styling under the strict /api CSP (AF_91 vs AF_92); they still work and the app's own sign-out does not use them. This is recorded as NEW-03 (Low) with a follow-up fix (a separate CSP for /api/auth/* allowing their inline style), owner Perera, target 31 Jan 2027.

### PR #23: Fix SCA-05 and SCA-06: remove unused firebase package

Author: Minsandi (R1, leader). Items: SCA-05, SCA-06. Merge commit: `687b49a`.

**Review: APPROVED** by Sandanima (R2), 2026-12-26 08:31 UTC

> Reviewed the changes addressing SCA-05 and SCA-06. The unused Firebase dependency and its associated packages have been removed, and the obsolete Firebase SMS comment has been cleaned up without changing the OTP logic.
> 
> The reported reduction in npm audit findings from 17 to 13 and the successful regression tests, type check and production build support this change. No unrelated functional changes were identified.
> 
> Approved for merging.

### PR #24: Fix part of SCA-01: Next.js 14.2.33 → 14.2.35 (patch release)

Author: Minsandi (R1, leader). Items: SCA-01 (2 of 28 Next.js advisories). Merge commit: `8bb86d7`.

**Review: APPROVED** by Sandanima (R2), 2026-12-26 12:34 UTC

> Reviewed the Next.js patch upgrade from 14.2.33 to 14.2.35 addressing part of SCA-01. The package manifest and lockfile changes are consistent and limited to Next.js and @next/env.
> 
> The patch addresses both identified Server Components denial-of-service advisories. The reported regression tests, production build and R1–R5 verification results support this update.
> 
> The remaining advisories should continue to be tracked under the planned major version upgrade.
> 
> Approved for merging as a partial remediation of SCA-01.

## Control pull requests

### PR #1: R4 secret password mgmt

Author: Sansiluni (R4). Items: R4 control: secret and password management. Merge commit: `b904e31`.

**Review: APPROVED** by Minsandi (R1, leader), 2026-12-15 11:41 UTC

> Reviewed the code and re-tested the branch locally (commit 38bee72). Approved.
> 
> | Test | Result |
> |---|---|
> | Register with `password123` | Rejected, HTTP 400, no account created |
> | Extra: 12+ characters but no symbol | Rejected, HTTP 400 |
> | Start app without `JWT_SECRET` | Refuses to start with the `[SECURITY]` message |
> | Admin login + MFA | Works; `adminToken` Max-Age = 28800 s (8 h) |
> | Admin token forged with the old fallback key | Rejected, HTTP 401 |
> | Extra: unsigned token (`alg=none`) | Rejected, HTTP 401 |
> | Audit log for rejected passwords | Logged with IP and rule count, no password stored |
> 
> Type check (`tsc --noEmit`) passes. No hardcoded fallback secret remains in app/, lib/ or components/.
> 
> Known remaining risk (not a blocker for this PR): the seeded admin accounts still use `[masked]` / `[masked]`, which the new policy would reject for new passwords.
> 
> SonarQube: will check the scan on `main` after merge.

### PR #2: R4: fix ReDoS-prone regexes (SonarQube S8786)

Author: Sansiluni (R4). Items: R4: SonarQube S8786 (ReDoS-prone regexes) fixed. Merge commit: `d83c26a`.

**Review: APPROVED** by Minsandi (R1, leader), 2026-12-15 17:52 UTC

> Tested on this branch: attack email rejected in about 30 ms on register, newsletter and admin team; normal emails accepted; guest login and admin login with MFA work; seed refuses weak passwords and leaves existing accounts unchanged; npm audit 31 to 27 (critical 7 to 4); tsc passes. SonarQube gate to be confirmed after merge.

### PR #3: R5: authorize booking access and verify PayHere settlement and refunds

Author: Imasha (R5). Items: R5 control: booking access and PayHere payment integrity. Merge commit: `230ef8c`.

**Review: APPROVED** by Minsandi (R1, leader), 2026-12-16 09:51 UTC

> Reviewed the code and tested this branch merged with the current `main` (6cda846), on a copy of the database. Approved.
> 
> | Check | Result |
> |---|---|
> | Booking status and checkout with no token or another booking's token | Refused, 403 |
> | Price sent by the browser | Ignored, the server price is used |
> | Payment notification with a wrong or empty secret | Refused, 400 |
> | Signed notification with a wrong amount | Booking stays pending, no payment saved |
> | Admin export, search, notifications and audit log without login | Refused, 401 |
> | Lockout (R1), admin login with MFA and the email check (R4) | Still work |
> | All 10 R5 test cases, type check and production build | Pass |
> 
> **To fix in a follow-up PR (not blockers for this one):**
> 1. An expired coupon still gives the discount.
> 2. A booking is accepted with check-out before check-in, past dates or a negative number of guests.
> 3. The same room can be booked twice for the same dates.
> 4. Several slow, unfinished requests to the PayHere notify route block real notifications for about 5 seconds (503).
> 5. Anyone who knows a booking number can send a bank receipt for it (shared with R2).
> 
> SonarQube will be checked on `main` after the merge.

### PR #4: R1: Authentication attempt control (rate limiting and account lockout)

Author: Minsandi (R1, leader). Items: R1 control: login rate limiting and account lockout. Merge commit: `c2ae061`.

**Comment** by Minsandi (R1, leader), 2026-12-16 07:12 UTC

> ### R1 threat coverage (T1-01 to T1-10)
> 
> | Threat | Covered by | Test |
> |---|---|---|
> | T1-01 Password guessing | IP limit and account lockout | TC1, TC2 |
> | T1-02 Code guessing | Code cancelled after 3 wrong tries, 5-minute expiry, failures count towards the lock | TC3 |
> | T1-03 Fake `x-forwarded-for` | `getClientIp` ignores the header | TC2 |
> | T1-04 In-memory counters | `AuthAttempt` table in the database, shared by all instances | TC8 |
> | T1-05 No audit trail | New audit events for failures, lockouts, blocked requests, codes and registrations | TC6 |
> | T1-06 Account enumeration | Same login replies and similar timing. **Remaining risk:** registration can still reveal an existing email | TC5 |
> | T1-07 Code flooding | Max 3 codes per account per hour | TC4 |
> | T1-08 Deliberate lockout | Reduced: automatic unlock, lock capped at 4 hours, IP limit, owner notified. **Remaining risk:** someone who knows an email can still lock that account for a while | TC7 (automatic unlock) |
> | T1-09 Admin takeover | All of the above, together with the emailed code (MFA) | TC1, TC3 |
> | T1-10 Secrets in logs | Audit log has no passwords or codes. **Remaining risk:** the server console still prints login codes (R4 area) | TC6 (audit log only) |

**Review: COMMENTED** by Sandanima (R2), 2026-12-16 07:41 UTC

> The R1 changes introduce server-side rate limiting, account lockout, database-backed attempt counters and OTP/MFA protection. Please confirm that sensitive verification codes are not logged in production and that authentication regression tests have passed before merging.

**Review: APPROVED** by Sandanima (R2), 2026-12-16 07:52 UTC

> Reviewed the R1 security controls and the reported test results. The implementation addresses the main authentication attempt control requirements. The remaining OTP console logging issue has been acknowledged and will be addressed under R4 before production deployment. Approved for merging.

### PR #5: R1: Remove hard-coded dummy password hash (SonarQube)

Author: Minsandi (R1, leader). Items: R1: SonarQube hard-coded dummy password hash removed. Merge commit: `6cda846`.

**Review: APPROVED** by Sandanima (R2), 2026-12-16 08:40 UTC

> Reviewed the changes in lib/rate-limit.ts. The hard-coded dummy password hash has been replaced with a randomly generated bcrypt hash while maintaining the hashing cost of 12. The reported regression test results are satisfactory. Approved for merging. Please verify the SonarQube Quality Gate after merging into main.

### PR #7: R2: Secure File Upload and Bank Transfer Receipt Integrity

Author: Sandanima (R2). Items: R2 control: secure file upload and receipt integrity. Merge commit: `d965788`.

**Review: APPROVED** by Imasha (R5), 2026-12-17 12:17 UTC

> (no text)

**Comment** by Imasha (R5), 2026-12-18 11:00 UTC

> > The implementation significantly improves receipt upload security through booking-specific authorization, server-side file validation, single-use upload grants, and audit logging. The transactional handling of receipt updates is also a good improvement.
> >
> > One issue to address before merging is the guest checkout flow. The **“Upload Receipt Now”** button on the booking confirmation page passes only the booking reference, whereas the updated API requires a valid `receiptToken` for unauthenticated guests. This would cause legitimate guest uploads to fail with a 403 response.
> >
> > Please ensure that guests can complete the upload securely from the confirmation page or guide them to use the authorized link sent via email. I also recommend adding regression tests covering both authenticated and guest receipt submission flows to ensure the new security controls preserve existing functionality.

**Comment** by Sandanima (R2), 2026-12-18 11:57 UTC

> Thank you for identifying the guest checkout receipt upload issue.
> 
> I have updated the booking confirmation flow to provide unregistered guests with a short-lived, booking-specific receipt token stored in sessionStorage without exposing it in the confirmation URL.
> 
> The existing registered guest authorization flow has been preserved.
> 
> Verification completed
> - All seven isolated regression tests passed.
> - Registered and unregistered guest receipt submissions were successfully verified through the browser.
> - TypeScript validation passed.
> - Production build passed.
> I also extracted the shared booking number generation helper to resolve a Next.js route export compatibility issue.
> 
> Please re-review the updated implementation.

**Review: APPROVED** by Minsandi (R1, leader), 2026-12-18 12:20 UTC

> Leader review of fix commit 0cfe700 (Imasha approved the first version and found the guest receipt token issue; she is unavailable to re-approve).
> 
> The fix keeps the receipt token in the browser tab (sessionStorage) and after # in the email link, so it is not in the URL sent to the server.
> 
> Tested on a copy of the database:
> - Unregistered guest: own token 200; no token, made-up token, another booking's token or reused confirmation token 403
> - Registered guest: owner 200; not logged in or another guest 403
> - Replacing an approved receipt: 409, receipt unchanged
> - 13 access-denied audit events recorded
> - Type check 0 errors; 7 R2 tests pass
> 
> Not tested: real Cloudinary upload (not configured locally).

### PR #9: R3: Implement input validation, output encoding and security headers

Author: Perera (R3). Items: R3 control: input validation, output encoding, security headers. Merge commit: `59e9227`.

**Review: APPROVED** by Minsandi (R1, leader), 2026-12-23 11:47 UTC

> Approved after testing commit e309401 on a copy of the database.
> 
> - Production build (`next build`): passed
> - Type check (`tsc --noEmit`): 0 errors
> - R3 tests: 33/33 (5 + 13 + 15); R2 tests: 7/7; R5 tests: 10/10 on the same commit
> - Security headers on /home, /booking and /booking/upload-receipt (production server): CSP with nonce, `frame-ancestors 'none'`, `object-src 'none'`, X-Frame-Options DENY, nosniff, Referrer-Policy strict-origin-when-cross-origin
> - Booking validation: check-out before check-in, past dates, guests -5 / 0 / 999, payment method "free" and a bad email are all rejected with 400
> - R2 receipt flow still works: guest upload 403 without a token or with another booking's token, 200 with its own token; registered upload 403 when not logged in or as another guest, 200 for the owner
> 
> The leader reviewed PR #9, as the assigned reviewer was unavailable.

