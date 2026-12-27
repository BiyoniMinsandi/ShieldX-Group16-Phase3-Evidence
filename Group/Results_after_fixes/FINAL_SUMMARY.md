# ShieldX Group 16 - Step 7 final summary (fixes merged and re-scanned)

App: White Vintage Bungalow booking app (Next.js 14 + Prisma). Final main: **8bb86d7** (27 Dec 2026).
Full details and every evidence file per item: `status_after_fixes.md`. Evidence file names (AF_xx) refer to `08_After_Fixes` in the evidence zip; the key ones are in `screenshots/` and `zap_reports/` here.

## 1. Action plan items that changed

| ID | Old status | New status | PR | Merge commit |
|---|---|---|---|---|
| CR-02 | Open | Fixed | #6 | 5805893 |
| SAST-07, CR-09 | Open | Fixed | #14 | 8a784e4 |
| SAST-10, CR-17 | Open | Fixed | #19 | 46ff820 |
| DAST-04, DAST-06 | Open | Fixed (confirmed by the final ZAP scans) | #19 | 46ff820 |
| DAST-05 | Open | Fixed for COOP and CORP (confirmed by the final ZAP scans); COEP left out as planned (would block Google Maps and Cloudinary) | #19 | 46ff820 |
| SAST-11 | Open | Fixed | #20 | b0562ad |
| SCA-07 | Open | Fixed | #21 | d67ca9b |
| SCA-09 | Open | Fixed except minimatch (blocked by the ESLint versions, NEW-01) | #21 | d67ca9b |
| CR-26, CR-28, CR-29 | Open | Fixed | #8 | a10e6d2 |
| SCA-05, SCA-06 | Open | Fixed (unused firebase removed) | #23 | 687b49a |
| DAST-14, DAST-16, DAST-17, CR-30 | Open | Fixed (DAST items confirmed by the final ZAP scans) | #22 | 0f0f779 |
| CR-31 | Open | Fixed (tested with test-only keys; live-key check at deployment) | #22 | 0f0f779 |
| SCA-01 | Open | Partly fixed: next 14.2.33 -> 14.2.35, 2 of 28 advisories; rest needs Next 15.5.x/16, next release | #24 | 8bb86d7 |
| DAST-07 | Open | Accepted (Low; review by 31 Mar 2027; owner Minsandi) | - | - |
| PROC-01 | Open | Fixed: "Do not allow bypassing" turned on for main (setting only) | - | - |
| DAST-20 | Open | Closed: all three ZAP scans repeated on 8bb86d7 | - | - |

Every PR was approved by another member before it was merged with a merge commit (no administrator override): AF_125 and the merged-page screenshots in `screenshots/`.

Still planned for the next release: SCA-01 (remaining 26 next advisories), SCA-08 (postcss inside next), SCA-02 (Prisma 7), with the SCA-01 compensating controls listed in `status_after_fixes.md`.

## 2. SonarQube (main)

