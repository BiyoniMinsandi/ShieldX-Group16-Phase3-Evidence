# SonarQube and ZAP workflow runs (exported from the GitHub API)

Exported on 28 Dec 2026 with `gh run list`, because readers cannot open the private repository. Times are UTC. Run IDs match the run links quoted in the report.

## SonarQube SAST (sonarqube.yml, self-hosted runner)

| Run ID | Started (UTC) | Duration | Trigger | Commit | Title | Result |
|---|---|---|---|---|---|---|
| 48667184573 | 2026-12-10 22:54 | 7m 33s | push | `fe6422a` | Add SonarQube SAST pipeline, PR review template and team workflow | success |
| 49531915634 | 2026-12-15 11:42 | 17m 48s | push | `b904e31` | Merge pull request #1: R4 secret and password management | success |
| 49541232595 | 2026-12-15 12:35 | 3m 50s | push | `639aacb` | Add CONTRIBUTING.md: pull request guide for authors, reviewers and le… | success |
| 49543479706 | 2026-12-15 12:47 | 3m 37s | workflow_dispatch | `639aacb` | SonarQube SAST | success |
| 49607932429 | 2026-12-15 17:52 | 4m 56s | push | `d83c26a` | Merge pull request #2 from BiyoniMinsandi/r4-email-regex-fix | success |
| 49748316336 | 2026-12-16 07:56 | 5m 38s | push | `c2ae061` | Merge pull request #4 from BiyoniMinsandi/r1-auth-lockout | success |
| 49758488147 | 2026-12-16 08:57 | 3m 55s | push | `6cda846` | Merge pull request #5 from BiyoniMinsandi/r1-fixes | success |
| 49768697017 | 2026-12-16 09:53 | 4m 37s | push | `230ef8c` | Merge pull request #3 from BiyoniMinsandi/r5-booking-payment-integrity | success |
| 50294661882 | 2026-12-18 12:24 | 4m 29s | push | `d965788` | Merge pull request #7 from BiyoniMinsandi/r2-secure-file-upload | success |
| 51324794784 | 2026-12-23 11:48 | 3m 23s | push | `59e9227` | Merge pull request #9 from BiyoniMinsandi/r3-input-validation-securit… | success |
| 51331129659 | 2026-12-23 12:22 | 2m 59s | push | `1124e05` | Merge pull request #10 from BiyoniMinsandi/ci-zap-full-dast | success |
| 51332283739 | 2026-12-23 12:28 | 2m 53s | push | `e6373b0` | Merge pull request #11 from BiyoniMinsandi/ci-zap-fix-db-url | success |
| 51334968453 | 2026-12-23 12:42 | 2m 54s | push | `49a045b` | Merge pull request #12 from BiyoniMinsandi/ci-zap-fix-nextauth-url | success |
| 51353996874 | 2026-12-23 14:18 | 3m 26s | push | `baa091e` | Merge pull request #13 from BiyoniMinsandi/ci-zap-disk-fix | success |
| 51363105845 | 2026-12-23 15:01 | 3m 43s | push | `e41ce13` | Merge pull request #15 from BiyoniMinsandi/ci-zap-low-memory | success |
| 51395252242 | 2026-12-23 17:31 | 4m 59s | push | `a0cab3c` | Merge pull request #16 from BiyoniMinsandi/ci-zap-ajax-spider | success |
| 51404464648 | 2026-12-23 18:16 | 4m 59s | push | `caa5178` | Merge pull request #17 from BiyoniMinsandi/ci-zap-api-active | success |
| 51419324153 | 2026-12-23 19:29 | 4m 19s | push | `38b413a` | Merge pull request #18 from BiyoniMinsandi/ci-zap-api-pass2 | success |
| 51617586177 | 2026-12-24 15:44 | 3m 18s | push | `5805893` | Merge pull request #6 from BiyoniMinsandi/r4-remove-code-logs | success |
| 51627536810 | 2026-12-24 16:44 | 4m 00s | push | `8a784e4` | Merge pull request #14 from BiyoniMinsandi/r2-fixes | success |
| 51642093930 | 2026-12-24 18:16 | 5m 25s | push | `46ff820` | Merge pull request #19 from BiyoniMinsandi/r3-fixes | success |
| 51646840965 | 2026-12-24 18:47 | 3m 10s | push | `b0562ad` | Merge pull request #20 from BiyoniMinsandi/fix/sast-11-zap-log-path | success |
| 51916410140 | 2026-12-26 07:36 | 5m 16s | push | `d67ca9b` | Merge pull request #21 from BiyoniMinsandi/fix/sca-npm-audit-fix | success |
| 51922854901 | 2026-12-26 08:37 | 3m 27s | push | `a10e6d2` | Merge pull request #8 from BiyoniMinsandi/r5-fixes | success |
| 51937482653 | 2026-12-26 10:54 | 3m 23s | push | `687b49a` | Merge pull request #23 from BiyoniMinsandi/fix/sca-remove-firebase | failure |
| 51976720183 | 2026-12-26 16:39 | 0m 33s | push | `0f0f779` | Merge pull request #22 from BiyoniMinsandi/r3-fixes-2 | cancelled |
| 51976782685 | 2026-12-26 16:39 | 0m 22s | push | `8bb86d7` | Merge pull request #24 from BiyoniMinsandi/fix/sca-next-prisma-patch | cancelled |
| 52088020216 | 2026-12-27 09:27 | 3m 10s | workflow_dispatch | `8bb86d7` | SonarQube SAST | success |

