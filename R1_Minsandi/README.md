# R1 Minsandi A.B. (225073K)

**Risk:** R1: brute-force login (login limits and account lockout)

**Control pull request(s):** #4 (rate limiting and lockout), #5 (hard-coded hash removed)

**Fix pull request(s) after the action plan:** #20 (SAST-11), #21 (SCA-07, SCA-09), #23 (SCA-05, SCA-06), #24 (SCA-01, part)

**Action plan IDs fixed after the action plan:** SAST-11, SCA-01, SCA-05, SCA-06, SCA-07, SCA-09

**Control rows in the 24 Dec action plan (Group/Documents):** AP-01, AP-02, AP-08, AP-10, AP-12 to AP-15, AP-49

File names: `<member>_<folder letter><number>_<what it shows>_<original evidence number>`. B = before control, A = after control, M = review and merge, F = fix after the action plan, D = document. The original evidence number at the end (for example `AF18` or `R2-05`) is the number used in the report and in the earlier evidence zip; `FILE_MAP.csv` in the top folder lists the old and new path of every file.

## 1. Before the control

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R1_B01_B00_sonar_overview_before_R1-43.png](1_Before_control/R1_B01_B00_sonar_overview_before_R1-43.png) | R1 B00 sonar overview before | before control | control rows above |
| [R1_B02_B01_sonar_math_random_list_R1-44.png](1_Before_control/R1_B02_B01_sonar_math_random_list_R1-44.png) | R1 B01 sonar math random list | before control | control rows above |
| [R1_B03_B02_sonar_admin_mfa_issue_R1-45.png](1_Before_control/R1_B03_B02_sonar_admin_mfa_issue_R1-45.png) | R1 B02 sonar admin mfa issue | before control | control rows above |
| [R1_B04_B02b_sonar_admin_mfa_issue_row_R1-46.png](1_Before_control/R1_B04_B02b_sonar_admin_mfa_issue_row_R1-46.png) | R1 B02b sonar admin mfa issue row | before control | control rows above |
| [R1_B05_B03_sonar_activity_R1-47.png](1_Before_control/R1_B05_B03_sonar_activity_R1-47.png) | R1 B03 sonar activity | before control | control rows above |
| [R1_B06_B04_TC1_six_wrong_logins_R1-48.png](1_Before_control/R1_B06_B04_TC1_six_wrong_logins_R1-48.png) | R1 B04 TC1 six wrong logins | before control | control rows above |
| [R1_B07_B05_TC1_R1-49.png](1_Before_control/R1_B07_B05_TC1_R1-49.png) | R1 B05 TC1 | before control | control rows above |
| [R1_B08_B05_TC1_no_lockout_R1-50.png](1_Before_control/R1_B08_B05_TC1_no_lockout_R1-50.png) | R1 B05 TC1 no lockout | before control | control rows above |
| [R1_B09_B06_TC2_R1-51.png](1_Before_control/R1_B09_B06_TC2_R1-51.png) | R1 B06 TC2 | before control | control rows above |
| [R1_B10_B07_TC3_R1-52.png](1_Before_control/R1_B10_B07_TC3_R1-52.png) | R1 B07 TC3 | before control | control rows above |
| [R1_B11_B08_TC4_R1-53.png](1_Before_control/R1_B11_B08_TC4_R1-53.png) | R1 B08 TC4 | before control | control rows above |
| [R1_B12_B09_TC5_R1-54.png](1_Before_control/R1_B12_B09_TC5_R1-54.png) | R1 B09 TC5 | before control | control rows above |
| [R1_B13_B10_TC6_R1-55.png](1_Before_control/R1_B13_B10_TC6_R1-55.png) | R1 B10 TC6 | before control | control rows above |
| [R1_B14_B11_audit_log_before_R1-56.png](1_Before_control/R1_B14_B11_audit_log_before_R1-56.png) | R1 B11 audit log before | before control | control rows above |
| [R1_B15_B11b_audit_log_no_guest_rows_R1-57.png](1_Before_control/R1_B15_B11b_audit_log_no_guest_rows_R1-57.png) | R1 B11b audit log no guest rows | before control | control rows above |
| [R1_B16_B20_guest_10_wrong_passwords_not_blocked_R1-58.png](1_Before_control/R1_B16_B20_guest_10_wrong_passwords_not_blocked_R1-58.png) | R1 B20 guest 10 wrong passwords not blocked | before control | control rows above |
| [R1_B17_B21_guest_logged_in_after_10_wrong_R1-59.png](1_Before_control/R1_B17_B21_guest_logged_in_after_10_wrong_R1-59.png) | R1 B21 guest logged in after 10 wrong | before control | control rows above |
| [R1_B18_B22_admin_10_wrong_passwords_not_blocked_R1-60.png](1_Before_control/R1_B18_B22_admin_10_wrong_passwords_not_blocked_R1-60.png) | R1 B22 admin 10 wrong passwords not blocked | before control | control rows above |
| [R1_B19_B23_admin_password_accepted_after_10_wrong_R1-61.png](1_Before_control/R1_B19_B23_admin_password_accepted_after_10_wrong_R1-61.png) | R1 B23 admin password accepted after 10 wrong | before control | control rows above |
| [R1_B20_B24_mfa_code_cancelled_only_after_5_wrong_R1-62.png](1_Before_control/R1_B20_B24_mfa_code_cancelled_only_after_5_wrong_R1-62.png) | R1 B24 mfa code cancelled only after 5 wrong | before control | control rows above |
| [R1_B21_B25_mfa_new_login_gives_fresh_guesses_R1-63.png](1_Before_control/R1_B21_B25_mfa_new_login_gives_fresh_guesses_R1-63.png) | R1 B25 mfa new login gives fresh guesses | before control | control rows above |
| [R1_B22_B26_audit_log_trusts_fake_ip_R1-64.png](1_Before_control/R1_B22_B26_audit_log_trusts_fake_ip_R1-64.png) | R1 B26 audit log trusts fake ip | before control | control rows above |
| [R1_B23_B27_audit_log_no_guest_failures_R1-65.png](1_Before_control/R1_B23_B27_audit_log_no_guest_failures_R1-65.png) | R1 B27 audit log no guest failures | before control | control rows above |
| [R1_B24_B28_register_reveals_existing_email_R1-66.png](1_Before_control/R1_B24_B28_register_reveals_existing_email_R1-66.png) | R1 B28 register reveals existing email | before control | control rows above |
| [R1_B25_B29_phone_6th_code_sent_no_limit_R1-67.png](1_Before_control/R1_B25_B29_phone_6th_code_sent_no_limit_R1-67.png) | R1 B29 phone 6th code sent no limit | before control | control rows above |
| [R1_B26_B30_phone_10_wrong_codes_not_cancelled_R1-68.png](1_Before_control/R1_B26_B30_phone_10_wrong_codes_not_cancelled_R1-68.png) | R1 B30 phone 10 wrong codes not cancelled | before control | control rows above |
| [R1_B27_before_results_R1-69.txt](1_Before_control/R1_B27_before_results_R1-69.txt) | R1 before results | before control | control rows above |
| [R1_B28_browser_steps_log_R1-70.txt](1_Before_control/R1_B28_browser_steps_log_R1-70.txt) | browser steps log | before control | control rows above |
| [R1_B29_B05_TC1_R1-71.png](1_Before_control/R1_B29_B05_TC1_R1-71.png) | R1 B05 TC1 | before control | control rows above |
| [R1_B30_B06_TC2_R1-72.png](1_Before_control/R1_B30_B06_TC2_R1-72.png) | R1 B06 TC2 | before control | control rows above |
| [R1_B31_B07_TC3_R1-73.png](1_Before_control/R1_B31_B07_TC3_R1-73.png) | R1 B07 TC3 | before control | control rows above |
| [R1_B32_B08_TC4_R1-74.png](1_Before_control/R1_B32_B08_TC4_R1-74.png) | R1 B08 TC4 | before control | control rows above |
| [R1_B33_B09_TC5_R1-75.png](1_Before_control/R1_B33_B09_TC5_R1-75.png) | R1 B09 TC5 | before control | control rows above |
| [R1_B34_B10_TC6_R1-76.png](1_Before_control/R1_B34_B10_TC6_R1-76.png) | R1 B10 TC6 | before control | control rows above |
| [R1_B35_r1_tests_before_R1-77.txt](1_Before_control/R1_B35_r1_tests_before_R1-77.txt) | r1 tests before | before control | control rows above |

