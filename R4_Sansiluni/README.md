# R4 Sansiluni J.A.S. (225100T)

**Risk:** R4: weak secret and password management

**Control pull request(s):** #1 (secret and password management), #2 (SonarQube S8786)

**Fix pull request(s) after the action plan:** #6 (CR-02)

**Action plan IDs fixed after the action plan:** CR-02

**Control rows in the 24 Dec action plan (Group/Documents):** AP-06, AP-11, AP-21 to AP-25

File names: `<member>_<folder letter><number>_<what it shows>_<original evidence number>`. B = before control, A = after control, M = review and merge, F = fix after the action plan, D = document. The original evidence number at the end (for example `AF18` or `R2-05`) is the number used in the report and in the earlier evidence zip; `FILE_MAP.csv` in the top folder lists the old and new path of every file.

Note: phone numbers typed into the registration form (and the hotel phone in the site header) are masked in the R4 TC3/TC6 screenshots; the test password was already masked in the earlier evidence zip. In the updated R4 evidence (files ending `_R4EV`), test passwords and the old weak seed passwords are masked. The admin login codes printed in the server logs R4_B06 and R4_A04 are masked as `[masked]`.

Code diffs are left out because the code repository is private.

## 1. Before the control

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R4_B01_01_overview_quality_gate_failed_SASTR4-01.png](1_Before_control/R4_B01_01_overview_quality_gate_failed_SASTR4-01.png) | 01 overview quality gate failed | before control | control rows above |
| [R4_B02_02_issues_list_S8786_SASTR4-02.png](1_Before_control/R4_B02_02_issues_list_S8786_SASTR4-02.png) | 02 issues list S8786 | before control | control rows above |
| [R4_B03_02b_issues_list_S8786_scrolled_SASTR4-03.png](1_Before_control/R4_B03_02b_issues_list_S8786_scrolled_SASTR4-03.png) | 02b issues list S8786 scrolled | before control | control rows above |
| [R4_B04_03_issue_detail_register_route_SASTR4-04.png](1_Before_control/R4_B04_03_issue_detail_register_route_SASTR4-04.png) | 03 issue detail register route | before control | control rows above |
| [R4_B05_03b_rule_description_S8786_SASTR4-05.png](1_Before_control/R4_B05_03b_rule_description_S8786_SASTR4-05.png) | 03b rule description S8786 | before control | control rows above |
| [R4_B06_before_server_log_R4-04.txt](1_Before_control/R4_B06_before_server_log_R4-04.txt) | R4 before server log | before control | control rows above |
| [R4_B07_before_01_forged_token_accepted_R4-14.png](1_Before_control/R4_B07_before_01_forged_token_accepted_R4-14.png) | R4 before 01 forged token accepted | before control | control rows above |
| [R4_B08_before_01_missing_secret_app_starts_R4-15.png](1_Before_control/R4_B08_before_01_missing_secret_app_starts_R4-15.png) | R4 before 01 missing secret app starts | before control | control rows above |
| [R4_B09_before_03_register_form_weak_password_R4-16.png](1_Before_control/R4_B09_before_03_register_form_weak_password_R4-16.png) | R4 before 03 register form weak password (member e-mail or phone masked) | before control | control rows above |
| [R4_B10_before_03_register_weak_password_result_R4-17.png](1_Before_control/R4_B10_before_03_register_weak_password_result_R4-17.png) | R4 before 03 register weak password result | before control | control rows above |
| [R4_B11_before_04_password_policy_api_R4-18.png](1_Before_control/R4_B11_before_04_password_policy_api_R4-18.png) | R4 before 04 password policy api | before control | control rows above |
| [R4_B12_before_05_guest_session_cookie_R4-19.png](1_Before_control/R4_B12_before_05_guest_session_cookie_R4-19.png) | R4 before 05 guest session cookie (member e-mail or phone masked) | before control | control rows above |
| [R4_B13_before_06_admin_session_cookie_R4-20.png](1_Before_control/R4_B13_before_06_admin_session_cookie_R4-20.png) | R4 before 06 admin session cookie | before control | control rows above |
| [R4_B14_ReDoS_before_28.8s_masked.png](1_Before_control/R4_B14_ReDoS_before_28.8s_masked.png) | ReDoS test before PR #2: a 100,003-character email to /api/auth/register takes 28.8 s (test password masked) | before control | SAST-06 |

