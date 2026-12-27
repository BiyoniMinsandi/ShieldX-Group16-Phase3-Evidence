# Pull requests #1 to #24 (exported from the GitHub API)

Exported on 28 Dec 2026 from the private code repository with `gh pr list` and the reviews API, because readers cannot open the private repository. The same data is in `PR_list_1-24_github_api.csv`.

The eight CI pull requests (#10 to #13 and #15 to #18) were merged by the repository administrator without an approving review (administrator bypass). This was recorded as PROC-01 and fixed on 26 Dec 2026: "Do not allow bypassing the above settings" is now on for main, so an approval from another member is now enforced for every pull request, including those opened by the administrator. All nine fix pull requests (#6, #8, #14 and #19 to #24) were approved by another member before they were merged. See `../Branch_protection/`.

| PR | Type | Title | Author | Approved by | State | Merged at (UTC) | Merge commit | Items |
|---|---|---|---|---|---|---|---|---|
| #1 | Control | R4 secret password mgmt | Sansiluni (R4) | BiyoniMinsandi | MERGED | 2026-12-15 11:42 | `b904e31` | R4 control: secret and password management |
| #2 | Control | R4: fix ReDoS-prone regexes (SonarQube S8786) | Sansiluni (R4) | BiyoniMinsandi | MERGED | 2026-12-15 17:52 | `d83c26a` | R4: SonarQube S8786 (ReDoS-prone regexes) fixed |
| #3 | Control | R5: authorize booking access and verify PayHere settlement and refunds | Imasha (R5) | BiyoniMinsandi | MERGED | 2026-12-16 09:53 | `230ef8c` | R5 control: booking access and PayHere payment integrity |
| #4 | Control | R1: Authentication attempt control (rate limiting and account lockout) | Minsandi (R1, leader) | sandanima21 | MERGED | 2026-12-16 07:56 | `c2ae061` | R1 control: login rate limiting and account lockout |
| #5 | Control | R1: Remove hard-coded dummy password hash (SonarQube) | Minsandi (R1, leader) | sandanima21 | MERGED | 2026-12-16 08:57 | `6cda846` | R1: SonarQube hard-coded dummy password hash removed |
| #6 | Fix (action plan) | R4: do not log login codes in production (CWE-532) | Sansiluni (R4) | BiyoniMinsandi | MERGED | 2026-12-24 15:44 | `5805893` | CR-02 |
| #7 | Control | R2: Secure File Upload and Bank Transfer Receipt Integrity | Sandanima (R2) | BiyoniMinsandi, piyumiimasha | MERGED | 2026-12-18 12:24 | `d965788` | R2 control: secure file upload and receipt integrity |
| #8 | Fix (action plan) | Implement booking enhancements and validation tests | Imasha (R5) | BiyoniMinsandi | MERGED | 2026-12-26 08:37 | `a10e6d2` | CR-26, CR-28, CR-29 |
| #9 | Control | R3: Implement input validation, output encoding and security headers | Perera (R3) | BiyoniMinsandi | MERGED | 2026-12-23 11:48 | `59e9227` | R3 control: input validation, output encoding, security headers |
| #10 | CI pipeline | CI: ZAP full DAST scan in GitHub Actions | Minsandi (R1, leader) | none (administrator bypass) | MERGED | 2026-12-23 12:22 | `1124e05` | CI: ZAP full scan workflow |
| #11 | CI pipeline | CI: fix ZAP workflow database URL for seed scripts | Minsandi (R1, leader) | none (administrator bypass) | MERGED | 2026-12-23 12:28 | `e6373b0` | CI: ZAP workflow fix |
| #12 | CI pipeline | CI: set NEXTAUTH_URL_INTERNAL in ZAP workflow .env | Minsandi (R1, leader) | none (administrator bypass) | MERGED | 2026-12-23 12:42 | `49a045b` | CI: ZAP workflow fix |
| #13 | CI pipeline | CI: free disk space, time limits and partial reports for ZAP scan | Minsandi (R1, leader) | none (administrator bypass) | MERGED | 2026-12-23 14:17 | `baa091e` | CI: ZAP disk/time limits |
| #14 | Fix (action plan) | R2: fixes from action plan | Sandanima (R2) | BiyoniMinsandi | MERGED | 2026-12-24 16:44 | `8a784e4` | SAST-07, CR-09 |
| #15 | CI pipeline | CI: low-memory ZAP scan (swap, heap limit, no browser spider, live log) | Minsandi (R1, leader) | none (administrator bypass) | MERGED | 2026-12-23 15:01 | `e41ce13` | CI: low-memory ZAP scan |
| #16 | CI pipeline | CI: separate ZAP job for the AJAX spider + passive scan | Minsandi (R1, leader) | none (administrator bypass) | MERGED | 2026-12-23 17:31 | `a0cab3c` | CI: ZAP AJAX spider job |
| #17 | CI pipeline | CI: short ZAP active scan of the API and page-data URLs | Minsandi (R1, leader) | none (administrator bypass) | MERGED | 2026-12-23 18:16 | `caa5178` | CI: ZAP API scan |
| #18 | CI pipeline | CI: ZAP API scan pass 2 options (rules to turn off, scan cap) | Minsandi (R1, leader) | none (administrator bypass) | MERGED | 2026-12-23 19:29 | `38b413a` | CI: ZAP API scan pass 2 |
| #19 | Fix (action plan) | R3: fixes from action plan | Perera (R3) | BiyoniMinsandi | MERGED | 2026-12-24 18:16 | `46ff820` | SAST-10, CR-17, DAST-04, DAST-05, DAST-06 |
| #20 | Fix (action plan) | Fix SAST-11: ZAP log written to the job work folder | Minsandi (R1, leader) | sandanima21 | MERGED | 2026-12-24 18:47 | `b0562ad` | SAST-11 |
| #21 | Fix (action plan) | Fix SCA-07 and SCA-09: npm audit fix (no --force) | Minsandi (R1, leader) | RoomaPerera | MERGED | 2026-12-26 07:36 | `d67ca9b` | SCA-07, SCA-09 |
| #22 | Fix (action plan) | R3: CSP hardening, contact form privacy and security regression tests | Perera (R3) | BiyoniMinsandi | MERGED | 2026-12-26 16:39 | `0f0f779` | DAST-14, DAST-16, DAST-17, CR-30, CR-31 |
| #23 | Fix (action plan) | Fix SCA-05 and SCA-06: remove unused firebase package | Minsandi (R1, leader) | sandanima21 | MERGED | 2026-12-26 10:54 | `687b49a` | SCA-05, SCA-06 |
| #24 | Fix (action plan) | Fix part of SCA-01: Next.js 14.2.33 → 14.2.35 (patch release) | Minsandi (R1, leader) | sandanima21 | MERGED | 2026-12-26 16:39 | `8bb86d7` | SCA-01 (2 of 28 Next.js advisories) |