## 2. After the control

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R1_A01_A00_sonar_overview_after_R1-04.png](2_After_control/R1_A01_A00_sonar_overview_after_R1-04.png) | R1 A00 sonar overview after | after control | control rows above |
| [R1_A02_A01_sonar_math_random_list_after_R1-05.png](2_After_control/R1_A02_A01_sonar_math_random_list_after_R1-05.png) | R1 A01 sonar math random list after | after control | control rows above |
| [R1_A03_A02_sonar_new_issue_rate_limit_R1-06.png](2_After_control/R1_A03_A02_sonar_new_issue_rate_limit_R1-06.png) | R1 A02 sonar new issue rate limit | after control | control rows above |
| [R1_A04_A03_sonar_activity_after_R1-07.png](2_After_control/R1_A04_A03_sonar_activity_after_R1-07.png) | R1 A03 sonar activity after | after control | control rows above |
| [R1_A05_A03b_github_actions_scan_R1-08.png](2_After_control/R1_A05_A03b_github_actions_scan_R1-08.png) | R1 A03b github actions scan | after control | control rows above |
| [R1_A06_A04_TC1_locked_R1-09.png](2_After_control/R1_A06_A04_TC1_locked_R1-09.png) | R1 A04 TC1 locked | after control | control rows above |
| [R1_A07_A05_TC1_correct_password_refused_R1-10.png](2_After_control/R1_A07_A05_TC1_correct_password_refused_R1-10.png) | R1 A05 TC1 correct password refused | after control | control rows above |
| [R1_A08_A06_TC1_R1-11.png](2_After_control/R1_A08_A06_TC1_R1-11.png) | R1 A06 TC1 | after control | control rows above |
| [R1_A09_A07_TC2_R1-12.png](2_After_control/R1_A09_A07_TC2_R1-12.png) | R1 A07 TC2 | after control | control rows above |
| [R1_A10_A08_TC3_R1-13.png](2_After_control/R1_A10_A08_TC3_R1-13.png) | R1 A08 TC3 | after control | control rows above |
| [R1_A11_A09_TC4_R1-14.png](2_After_control/R1_A11_A09_TC4_R1-14.png) | R1 A09 TC4 | after control | control rows above |
| [R1_A12_A10_TC5_R1-15.png](2_After_control/R1_A12_A10_TC5_R1-15.png) | R1 A10 TC5 | after control | control rows above |
| [R1_A13_A10b_timing_R1-16.png](2_After_control/R1_A13_A10b_timing_R1-16.png) | R1 A10b timing | after control | control rows above |
| [R1_A14_A11_TC6_R1-17.png](2_After_control/R1_A14_A11_TC6_R1-17.png) | R1 A11 TC6 | after control | control rows above |
| [R1_A15_A12_TC7_R1-18.png](2_After_control/R1_A15_A12_TC7_R1-18.png) | R1 A12 TC7 | after control | control rows above |
| [R1_A16_A13_TC8_R1-19.png](2_After_control/R1_A16_A13_TC8_R1-19.png) | R1 A13 TC8 | after control | control rows above |
| [R1_A17_A14_lockout_email_log_R1-20.png](2_After_control/R1_A17_A14_lockout_email_log_R1-20.png) | R1 A14 lockout email log | after control | control rows above |
| [R1_A18_A15_audit_log_after_R1-21.png](2_After_control/R1_A18_A15_audit_log_after_R1-21.png) | R1 A15 audit log after | after control | control rows above |
| [R1_A19_A15b_audit_log_lockout_details_R1-22.png](2_After_control/R1_A19_A15b_audit_log_lockout_details_R1-22.png) | R1 A15b audit log lockout details | after control | control rows above |
| [R1_A20_A19_zap_summary_R1-23.png](2_After_control/R1_A20_A19_zap_summary_R1-23.png) | R1 A19 zap summary | after control | control rows above |
| [R1_A21_A20_npm_audit_R1-24.png](2_After_control/R1_A21_A20_npm_audit_R1-24.png) | R1 A20 npm audit | after control | control rows above |
| [R1_A22_ZAP_Report_R1-30.html](2_After_control/R1_A22_ZAP_Report_R1-30.html) | R1 ZAP Report | after control | control rows above |
| [R1_A23_after_results_R1-31.txt](2_After_control/R1_A23_after_results_R1-31.txt) | R1 after results | after control | control rows above |
| [R1_A24_npm_audit_R1-32.txt](2_After_control/R1_A24_npm_audit_R1-32.txt) | R1 npm audit | after control | control rows above |
| [R1_A25_C01_files_changed_R1-33.png](2_After_control/R1_A25_C01_files_changed_R1-33.png) | R1 C01 files changed | after control | control rows above |
| [R1_A26_C02_rate_limit_code_R1-34.png](2_After_control/R1_A26_C02_rate_limit_code_R1-34.png) | R1 C02 rate limit code | after control | control rows above |
| [R1_A27_C02b_rate_limit_counter_code_R1-35.png](2_After_control/R1_A27_C02b_rate_limit_counter_code_R1-35.png) | R1 C02b rate limit counter code | after control | control rows above |
| [R1_A28_C02c_rate_limit_account_check_R1-36.png](2_After_control/R1_A28_C02c_rate_limit_account_check_R1-36.png) | R1 C02c rate limit account check | after control | control rows above |
| [R1_A29_C03_crypto_code_R1-37.png](2_After_control/R1_A29_C03_crypto_code_R1-37.png) | R1 C03 crypto code | after control | control rows above |
| [R1_A30_C03b_crypto_code_send_otp_R1-38.png](2_After_control/R1_A30_C03b_crypto_code_send_otp_R1-38.png) | R1 C03b crypto code send otp | after control | control rows above |
| [R1_A31_C04_client_ip_code_R1-39.png](2_After_control/R1_A31_C04_client_ip_code_R1-39.png) | R1 C04 client ip code | after control | control rows above |
| [R1_A32_C05_migration_R1-40.png](2_After_control/R1_A32_C05_migration_R1-40.png) | R1 C05 migration | after control | control rows above |
| [R1_A33_C06_timing_fix_R1-41.png](2_After_control/R1_A33_C06_timing_fix_R1-41.png) | R1 C06 timing fix | after control | control rows above |
| [R1_A34_C07_verify_mfa_cancel_R1-42.png](2_After_control/R1_A34_C07_verify_mfa_cancel_R1-42.png) | R1 C07 verify mfa cancel | after control | control rows above |
| [R1_A35_ZAP_Report_R1-88.json](2_After_control/R1_A35_ZAP_Report_R1-88.json) | R1 ZAP Report | after control | control rows above |