## 2. After the control

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R4_A01_01_overview_quality_gate_passed_SASTR4-06.png](2_After_control/R4_A01_01_overview_quality_gate_passed_SASTR4-06.png) | 01 overview quality gate passed | after control | control rows above |
| [R4_A02_02_issues_list_S8786_zero_SASTR4-07.png](2_After_control/R4_A02_02_issues_list_S8786_zero_SASTR4-07.png) | 02 issues list S8786 zero | after control | control rows above |
| [R4_A03_03_register_route_fixed_code_SASTR4-08.png](2_After_control/R4_A03_03_register_route_fixed_code_SASTR4-08.png) | 03 register route fixed code | after control | control rows above |
| [R4_A04_after_server_log_R4-03.txt](2_After_control/R4_A04_after_server_log_R4-03.txt) | R4 after server log | after control | control rows above |
| [R4_A05_results_R4-05.json](2_After_control/R4_A05_results_R4-05.json) | R4 results | after control | control rows above |
| [R4_A06_ShieldX_npm_audit_R4-06.json](2_After_control/R4_A06_ShieldX_npm_audit_R4-06.json) | ShieldX npm audit | after control | control rows above |
| [R4_A07_after_01_missing_secret_app_refuses_R4-07.png](2_After_control/R4_A07_after_01_missing_secret_app_refuses_R4-07.png) | R4 after 01 missing secret app refuses | after control | control rows above |
| [R4_A08_after_02_forged_token_rejected_R4-08.png](2_After_control/R4_A08_after_02_forged_token_rejected_R4-08.png) | R4 after 02 forged token rejected | after control | control rows above |
| [R4_A09_after_03_register_form_weak_password_R4-09.png](2_After_control/R4_A09_after_03_register_form_weak_password_R4-09.png) | R4 after 03 register form weak password (member e-mail or phone masked) | after control | control rows above |
| [R4_A10_after_03_register_weak_password_result_R4-10.png](2_After_control/R4_A10_after_03_register_weak_password_result_R4-10.png) | R4 after 03 register weak password result (member e-mail or phone masked) | after control | control rows above |
| [R4_A11_after_04_password_policy_api_R4-11.png](2_After_control/R4_A11_after_04_password_policy_api_R4-11.png) | R4 after 04 password policy api | after control | control rows above |
| [R4_A12_after_05_guest_session_cookie_R4-12.png](2_After_control/R4_A12_after_05_guest_session_cookie_R4-12.png) | R4 after 05 guest session cookie (member e-mail or phone masked) | after control | control rows above |
| [R4_A13_after_06_admin_session_cookie_R4-13.png](2_After_control/R4_A13_after_06_admin_session_cookie_R4-13.png) | R4 after 06 admin session cookie | after control | control rows above |
| [R4_A14_ZAP_Report_BEFORE_fe6422a_R4EV.html](2_After_control/R4_A14_ZAP_Report_BEFORE_fe6422a_R4EV.html) | R4 ZAP report BEFORE the control (commit fe6422a), for comparison | before control (ZAP baseline for comparison) | control rows above |
| [R4_A15_ZAP_Report_BEFORE_fe6422a_R4EV.json](2_After_control/R4_A15_ZAP_Report_BEFORE_fe6422a_R4EV.json) | R4 ZAP report BEFORE the control (commit fe6422a), JSON | before control (ZAP baseline for comparison) | control rows above |
| [R4_A16_ZAP_Report_AFTER_d83c26a_R4EV.html](2_After_control/R4_A16_ZAP_Report_AFTER_d83c26a_R4EV.html) | R4 ZAP report AFTER the control (commit d83c26a) | after control | control rows above |
| [R4_A17_ZAP_Report_AFTER_d83c26a_R4EV.json](2_After_control/R4_A17_ZAP_Report_AFTER_d83c26a_R4EV.json) | R4 ZAP report AFTER the control (commit d83c26a), JSON | after control | control rows above |
| [R4_A18_ReDoS_after_0.11s_masked.png](2_After_control/R4_A18_ReDoS_after_0.11s_masked.png) | ReDoS test after PR #2 (branch r4-email-regex-fix): the same email is rejected in 0.11 s (test password masked) | after control | SAST-06 |
| [R4_A19_ShieldX_npm_audit_after_PR2.json](2_After_control/R4_A19_ShieldX_npm_audit_after_PR2.json) | npm audit after PR #2 (27 vulnerable packages, Critical 4) | after control | SCA-03, SCA-04 |

