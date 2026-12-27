# ShieldX Group 16: Phase 3 evidence

> **Important:** the application source code is kept in a PRIVATE GitHub repository, so links to that repository, its pull requests and its workflow runs will not open for readers. This public repository holds the exported evidence instead: screenshots, scan reports, workflow run summaries, pull request records with approvals, and test results. No source code, secrets or real customer data are included.

Read access to the private code repository can be given to the examiner on request.

## Project

- Module: IS4660 Mini Project
- Group: Group 16, ShieldX
- System: White Vintage Bungalow hotel booking system (Next.js 14 and Prisma)

| Member | Index number | Risk | Folder |
|---|---|---|---|
| Minsandi A.B. (leader) | 225073K | R1: brute-force login (login limits and account lockout) | [R1_Minsandi](R1_Minsandi/) |
| Sandanima H.A.E. | 225099U | R2: insecure file and receipt upload | [R2_Sandanima](R2_Sandanima/) |
| Perera W.A.D.R.U. | 225082L | R3: missing input validation, output encoding and security headers | [R3_Perera](R3_Perera/) |
| Sansiluni J.A.S. | 225100T | R4: weak secret and password management | [R4_Sansiluni](R4_Sansiluni/) |
| Imasha G.G.P. | 225040H | R5: booking and PayHere payment tampering | [R5_Imasha](R5_Imasha/) |

## How this repository is organised

Each member folder has the same five folders, in this order:

1. `1_Before_control`: screenshots and results before the control was built.
2. `2_After_control`: the same tests after the control.
3. `3_Review_and_merge`: review, approval and merge of the member's control pull request.
4. `4_Fixes_after_action_plan`: the member's fix pull request after the action plan: diff screenshots, before/after tests, approval, merge, and the SonarQube/ZAP result for their items.
5. `5_Member_documents`: the member's action plan rows, guides and write-ups.

Each member folder has a README.md listing every file, what it shows, whether it is before the control, after the control or after a fix, and the action plan IDs. Shared evidence is in [Group](Group/) (see its README.md).

File names keep the original evidence number at the end (for example `R2_F04_PR14_CR09_after_long_input_rejected_AF18.png` is evidence AF_18), so the references in the report still match. [FILE_MAP.csv](FILE_MAP.csv) lists the old and new path of every file.

## Summary of results

### SonarQube (SAST), main branch

| | Before the fixes (38b413a, 24 Dec) | After the fixes (8bb86d7, 27 Dec) |
|---|---|---|
| Quality gate | Failed | Failed (only condition: new issues > 0) |
| New-code issues | 5 | 2 |
| Security issues | 3 | 2 |
| Reliability issues | 153 | 152 |
| Maintainability issues | 29 | 27 |

The 2 new-code issues left are S4790 (weak hash) in lib/payhere.ts lines 16 and 17. PayHere requires this hash, so they are accepted (SAST-04/05). Evidence: [Group/SAST_SonarQube](Group/SAST_SonarQube/).

### OWASP ZAP (DAST): alerts by risk (High / Medium / Low / Informational)

| Scan | Before (23 Dec, e41ce13) | After the fixes (main 8bb86d7, 27 Dec) |
|---|---|---|
| Full scan | 1 / 4 / 7 / 5 | 1 / 4 / 3 / 5 |
| AJAX spider | 0 / 4 / 7 / 5 | 0 / 3 / 4 / 4 |
| API scan | 0 / 0 / 2 / 5 | 0 / 0 / 1 / 5 |

Fixed: DAST-04, DAST-05 (COOP and CORP), DAST-06, DAST-14, DAST-16, DAST-17. Still reported: COEP (left out on purpose), DAST-07/08/09/12/15 (accepted) and DAST-13 (false positive). New: NEW-04 (accepted, Low). Evidence: [Group/DAST_ZAP](Group/DAST_ZAP/).

### npm audit (SCA)

| Severity | Before the fixes | After the fixes (main 8bb86d7) |
|---|---|---|
| Critical | 4 | 1 |
| High | 15 | 5 |
| Moderate | 6 | 7 |
| Low | 1 | 0 |
| **Total** | **26** | **13** |

The Critical left is in Next.js (SCA-01); it needs the Next 15/16 upgrade planned for the next release. Evidence: [Group/SCA_npm_audit](Group/SCA_npm_audit/) and [R1_Minsandi/4_Fixes_after_action_plan](R1_Minsandi/4_Fixes_after_action_plan/).

### Action plan

From the final action plan register, [Group/Documents/MiniProject-ActionPlanRegister-Group 16.xlsx](Group/Documents/MiniProject-ActionPlanRegister-Group%2016.xlsx) (Summary sheet):

| Status | Items |
|---|---|
| Fixed | 48 |
| Open | 11 |
| Accepted | 14 |
| Closed | 4 |
| **Total** | **77** |