| Analysis | Quality gate | New-code issues | Security | Reliability | Maintainability |
|---|---|---|---|---|---|
| 38b413a (before Step 7) | Failed | 5 | 3 | 153 | 29 |
| a10e6d2 (last analysis, after PR #6, #14, #19, #20, #21, #8) | Failed | 2 | 2 | 152 | 27 |
| 8bb86d7 (final main, after PR #23, #22, #24) | Failed | 2 | 2 | 152 | 27 |

- The 2 new-code issues left are S4790 in lib/payhere.ts:16 and :17 (SAST-04/05, Accepted). The gate fails because its condition is "new issues > 0".
- No new SonarQube issue was created by any Step 7 PR (8bb86d7 has the same 2 new-code issues as a10e6d2).
- **Final scan of 8bb86d7: done** on 27 Dec, run 52088020216 (normal workflow, success, 3m 10s, full git history). The overnight try was skipped for low RAM (AF_126); the afternoon run worked with 0.49-1.17 GB free.
- SonarQube shows revision 8bb86d7acc09f2c7a4255f4a1b541802a279362d. Gate Failed (2 new issues > 0). New code: Security D (2), Reliability A (0), Maintainability A (0). Overall ratings: Security D, Reliability C, Maintainability A.
- Scanner log: every file analysed (181/181 JS/TS/CSS, 193/193 text/secrets, 3/3 Python); no timeout or out-of-memory messages; only warning is the default Python version note.
- Screenshots: `screenshots/AF_127` (overview), `AF_128` (run), `AF_129` (revision), `AF_130` and `AF_132` (measures), `AF_131` (warning). No CSV export was made (the API needs a login; numbers are taken from the logged-in browser).

## 3. ZAP (OWASP ZAP 2.17.1, GitHub Actions) - High / Medium / Low / Info

| Scan | Before (23 Dec, e41ce13) | After (main 8bb86d7) | Run after | Duration |
|---|---|---|---|---|
| Full scan | 1 / 4 / 7 / 5 (run 5, 51363146326) | **1 / 4 / 3 / 5** | 51990741041 | 22m 54s |
| AJAX spider + passive | 0 / 4 / 7 / 5 (51395339058) | **0 / 3 / 4 / 4** (1 Low + 1 Info on the third-party elfsightcdn.com) | 51990755603 | 30m 8s |
| API active scan | 0 / 0 / 2 / 5 (pass 2, 51419368299) | **0 / 0 / 1 / 5** | 52000065983 (re-run, rule 40026 off) | 7m 38s |

- The first API scan run (51990769751) failed at 23-24% because the GitHub runner's disk filled while rule 40026 (DOM XSS) was running. Its partial report is kept (AF_111): 0 / 0 / 1 / 3.
- The re-run skipped 40026 because that rule targets browser-rendered pages, while the API URLs return JSON. DOM XSS is covered by the full scan on the pages, and 40026 ran on the API URLs in pass 1 with no alert.
- The only High (alert 43 on /_next/image) is DAST-13, closed earlier as a false positive.

Before/after against the action plan (AF_114):

| Result | Items |
|---|---|
| Gone | DAST-04 Permissions-Policy, DAST-05 COOP and CORP (pages and /api), DAST-06 X-Powered-By, DAST-14 CSP wildcard, DAST-16 CSP on /api/auth, DAST-17 sensitive data in URL |
| Remain as planned | DAST-05 COEP |
| Remain, accepted | DAST-07 SRI (Elfsight), DAST-08 display cookies without HttpOnly, DAST-09 redirect body, DAST-15 style-src unsafe-inline, DAST-12 informational notices |
| Remain, closed | DAST-13 (false positive) |
| New | NEW-04: 10202 and 20012 anti-CSRF (Medium) and 10058 (Info) on /contact. Accepted (Low) |

## 4. npm audit (main)

| main | Critical | High | Moderate | Low | Total |
|---|---|---|---|---|---|
| b0562ad (before Step 7 dependency fixes) | 4 | 15 | 6 | 1 | **26** |
| 8bb86d7 (final) | 1 | 5 | 7 | 0 | **13** |

What is left:
- Critical: next.
- High: postcss (inside next), prisma, @prisma/config, effect, deepmerge-ts.
- Moderate: minimatch and 6 typescript-eslint development packages.

Report file: `SCA_07_npm_audit_after_fixes.json`.

## 5. New findings (not in the action plan)

| ID | Finding | Severity | Status | Owner |
|---|---|---|---|---|
| NEW-01 | Lint cannot run (eslint 9 + eslint-config-next 16 with Next 14) | Low | Open, target next release | not assigned in the register |
| NEW-02 | Phone OTP has no SMS provider (codes only stored) | Low | Open, target next release | not assigned in the register |
| NEW-03 | NextAuth /api/auth/signout and /api/auth/error unstyled under the strict /api CSP | Low | Open, target next release | Perera (R3) |
| NEW-04 | No anti-CSRF token on the /contact form (ZAP 10202/20012, 10058) after the DAST-17 fix | Low (residual) | Accepted; review at next release | Perera (R3) |
| NEW-05 | No rate limit on /api/contact (spam into the contact messages table and the admin inbox) | Low/Medium | Open, target next release | Perera (R3) |

## 6. Secret check of the files in this folder and the evidence zip

Checked on 27 Dec 2026, before zipping, for: .env files, database URLs with passwords, API keys, GitHub/SonarQube tokens, private keys, JWTs, password/secret assignments and receipt tokens.

What was checked:
- Every text, JSON, HTML, log, CSV and Markdown file: pattern scan.
- Every Word, PowerPoint and PDF file: text extracted, then scanned.
- Every screenshot: read with Windows OCR, then scanned.

Result:
- **Nothing was removed or masked in this step.** No real secret was found.
- The only matches were source-code lines, not values:
  - `password: hashed` in AF_31_PR19_full_diff.txt, AF_32_PR19_files_changed_diff.png and the R3 fix guide;
  - `receiptToken: issueConfirmationReceiptToken(...)` in AF_73_PR8_full_diff_rebased.txt;
  - TypeScript types such as `token: string` in R2 code screenshots;
  - `JWT_SECRET=[REDACTED]` in R4 screenshots, already masked.
- The masking done for the 24 Dec evidence zip (listed at the top of its Evidence_Index.txt) is kept.

Left out on purpose:
- .env files, `Desktop\db_backup` (database backup), node_modules, .next and other build folders.
- Test-only secret files from the scratchpad (testdb_secret.env, pr6_secrets.env).