## ZAP full scan (zap-dast.yml)

| Run ID | Started (UTC) | Duration | Trigger | Commit | Title | Result |
|---|---|---|---|---|---|---|
| 51331169129 | 2026-12-23 12:22 | 1m 16s | workflow_dispatch | `1124e05` | ZAP full DAST scan | failure |
| 51332312128 | 2026-12-23 12:28 | 7m 21s | workflow_dispatch | `e6373b0` | ZAP full DAST scan | failure |
| 51334996166 | 2026-12-23 12:42 | 46m 23s | workflow_dispatch | `49a045b` | ZAP full DAST scan | failure |
| 51354037782 | 2026-12-23 14:18 | 35m 48s | workflow_dispatch | `baa091e` | ZAP full DAST scan | failure |
| 51363146326 | 2026-12-23 15:01 | 49m 25s | workflow_dispatch | `e41ce13` | ZAP full DAST scan | success |
| 51990741041 | 2026-12-26 18:35 | 22m 54s | workflow_dispatch | `8bb86d7` | ZAP full DAST scan | success |

## ZAP AJAX spider (zap-ajax-spider.yml)

| Run ID | Started (UTC) | Duration | Trigger | Commit | Title | Result |
|---|---|---|---|---|---|---|
| 51395339058 | 2026-12-23 17:32 | 27m 21s | workflow_dispatch | `a0cab3c` | ZAP AJAX spider + passive scan | success |
| 51990755603 | 2026-12-26 18:35 | 30m 08s | workflow_dispatch | `8bb86d7` | ZAP AJAX spider + passive scan | success |

## ZAP API scan (zap-api-scan.yml)

| Run ID | Started (UTC) | Duration | Trigger | Commit | Title | Result |
|---|---|---|---|---|---|---|
| 51404519631 | 2026-12-23 18:16 | 66m 00s | workflow_dispatch | `caa5178` | ZAP active scan of API and page-data URLs | success |
| 51419368299 | 2026-12-23 19:30 | 7m 39s | workflow_dispatch | `38b413a` | ZAP active scan of API and page-data URLs | success |
| 51647622118 | 2026-12-24 18:52 | 8m 03s | workflow_dispatch | `b0562ad` | ZAP active scan of API and page-data URLs | success |
| 51990769751 | 2026-12-26 18:35 | 74m 50s | workflow_dispatch | `8bb86d7` | ZAP active scan of API and page-data URLs | failure |
| 52000065983 | 2026-12-26 19:53 | 7m 38s | workflow_dispatch | `8bb86d7` | ZAP active scan of API and page-data URLs | success |