## 3. Review and merge of the control pull request

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R1_M01_P01_pull_request_R1-25.png](3_Review_and_merge/R1_M01_P01_pull_request_R1-25.png) | R1 P01 pull request | review and merge (control PR) | control rows above |
| [R1_M02_P02_files_changed_R1-26.png](3_Review_and_merge/R1_M02_P02_files_changed_R1-26.png) | R1 P02 files changed | review and merge (control PR) | control rows above |
| [R1_M03_P03_review_approved_R1-27.png](3_Review_and_merge/R1_M03_P03_review_approved_R1-27.png) | R1 P03 review approved | review and merge (control PR) | control rows above |
| [R1_M04_P04_merged_R1-28.png](3_Review_and_merge/R1_M04_P04_merged_R1-28.png) | R1 P04 merged | review and merge (control PR) | control rows above |
| [R1_M05_P05_my_review_of_PR2_R1-29.png](3_Review_and_merge/R1_M05_P05_my_review_of_PR2_R1-29.png) | R1 P05 my review of PR2 | review and merge (control PR) | control rows above |
| [R1_M06_FIX1_A01_sonar_overview_after_fix_R1-78.png](3_Review_and_merge/R1_M06_FIX1_A01_sonar_overview_after_fix_R1-78.png) | R1 FIX1 A01 sonar overview after fix | review and merge (control PR) | control rows above |
| [R1_M07_FIX1_A02_sonar_security_issues_after_fix_R1-79.png](3_Review_and_merge/R1_M07_FIX1_A02_sonar_security_issues_after_fix_R1-79.png) | R1 FIX1 A02 sonar security issues after fix | review and merge (control PR) | control rows above |
| [R1_M08_FIX1_A03_sonar_activity_after_fix_R1-80.png](3_Review_and_merge/R1_M08_FIX1_A03_sonar_activity_after_fix_R1-80.png) | R1 FIX1 A03 sonar activity after fix | review and merge (control PR) | control rows above |
| [R1_M09_FIX1_A04_github_actions_scan_R1-81.png](3_Review_and_merge/R1_M09_FIX1_A04_github_actions_scan_R1-81.png) | R1 FIX1 A04 github actions scan | review and merge (control PR) | control rows above |
| [R1_M10_FIX1_P01_pull_request_R1-82.png](3_Review_and_merge/R1_M10_FIX1_P01_pull_request_R1-82.png) | R1 FIX1 P01 pull request | review and merge (control PR) | control rows above |
| [R1_M11_FIX1_P02_files_changed_R1-83.png](3_Review_and_merge/R1_M11_FIX1_P02_files_changed_R1-83.png) | R1 FIX1 P02 files changed | review and merge (control PR) | control rows above |
| [R1_M12_FIX1_P03_review_approved_R1-84.png](3_Review_and_merge/R1_M12_FIX1_P03_review_approved_R1-84.png) | R1 FIX1 P03 review approved | review and merge (control PR) | control rows above |
| [R1_M13_FIX1_P04_merged_R1-85.png](3_Review_and_merge/R1_M13_FIX1_P04_merged_R1-85.png) | R1 FIX1 P04 merged | review and merge (control PR) | control rows above |
| [R1_M14_FIX1_after_results_R1-86.txt](3_Review_and_merge/R1_M14_FIX1_after_results_R1-86.txt) | R1 FIX1 after results | review and merge (control PR) | control rows above |
| [R1_M15_FIX1_before_results_R1-87.txt](3_Review_and_merge/R1_M15_FIX1_before_results_R1-87.txt) | R1 FIX1 before results | review and merge (control PR) | control rows above |