## 3. Review and merge of the control pull request

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R4_M01_PR1_details_and_review_PR1DIFF-02.json](3_Review_and_merge/R4_M01_PR1_details_and_review_PR1DIFF-02.json) | PR1 R4 details and review | review and merge (control PR) | control rows above |
| [R4_M02_PR1_01_open_pull_request_files_R4EV.png](3_Review_and_merge/R4_M02_PR1_01_open_pull_request_files_R4EV.png) | PR #1 being opened: files changed (.env.example shows variable names only) | review and merge (control PR) | control rows above |
| [R4_M03_PR1_02_description_and_test_cases_R4EV.png](3_Review_and_merge/R4_M03_PR1_02_description_and_test_cases_R4EV.png) | PR #1 description and the 6 test cases with results (test passwords masked) | review and merge (control PR) | control rows above |
| [R4_M04_PR1_03_test_cases_review_merged_R4EV.png](3_Review_and_merge/R4_M04_PR1_03_test_cases_review_merged_R4EV.png) | PR #1 extra test cases, merge by the leader (b904e31) (old seed passwords masked) | review and merge (control PR) | control rows above |
| [R4_M05_PR2_01_merge_commit_diff_R4EV.png](3_Review_and_merge/R4_M05_PR2_01_merge_commit_diff_R4EV.png) | PR #2 merge commit d83c26a: files changed (.env.example comment for the seed password variables) | review and merge (control PR) | control rows above |
| [R4_M06_PR2_02_test_cases_R4EV.png](3_Review_and_merge/R4_M06_PR2_02_test_cases_R4EV.png) | PR #2 test cases: ReDoS attack email rejected with HTTP 400 in about 110 ms; seed refuses a weak password (test password and weak value masked) | review and merge (control PR) | control rows above |
| [R4_M07_PR2_03_test_cases_checklist_R4EV.png](3_Review_and_merge/R4_M07_PR2_03_test_cases_checklist_R4EV.png) | PR #2 test cases 4 to 6 and checklist (weak value masked) | review and merge (control PR) | control rows above |
| [R4_M08_PR2_04_review_approved_merged_R4EV.png](3_Review_and_merge/R4_M08_PR2_04_review_approved_merged_R4EV.png) | PR #2 approved by the leader with test notes, then merged (d83c26a) | review and merge (control PR) | control rows above |
| [R4_M09_PR2_05_merged_closed_R4EV.png](3_Review_and_merge/R4_M09_PR2_05_merged_closed_R4EV.png) | PR #2 merged and closed | review and merge (control PR) | control rows above |
| [R4_M10_PR6_01_description_and_test_cases_R4EV.png](3_Review_and_merge/R4_M10_PR6_01_description_and_test_cases_R4EV.png) | PR #6 (CR-02) description and tests: login codes not printed in production | review and merge (fix PR) | control rows above |
| [R4_M11_PR6_02_review_approved_merged_R4EV.png](3_Review_and_merge/R4_M11_PR6_02_review_approved_merged_R4EV.png) | PR #6 approved by the leader and merged (5805893) | review and merge (fix PR) | control rows above |

## 4. Fixes after the action plan

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R4_F01_PR6_overview_AF01.png](4_Fixes_after_action_plan/R4_F01_PR6_overview_AF01.png) | PR6 overview | review and merge (fix PR) | CR-02 |
| [R4_F02_PR6_files_changed_diff_AF02.png](4_Fixes_after_action_plan/R4_F02_PR6_files_changed_diff_AF02.png) | PR6 files changed diff | after fix | CR-02 |
| [R4_F03_PR6_dev_codes_printed_masked_AF03.png](4_Fixes_after_action_plan/R4_F03_PR6_dev_codes_printed_masked_AF03.png) | PR6 dev codes printed masked | after fix | CR-02 |
| [R4_F04_PR6_production_codes_not_printed_AF04.png](4_Fixes_after_action_plan/R4_F04_PR6_production_codes_not_printed_AF04.png) | PR6 production codes not printed | after fix | CR-02 |
| [R4_F05_PR6_checks_summary_AF05.png](4_Fixes_after_action_plan/R4_F05_PR6_checks_summary_AF05.png) | PR6 checks summary | review and merge (fix PR) | CR-02, NEW-01 |
| [R4_F06_PR6_approved_review_AF06.png](4_Fixes_after_action_plan/R4_F06_PR6_approved_review_AF06.png) | PR6 approved review | review and merge (fix PR) | CR-02 |
| [R4_F07_PR6_ready_to_merge_AF07.png](4_Fixes_after_action_plan/R4_F07_PR6_ready_to_merge_AF07.png) | PR6 ready to merge | review and merge (fix PR) | CR-02 |
| [R4_F08_PR6_sonarqube_workflow_run_AF08.png](4_Fixes_after_action_plan/R4_F08_PR6_sonarqube_workflow_run_AF08.png) | PR6 sonarqube workflow run | after fix | CR-02 |
| [R4_F09_PR6_sonarqube_overview_AF09.png](4_Fixes_after_action_plan/R4_F09_PR6_sonarqube_overview_AF09.png) | PR6 sonarqube overview | review and merge (fix PR) | CR-02 |
| [R4_F10_sonarqube_api_measures_after_PR6_AF25.txt](4_Fixes_after_action_plan/R4_F10_sonarqube_api_measures_after_PR6_AF25.txt) | sonarqube api measures after PR6 | after fix | CR-02 |
| [R4_F11_PR6_merged_with_approval_AF119.png](4_Fixes_after_action_plan/R4_F11_PR6_merged_with_approval_AF119.png) | PR6 merged with approval | review and merge (fix PR) | CR-02 |

## 5. Member documents

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R4_D01_README_R4-01.txt](5_Member_documents/R4_D01_README_R4-01.txt) | README | member document | control rows above |
| [R4_D02_Sansiluni_Action_Plan_updated.docx](5_Member_documents/R4_D02_Sansiluni_Action_Plan_updated.docx) | R4 Sansiluni action plan (updated 28 Dec) | member document | control rows above |
| [R4_D03_R4_Evidence_Index_updated.pdf](5_Member_documents/R4_D03_R4_Evidence_Index_updated.pdf) | R4 evidence index (updated 28 Dec, final code main 8bb86d7): every R4 control, where it is in the code, and its test evidence | member document | control rows above |
| [R4_D04_R4_commit_log_R4EV.txt](5_Member_documents/R4_D04_R4_commit_log_R4EV.txt) | R4 commit log (commits of PR #1, #2 and #6) | member document | control rows above |