Every ID changed after the action plan, with its pull request, merge commit and evidence numbers: [Group/Results_after_fixes/status_after_fixes.md](Group/Results_after_fixes/status_after_fixes.md). All final numbers: [Group/Results_after_fixes/FINAL_SUMMARY.md](Group/Results_after_fixes/FINAL_SUMMARY.md).

## Final report and final action plan register

The final versions are the two files in [Group/Documents](Group/Documents/):

- [MiniProject-SecureCoding-Group 16.pdf](Group/Documents/MiniProject-SecureCoding-Group%2016.pdf): the final group report.
- [MiniProject-ActionPlanRegister-Group 16.xlsx](Group/Documents/MiniProject-ActionPlanRegister-Group%2016.xlsx): the final action plan register (77 items, status after the fixes on main 8bb86d7).

The files marked `before_fixes_24Dec` in the same folder are the earlier action plan (24 Dec 2026, before the fixes), kept for comparison.

## Where to find the evidence for each part of the report

| Report section | Where in this repository | Example files |
|---|---|---|
| 2. Pipeline (SonarQube, ZAP, npm audit in GitHub Actions) | [Group/Pipeline_setup](Group/Pipeline_setup/), [Group/Workflow_runs](Group/Workflow_runs/), [Group/DAST_ZAP/1_Scans_for_action_plan](Group/DAST_ZAP/1_Scans_for_action_plan/) (workflow screenshots, runs 1 to 5) | `Group/Pipeline_setup/06_SAST_15_sonarqube_yml_workflow_SAST-17.png`, `Group/Workflow_runs/Workflow_runs_SonarQube_and_ZAP.md` |
| 3. SAST results | [Group/SAST_SonarQube/1_Before_controls](Group/SAST_SonarQube/1_Before_controls/), [Group/SAST_SonarQube/2_After_controls](Group/SAST_SonarQube/2_After_controls/), member SonarQube screenshots in `R*/1_Before_control` and `R*/2_After_control` | `Group/SAST_SonarQube/2_After_controls/08_SAST_07_overview_38b413a_after_PR18_SAST-08.png`, `Group/SAST_SonarQube/2_After_controls/12_SonarQube_findings_open_and_closed_SAST-21.csv` |
| 4. DAST results | [Group/DAST_ZAP/1_Scans_for_action_plan](Group/DAST_ZAP/1_Scans_for_action_plan/) (reports in `run5_artifact`, `ajax_artifact`, `api_artifact`, `api_pass2_artifact`) | `Group/DAST_ZAP/1_Scans_for_action_plan/run5_artifact/02_report_html_DASTGH-112.html`, `Group/DAST_ZAP/1_Scans_for_action_plan/52_E6a_zap_report_summary_by_risk_DASTGH-52.png` |
| 5. Controls | `R1_Minsandi` to `R5_Imasha`: `1_Before_control` and `2_After_control` | `R1_Minsandi/2_After_control/R1_A06_A04_TC1_locked_R1-09.png` |
| 6. Verification tests | `R*/1_Before_control` and `R*/2_After_control` (test cases TC1 to TC10), leader tests before approval in `R3_Perera/3_Review_and_merge` (PR9_TEST) | `R5_Imasha/5_Member_documents/R5_D07_Test_Register_R5-69.csv`, `R1_Minsandi/2_After_control/R1_A23_after_results_R1-31.txt` |
| 7. Action plan | [Group/Documents](Group/Documents/): the final register and the final report (see above), the earlier action plan from before the fixes, slides and threat model; `R*/5_Member_documents` (each member's rows) | `Group/Documents/MiniProject-ActionPlanRegister-Group 16.xlsx`, `Group/Documents/MiniProject-SecureCoding-Group 16.pdf` |
| 8. Results after the fixes | `R*/4_Fixes_after_action_plan`, [Group/SAST_SonarQube/3_After_fixes](Group/SAST_SonarQube/3_After_fixes/), [Group/DAST_ZAP/2_Repeated_scans_after_fixes](Group/DAST_ZAP/2_Repeated_scans_after_fixes/), [Group/SCA_npm_audit/2_After_fixes](Group/SCA_npm_audit/2_After_fixes/), [Group/Branch_protection](Group/Branch_protection/), [Group/Pull_requests](Group/Pull_requests/), [Group/Results_after_fixes](Group/Results_after_fixes/) | `Group/SAST_SonarQube/3_After_fixes/02_sonarqube_overview_8bb86d7_AF127.png`, `Group/DAST_ZAP/2_Repeated_scans_after_fixes/13_ZAP_before_after_vs_action_plan_AF114.png` |

## Pull requests #1 to #24

Exported from the GitHub API (full table with merge commits and dates: [Group/Pull_requests/PR_list_1-24_github_api.md](Group/Pull_requests/PR_list_1-24_github_api.md); review text: [PR_reviews_and_comments_github_api.md](Group/Pull_requests/PR_reviews_and_comments_github_api.md)).

| PR | Type | Author | Approved by | Items fixed | Merge commit |
|---|---|---|---|---|---|
| #1 | Control | Sansiluni (R4) | Minsandi (R1) | R4 control: secret and password management | `b904e31` |
| #2 | Control | Sansiluni (R4) | Minsandi (R1) | R4: SonarQube S8786 (ReDoS-prone regexes) fixed | `d83c26a` |
| #3 | Control | Imasha (R5) | Minsandi (R1) | R5 control: booking access and PayHere payment integrity | `230ef8c` |
| #4 | Control | Minsandi (R1) | Sandanima (R2) | R1 control: login rate limiting and account lockout | `c2ae061` |
| #5 | Control | Minsandi (R1) | Sandanima (R2) | R1: SonarQube hard-coded dummy password hash removed | `6cda846` |
| #6 | Fix (action plan) | Sansiluni (R4) | Minsandi (R1) | CR-02 | `5805893` |
| #7 | Control | Sandanima (R2) | Minsandi (R1), Imasha (R5) | R2 control: secure file upload and receipt integrity | `d965788` |
| #8 | Fix (action plan) | Imasha (R5) | Minsandi (R1) | CR-26, CR-28, CR-29 | `a10e6d2` |
| #9 | Control | Perera (R3) | Minsandi (R1) | R3 control: input validation, output encoding, security headers | `59e9227` |
| #10 | CI pipeline | Minsandi (R1) | none (administrator bypass) | CI: ZAP full scan workflow | `1124e05` |
| #11 | CI pipeline | Minsandi (R1) | none (administrator bypass) | CI: ZAP workflow fix | `e6373b0` |
| #12 | CI pipeline | Minsandi (R1) | none (administrator bypass) | CI: ZAP workflow fix | `49a045b` |
| #13 | CI pipeline | Minsandi (R1) | none (administrator bypass) | CI: ZAP disk/time limits | `baa091e` |
| #14 | Fix (action plan) | Sandanima (R2) | Minsandi (R1) | SAST-07, CR-09 | `8a784e4` |
| #15 | CI pipeline | Minsandi (R1) | none (administrator bypass) | CI: low-memory ZAP scan | `e41ce13` |
| #16 | CI pipeline | Minsandi (R1) | none (administrator bypass) | CI: ZAP AJAX spider job | `a0cab3c` |
| #17 | CI pipeline | Minsandi (R1) | none (administrator bypass) | CI: ZAP API scan | `caa5178` |
| #18 | CI pipeline | Minsandi (R1) | none (administrator bypass) | CI: ZAP API scan pass 2 | `38b413a` |
| #19 | Fix (action plan) | Perera (R3) | Minsandi (R1) | SAST-10, CR-17, DAST-04, DAST-05, DAST-06 | `46ff820` |
| #20 | Fix (action plan) | Minsandi (R1) | Sandanima (R2) | SAST-11 | `b0562ad` |
| #21 | Fix (action plan) | Minsandi (R1) | Perera (R3) | SCA-07, SCA-09 | `d67ca9b` |
| #22 | Fix (action plan) | Perera (R3) | Minsandi (R1) | DAST-14, DAST-16, DAST-17, CR-30, CR-31 | `0f0f779` |
| #23 | Fix (action plan) | Minsandi (R1) | Sandanima (R2) | SCA-05, SCA-06 | `687b49a` |
| #24 | Fix (action plan) | Minsandi (R1) | Sandanima (R2) | SCA-01 (2 of 28 Next.js advisories) | `8bb86d7` |

**Note:** the eight CI pull requests (#10 to #13 and #15 to #18) were merged by administrator bypass, without an approval from another member. This was recorded as PROC-01 and fixed on 26 Dec 2026 by turning on "Do not allow bypassing the above settings" for main. Every fix pull request after the action plan was approved by another member before merge. Evidence: [Group/Branch_protection](Group/Branch_protection/).

## What is not included

- Application source code, code files and test scripts (.ts, .mjs, .cjs, .ps1, workflow .yml and sonar-project.properties) and the five full source-code diffs (AF_12, AF_15, AF_31, AF_73, AF_85). Screenshots of the changed files are included. The list is in FILE_MAP.csv ("not included").
- .env files, database dumps or backups, node_modules and build folders.
- Secrets: tokens, keys, passwords and cookie values are not included; earlier masking (test password, cookie values, login codes) is kept.
- Personal data: member e-mail addresses in the SonarQube API exports and phone numbers typed into the R4 registration tests are masked. All bookings, guests and e-mails shown are test data (for example admin@shieldx.test, guest1@shieldx.test, r5-mail@example.test).