## 4. Fixes after the action plan

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R1_F01_PR20_SAST11_opened_AF29.png](4_Fixes_after_action_plan/R1_F01_PR20_SAST11_opened_AF29.png) | PR20 SAST11 opened | review and merge (fix PR) | SAST-11 |
| [R1_F02_PR20_approved_by_Sandanima_AF51.png](4_Fixes_after_action_plan/R1_F02_PR20_approved_by_Sandanima_AF51.png) | PR20 approved by Sandanima | review and merge (fix PR) | SAST-11 |
| [R1_F03_PR20_merged_AF52.png](4_Fixes_after_action_plan/R1_F03_PR20_merged_AF52.png) | PR20 merged | review and merge (fix PR) | SAST-11 |
| [R1_F04_PR20_sonarqube_workflow_run_AF53.png](4_Fixes_after_action_plan/R1_F04_PR20_sonarqube_workflow_run_AF53.png) | PR20 sonarqube workflow run | after fix | SAST-11 |
| [R1_F05_PR20_sonarqube_overview_AF54.png](4_Fixes_after_action_plan/R1_F05_PR20_sonarqube_overview_AF54.png) | PR20 sonarqube overview | review and merge (fix PR) | SAST-11 |
| [R1_F06_PR20_S5443_issue_fixed_AF55.png](4_Fixes_after_action_plan/R1_F06_PR20_S5443_issue_fixed_AF55.png) | PR20 S5443 issue fixed | after fix | SAST-11 |
| [R1_F07_SAST11_zap_api_scan_run_summary_AF56.png](4_Fixes_after_action_plan/R1_F07_SAST11_zap_api_scan_run_summary_AF56.png) | SAST11 zap api scan run summary | after fix | SAST-11 |
| [R1_F08_SAST11_zap_api_scan_log_artifact_alerts_AF57.png](4_Fixes_after_action_plan/R1_F08_SAST11_zap_api_scan_log_artifact_alerts_AF57.png) | SAST11 zap api scan log artifact alerts | after fix | SAST-11 |
| [R1_F09_SAST11_zap_api_report_AF58.html](4_Fixes_after_action_plan/R1_F09_SAST11_zap_api_report_AF58.html) | SAST11 zap api report | after fix | SAST-11 |
| [R1_F10_SAST11_zap_api_report_AF59.json](4_Fixes_after_action_plan/R1_F10_SAST11_zap_api_report_AF59.json) | SAST11 zap api report | after fix | SAST-11 |
| [R1_F11_D1_npm_audit_fix_before_after_packages_AF60.png](4_Fixes_after_action_plan/R1_F11_D1_npm_audit_fix_before_after_packages_AF60.png) | D1 npm audit fix before after packages | before fix | SCA-07 |
| [R1_F12_D1_checks_summary_AF61.png](4_Fixes_after_action_plan/R1_F12_D1_checks_summary_AF61.png) | D1 checks summary | review and merge (fix PR) | SCA-07 |
| [R1_F13_D1_npm_audit_before_AF62.json](4_Fixes_after_action_plan/R1_F13_D1_npm_audit_before_AF62.json) | D1 npm audit before | before fix | SCA-07 |
| [R1_F14_D1_npm_audit_after_AF63.json](4_Fixes_after_action_plan/R1_F14_D1_npm_audit_after_AF63.json) | D1 npm audit after | after fix | SCA-07 |
| [R1_F15_PR21_D1_npm_audit_fix_opened_AF64.png](4_Fixes_after_action_plan/R1_F15_PR21_D1_npm_audit_fix_opened_AF64.png) | PR21 D1 npm audit fix opened | review and merge (fix PR) | SCA-07 |
| [R1_F16_D2_remove_firebase_audit_and_checks_AF65.png](4_Fixes_after_action_plan/R1_F16_D2_remove_firebase_audit_and_checks_AF65.png) | D2 remove firebase audit and checks | review and merge (fix PR) | SCA-05, SCA-06 |
| [R1_F17_D2_npm_audit_after_firebase_removed_AF66.json](4_Fixes_after_action_plan/R1_F17_D2_npm_audit_after_firebase_removed_AF66.json) | D2 npm audit after firebase removed | after fix | SCA-05, SCA-06 |
| [R1_F18_PR21_sonarqube_workflow_run_AF67.png](4_Fixes_after_action_plan/R1_F18_PR21_sonarqube_workflow_run_AF67.png) | PR21 sonarqube workflow run | after fix | SCA-07 |
| [R1_F19_PR21_sonarqube_overview_AF68.png](4_Fixes_after_action_plan/R1_F19_PR21_sonarqube_overview_AF68.png) | PR21 sonarqube overview | review and merge (fix PR) | SCA-07 |
| [R1_F20_main_d67ca9b_npm_audit_after_PR21_AF69.json](4_Fixes_after_action_plan/R1_F20_main_d67ca9b_npm_audit_after_PR21_AF69.json) | main d67ca9b npm audit after PR21 | after fix | SCA-07 |
| [R1_F21_PR23_D2_remove_firebase_opened_AF70.png](4_Fixes_after_action_plan/R1_F21_PR23_D2_remove_firebase_opened_AF70.png) | PR23 D2 remove firebase opened | review and merge (fix PR) | SCA-05, SCA-06 |
| [R1_F22_PR23_npm_audit_after_firebase_removed_rebased_AF71.json](4_Fixes_after_action_plan/R1_F22_PR23_npm_audit_after_firebase_removed_rebased_AF71.json) | PR23 npm audit after firebase removed rebased | after fix | SCA-05, SCA-06 |
| [R1_F23_D2_firebase_git_history_check_AF76.png](4_Fixes_after_action_plan/R1_F23_D2_firebase_git_history_check_AF76.png) | D2 firebase git history check | after fix | SCA-05, SCA-06 |
| [R1_F24_SCA_next_prisma_advisory_check_AF100.png](4_Fixes_after_action_plan/R1_F24_SCA_next_prisma_advisory_check_AF100.png) | SCA next prisma advisory check | after fix | SCA-01 |
| [R1_F25_SCA_next_14.2.35_audit_checks_live_AF101.png](4_Fixes_after_action_plan/R1_F25_SCA_next_14.2.35_audit_checks_live_AF101.png) | SCA next 14.2.35 audit checks live | review and merge (fix PR) | SAST-11, SCA-01, SCA-05, SCA-06, SCA-07, SCA-09 |
| [R1_F26_next_patch_npm_audit_before_AF102.json](4_Fixes_after_action_plan/R1_F26_next_patch_npm_audit_before_AF102.json) | next patch npm audit before | before fix | SCA-01 |
| [R1_F27_next_patch_npm_audit_after_AF103.json](4_Fixes_after_action_plan/R1_F27_next_patch_npm_audit_after_AF103.json) | next patch npm audit after | after fix | SCA-01 |
| [R1_F28_PR24_next_patch_opened_AF104.png](4_Fixes_after_action_plan/R1_F28_PR24_next_patch_opened_AF104.png) | PR24 next patch opened | review and merge (fix PR) | SCA-01 |
| [R1_F29_main_687b49a_npm_audit_after_PR23_AF105.json](4_Fixes_after_action_plan/R1_F29_main_687b49a_npm_audit_after_PR23_AF105.json) | main 687b49a npm audit after PR23 | after fix | SCA-05, SCA-06 |
| [R1_F30_PR21_merged_with_approval_AF121.png](4_Fixes_after_action_plan/R1_F30_PR21_merged_with_approval_AF121.png) | PR21 merged with approval | review and merge (fix PR) | SCA-07, SCA-09 |
| [R1_F31_PR23_merged_with_approval_AF123.png](4_Fixes_after_action_plan/R1_F31_PR23_merged_with_approval_AF123.png) | PR23 merged with approval | review and merge (fix PR) | SCA-05, SCA-06 |
| [R1_F32_PR24_merged_with_approval_AF124.png](4_Fixes_after_action_plan/R1_F32_PR24_merged_with_approval_AF124.png) | PR24 merged with approval | review and merge (fix PR) | SCA-01 |

## 5. Member documents

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R1_D01_Minsandi_Action_Plan_R1-01.docx](5_Member_documents/R1_D01_Minsandi_Action_Plan_R1-01.docx) | R1 Minsandi Action Plan | member document | control rows above |
| [R1_D02_Minsandi_Secure_Coding_R1-02.docx](5_Member_documents/R1_D02_Minsandi_Secure_Coding_R1-02.docx) | R1 Minsandi Secure Coding | member document | control rows above |
| [R1_D03_test_accounts_R1-03.md](5_Member_documents/R1_D03_test_accounts_R1-03.md) | test accounts | member document | control rows above |

