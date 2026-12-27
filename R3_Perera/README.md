# R3 Perera W.A.D.R.U. (225082L)

**Risk:** R3: missing input validation, output encoding and security headers

**Control pull request(s):** #9 (input validation, output encoding, security headers)

**Fix pull request(s) after the action plan:** #19 (SAST-10, CR-17, DAST-04, DAST-05, DAST-06), #22 (DAST-14, DAST-16, DAST-17, CR-30, CR-31)

**Action plan IDs fixed after the action plan:** SAST-10, CR-17, CR-30, CR-31, DAST-04, DAST-05, DAST-06, DAST-14, DAST-16, DAST-17

**Control rows in the 24 Dec action plan (Group/Documents):** AP-26, AP-39 to AP-47, AP-55 to AP-58

File names: `<member>_<folder letter><number>_<what it shows>_<original evidence number>`. B = before control, A = after control, M = review and merge, F = fix after the action plan, D = document. The original evidence number at the end (for example `AF18` or `R2-05`) is the number used in the report and in the earlier evidence zip; `FILE_MAP.csv` in the top folder lists the old and new path of every file.

## 1. Before the control

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R3_B01_before_01_missing_security_headers_R3-02.png](1_Before_control/R3_B01_before_01_missing_security_headers_R3-02.png) | R3 before 01 missing security headers | before control | control rows above |
| [R3_B02_before_02_invalid_email_accepted_R3-03.png](1_Before_control/R3_B02_before_02_invalid_email_accepted_R3-03.png) | R3 before 02 invalid email accepted | before control | control rows above |
| [R3_B03_before_03_excessive_input_length_R3-04.png](1_Before_control/R3_B03_before_03_excessive_input_length_R3-04.png) | R3 before 03 excessive input length | before control | control rows above |
| [R3_B04_before_04_malformed_json_R3-05.png](1_Before_control/R3_B04_before_04_malformed_json_R3-05.png) | R3 before 04 malformed json | before control | control rows above |
| [R3_B05_before_05_clickjacking_R3-06.png](1_Before_control/R3_B05_before_05_clickjacking_R3-06.png) | R3 before 05 clickjacking | before control | control rows above |
| [R3_B06_before_06_html_input_R3-07.png](1_Before_control/R3_B06_before_06_html_input_R3-07.png) | R3 before 06 html input | before control | control rows above |
| [R3_B07_before_07_html_rendering_code_01_R3-08.png](1_Before_control/R3_B07_before_07_html_rendering_code_01_R3-08.png) | R3 before 07 html rendering code 01 | before control | control rows above |
| [R3_B08_before_07_html_rendering_code_02_R3-09.png](1_Before_control/R3_B08_before_07_html_rendering_code_02_R3-09.png) | R3 before 07 html rendering code 02 | before control | control rows above |
| [R3_B09_before_07_html_stored_R3-10.png](1_Before_control/R3_B09_before_07_html_stored_R3-10.png) | R3 before 07 html stored | before control | control rows above |
| [R3_B10_before_08_validation_audit_log_R3-11.png](1_Before_control/R3_B10_before_08_validation_audit_log_R3-11.png) | R3 before 08 validation audit log | before control | control rows above |
| [R3_B11_before_09_email_output_encoding_01_R3-12.png](1_Before_control/R3_B11_before_09_email_output_encoding_01_R3-12.png) | R3 before 09 email output encoding 01 | before control | control rows above |
| [R3_B12_before_09_email_output_encoding_02_R3-13.png](1_Before_control/R3_B12_before_09_email_output_encoding_02_R3-13.png) | R3 before 09 email output encoding 02 | before control | control rows above |
| [R3_B13_before_10_git_baseline_R3-14.png](1_Before_control/R3_B13_before_10_git_baseline_R3-14.png) | R3 before 10 git baseline | before control | control rows above |
| [R3_B14_ZAP_api_scan_CORP_reference_R3-62.txt](1_Before_control/R3_B14_ZAP_api_scan_CORP_reference_R3-62.txt) | R3 ZAP api scan CORP reference | before control | control rows above |
| [R3_B15_ZAP_header_alerts_before_reference_R3-63.png](1_Before_control/R3_B15_ZAP_header_alerts_before_reference_R3-63.png) | R3 ZAP header alerts before reference | before control | control rows above |
| [R3_B16_ZAP_header_alerts_before_reference_R3-64.txt](1_Before_control/R3_B16_ZAP_header_alerts_before_reference_R3-64.txt) | R3 ZAP header alerts before reference | before control | control rows above |
| [R3_B17_before_headers_reference_R3-65.txt](1_Before_control/R3_B17_before_headers_reference_R3-65.txt) | R3 before headers reference | before control | control rows above |

## 2. After the control

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R3_A01_after_02_invalid_email_rejected_R3-15.png](2_After_control/R3_A01_after_02_invalid_email_rejected_R3-15.png) | R3 after 02 invalid email rejected | after control | control rows above |
| [R3_A02_after_03_excessive_input_length_rejected_R3-16.png](2_After_control/R3_A02_after_03_excessive_input_length_rejected_R3-16.png) | R3 after 03 excessive input length rejected | after control | control rows above |
| [R3_A03_after_04_malformed_json_rejected_R3-17.png](2_After_control/R3_A03_after_04_malformed_json_rejected_R3-17.png) | R3 after 04 malformed json rejected | after control | control rows above |
| [R3_A04_after_08_validation_audit_log_R3-18.png](2_After_control/R3_A04_after_08_validation_audit_log_R3-18.png) | R3 after 08 validation audit log | after control | control rows above |
| [R3_A05_after_11_oversized_request_rejected_R3-19.png](2_After_control/R3_A05_after_11_oversized_request_rejected_R3-19.png) | R3 after 11 oversized request rejected | after control | control rows above |
| [R3_A06_after_12_valid_contact_submission_R3-20.png](2_After_control/R3_A06_after_12_valid_contact_submission_R3-20.png) | R3 after 12 valid contact submission | after control | control rows above |
| [R3_A07_after_13_contact_database_verification_R3-21.png](2_After_control/R3_A07_after_13_contact_database_verification_R3-21.png) | R3 after 13 contact database verification | after control | control rows above |
| [R3_A08_after_14_log_injection_rejected_R3-22.png](2_After_control/R3_A08_after_14_log_injection_rejected_R3-22.png) | R3 after 14 log injection rejected | after control | control rows above |
| [R3_A09_after_15_log_injection_prevention_R3-23.png](2_After_control/R3_A09_after_15_log_injection_prevention_R3-23.png) | R3 after 15 log injection prevention | after control | control rows above |
| [R3_A10_after_16_invalid_booking_guest_count_R3-24.png](2_After_control/R3_A10_after_16_invalid_booking_guest_count_R3-24.png) | R3 after 16 invalid booking guest count | after control | control rows above |
| [R3_A11_after_17_invalid_booking_dates_R3-25.png](2_After_control/R3_A11_after_17_invalid_booking_dates_R3-25.png) | R3 after 17 invalid booking dates | after control | control rows above |
| [R3_A12_after_18_invalid_payment_method_R3-26.png](2_After_control/R3_A12_after_18_invalid_payment_method_R3-26.png) | R3 after 18 invalid payment method | after control | control rows above |
| [R3_A13_after_19_booking_validation_audit_log_R3-27.png](2_After_control/R3_A13_after_19_booking_validation_audit_log_R3-27.png) | R3 after 19 booking validation audit log | after control | control rows above |
| [R3_A14_after_20_room_capacity_validation_R3-28.png](2_After_control/R3_A14_after_20_room_capacity_validation_R3-28.png) | R3 after 20 room capacity validation | after control | control rows above |
| [R3_A15_after_21_valid_booking_submission_R3-29.png](2_After_control/R3_A15_after_21_valid_booking_submission_R3-29.png) | R3 after 21 valid booking submission | after control | control rows above |
| [R3_A16_after_22_booking_database_verification_R3-30.png](2_After_control/R3_A16_after_22_booking_database_verification_R3-30.png) | R3 after 22 booking database verification | after control | control rows above |
| [R3_A17_after_23_room_capacity_audit_log_R3-31.png](2_After_control/R3_A17_after_23_room_capacity_audit_log_R3-31.png) | R3 after 23 room capacity audit log | after control | control rows above |
| [R3_A18_after_24_unauthenticated_review_rejected_R3-32.png](2_After_control/R3_A18_after_24_unauthenticated_review_rejected_R3-32.png) | R3 after 24 unauthenticated review rejected | after control | control rows above |
| [R3_A19_after_25_review_input_validation_R3-33.png](2_After_control/R3_A19_after_25_review_input_validation_R3-33.png) | R3 after 25 review input validation | after control | control rows above |
| [R3_A20_after_26_review_validation_audit_log_R3-34.png](2_After_control/R3_A20_after_26_review_validation_audit_log_R3-34.png) | R3 after 26 review validation audit log | after control | control rows above |
| [R3_A21_after_27_review_test_booking_setup_R3-35.png](2_After_control/R3_A21_after_27_review_test_booking_setup_R3-35.png) | R3 after 27 review test booking setup | after control | control rows above |
| [R3_A22_after_27a_review_booking_eligibility_R3-36.png](2_After_control/R3_A22_after_27a_review_booking_eligibility_R3-36.png) | R3 after 27a review booking eligibility | after control | control rows above |
| [R3_A23_after_28_review_business_rule_testing_R3-37.png](2_After_control/R3_A23_after_28_review_business_rule_testing_R3-37.png) | R3 after 28 review business rule testing | after control | control rows above |
| [R3_A24_after_29_review_database_verification_R3-38.png](2_After_control/R3_A24_after_29_review_database_verification_R3-38.png) | R3 after 29 review database verification | after control | control rows above |
| [R3_A25_after_30_output_rendering_code_review_R3-39.png](2_After_control/R3_A25_after_30_output_rendering_code_review_R3-39.png) | R3 after 30 output rendering code review | after control | control rows above |
| [R3_A26_after_31_html_input_submission_R3-40.png](2_After_control/R3_A26_after_31_html_input_submission_R3-40.png) | R3 after 31 html input submission | after control | control rows above |
| [R3_A27_after_32_html_input_database_verification_R3-41.png](2_After_control/R3_A27_after_32_html_input_database_verification_R3-41.png) | R3 after 32 html input database verification | after control | control rows above |
| [R3_A28_after_33_safe_text_component_tests_R3-42.png](2_After_control/R3_A28_after_33_safe_text_component_tests_R3-42.png) | R3 after 33 safe text component tests | after control | control rows above |
| [R3_A29_after_33a_safe_text_component_integration_R3-43.png](2_After_control/R3_A29_after_33a_safe_text_component_integration_R3-43.png) | R3 after 33a safe text component integration | after control | control rows above |
| [R3_A30_after_34_email_output_encoding_tests_R3-44.png](2_After_control/R3_A30_after_34_email_output_encoding_tests_R3-44.png) | R3 after 34 email output encoding tests | after control | control rows above |
| [R3_A31_after_35_email_template_encoding_integration_R3-45.png](2_After_control/R3_A31_after_35_email_template_encoding_integration_R3-45.png) | R3 after 35 email template encoding integration | after control | control rows above |
| [R3_A32_after_36_email_encoding_regression_verification_R3-46.png](2_After_control/R3_A32_after_36_email_encoding_regression_verification_R3-46.png) | R3 after 36 email encoding regression verification | after control | control rows above |
| [R3_A33_after_37_newsletter_sanitization_tests_R3-47.png](2_After_control/R3_A33_after_37_newsletter_sanitization_tests_R3-47.png) | R3 after 37 newsletter sanitization tests | after control | control rows above |
| [R3_A34_after_38_newsletter_sanitization_integration_R3-48.png](2_After_control/R3_A34_after_38_newsletter_sanitization_integration_R3-48.png) | R3 after 38 newsletter sanitization integration | after control | control rows above |
| [R3_A35_after_39_newsletter_regression_verification_R3-49.png](2_After_control/R3_A35_after_39_newsletter_regression_verification_R3-49.png) | R3 after 39 newsletter regression verification | after control | control rows above |
| [R3_A36_after_40_security_headers_verification_R3-50.png](2_After_control/R3_A36_after_40_security_headers_verification_R3-50.png) | R3 after 40 security headers verification | after control | control rows above |
| [R3_A37_after_41_csp_inline_script_blocked_R3-51.png](2_After_control/R3_A37_after_41_csp_inline_script_blocked_R3-51.png) | R3 after 41 csp inline script blocked | after control | control rows above |
| [R3_A38_after_42_clickjacking_blocked_R3-52.png](2_After_control/R3_A38_after_42_clickjacking_blocked_R3-52.png) | R3 after 42 clickjacking blocked | after control | control rows above |
| [R3_A39_after_44_production_build_R3-53.png](2_After_control/R3_A39_after_44_production_build_R3-53.png) | R3 after 44 production build | after control | control rows above |
| [R3_A40_after_45_production_security_headers_R3-54.png](2_After_control/R3_A40_after_45_production_security_headers_R3-54.png) | R3 after 45 production security headers | after control | control rows above |

## 3. Review and merge of the control pull request

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R3_M01_T01_production_build_PR9TEST-01.png](3_Review_and_merge/R3_M01_T01_production_build_PR9TEST-01.png) | production build (next build) succeeded | review and merge (control PR) | control rows above |
| [R3_M02_T01_production_build_PR9TEST-02.txt](3_Review_and_merge/R3_M02_T01_production_build_PR9TEST-02.txt) | production build (next build) succeeded | review and merge (control PR) | control rows above |
| [R3_M03_T02_live_headers_validation_receipts_PR9TEST-03.png](3_Review_and_merge/R3_M03_T02_live_headers_validation_receipts_PR9TEST-03.png) | production server: CSP with nonce, frame-ancestors none, X-Frame-Options DENY, nosniff, Referrer-Policy; 7 bad bookings rejected (400); R2 receipt flow 403/403/200 for guest and registered user | review and merge (control PR) | control rows above |
| [R3_M04_T02_live_headers_validation_receipts_PR9TEST-04.txt](3_Review_and_merge/R3_M04_T02_live_headers_validation_receipts_PR9TEST-04.txt) | production server: CSP with nonce, frame-ancestors none, X-Frame-Options DENY, nosniff, Referrer-Policy; 7 bad bookings rejected (400); R2 receipt flow 403/403/200 for guest and registered user | review and merge (control PR) | control rows above |
| [R3_M05_T03_typecheck_unit_tests_PR9TEST-05.png](3_Review_and_merge/R3_M05_T03_typecheck_unit_tests_PR9TEST-05.png) | tsc 0 errors; R3 tests 33/33; R2 tests 7/7 | review and merge (control PR) | control rows above |
| [R3_M06_T03_typecheck_unit_tests_PR9TEST-06.txt](3_Review_and_merge/R3_M06_T03_typecheck_unit_tests_PR9TEST-06.txt) | tsc 0 errors; R3 tests 33/33; R2 tests 7/7 | review and merge (control PR) | control rows above |
| [R3_M07_P03_review_approved_leader_PRREVIEW-04.png](3_Review_and_merge/R3_M07_P03_review_approved_leader_PRREVIEW-04.png) | leader's approving review on PR #9 (R3) listing the tests; assigned reviewer unavailable | review and merge (control PR) | control rows above |
| [R3_M08_P04_merged_PRREVIEW-05.png](3_Review_and_merge/R3_M08_P04_merged_PRREVIEW-05.png) | PR #9 merged into main with a merge commit (59e9227, 23 Dec) | review and merge (control PR) | control rows above |
| [R3_M09_after_46_pull_request_created_R3-55.png](3_Review_and_merge/R3_M09_after_46_pull_request_created_R3-55.png) | R3 after 46 pull request created | review and merge (control PR) | control rows above |
| [R3_M10_after_47_pull_request_files_changed_R3-56.png](3_Review_and_merge/R3_M10_after_47_pull_request_files_changed_R3-56.png) | R3 after 47 pull request files changed | review and merge (control PR) | control rows above |
| [R3_M11_phase02_01_branch_created_R3-57.png](3_Review_and_merge/R3_M11_phase02_01_branch_created_R3-57.png) | R3 phase02 01 branch created | review and merge (control PR) | control rows above |

## 4. Fixes after the action plan

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R3_F00_01_guide_precheck_before_after_FIXBEFORE-03.png](4_Fixes_after_action_plan/R3_F00_01_guide_precheck_before_after_FIXBEFORE-03.png) | leader pre-check of the R3 fix guide on a test copy (test DB, later dropped): empty-phone 500 -> 200, X-Powered-By removed, Permissions-Policy/COOP/CORP added, tsc 0 errors, R3 tests 33/33; changes reverted | before fix | before evidence for open fixes (AP-07 R2, AP-41/AP-26/AP-45/AP-46/AP-47 R3) |
| [R3_F00_02_guide_precheck_before_after_FIXBEFORE-04.txt](4_Fixes_after_action_plan/R3_F00_02_guide_precheck_before_after_FIXBEFORE-04.txt) | leader pre-check of the R3 fix guide on a test copy (test DB, later dropped): empty-phone 500 -> 200, X-Powered-By removed, Permissions-Policy/COOP/CORP added, tsc 0 errors, R3 tests 33/33; changes reverted | before fix | before evidence for open fixes (AP-07 R2, AP-41/AP-26/AP-45/AP-46/AP-47 R3) |
| [R3_F01_PR19_overview_AF30.png](4_Fixes_after_action_plan/R3_F01_PR19_overview_AF30.png) | PR19 overview | review and merge (fix PR) | CR-17, DAST-04, DAST-05, DAST-06, SAST-10 |
| [R3_F02_PR19_files_changed_diff_AF32.png](4_Fixes_after_action_plan/R3_F02_PR19_files_changed_diff_AF32.png) | PR19 files changed diff | after fix | CR-17, DAST-04, DAST-05, DAST-06, SAST-10 |
| [R3_F03_PR19_headers_before_main_AF33.png](4_Fixes_after_action_plan/R3_F03_PR19_headers_before_main_AF33.png) | PR19 headers before main | before fix | DAST-04, DAST-05, DAST-06 |
| [R3_F04_PR19_headers_after_AF34.png](4_Fixes_after_action_plan/R3_F04_PR19_headers_after_AF34.png) | PR19 headers after | after fix | DAST-04, DAST-05, DAST-06 |
| [R3_F05_PR19_browser_checks_before_after_AF35.png](4_Fixes_after_action_plan/R3_F05_PR19_browser_checks_before_after_AF35.png) | PR19 browser checks before after | before fix | CR-17, DAST-05 |
| [R3_F06_PR19_after_contact_google_maps_frame_AF36.png](4_Fixes_after_action_plan/R3_F06_PR19_after_contact_google_maps_frame_AF36.png) | PR19 after contact google maps frame | after fix | DAST-05 |
| [R3_F07_PR19_after_admin_cloudinary_avatar_AF37.png](4_Fixes_after_action_plan/R3_F07_PR19_after_admin_cloudinary_avatar_AF37.png) | PR19 after admin cloudinary avatar | after fix | DAST-05 |
| [R3_F08_PR19_after_google_signin_redirect_started_AF38.png](4_Fixes_after_action_plan/R3_F08_PR19_after_google_signin_redirect_started_AF38.png) | PR19 after google signin redirect started | after fix | DAST-05 |
| [R3_F09_PR19_after_payhere_sandbox_redirect_started_AF39.png](4_Fixes_after_action_plan/R3_F09_PR19_after_payhere_sandbox_redirect_started_AF39.png) | PR19 after payhere sandbox redirect started | after fix | DAST-05 |
| [R3_F10_PR19_checks_summary_AF40.png](4_Fixes_after_action_plan/R3_F10_PR19_checks_summary_AF40.png) | PR19 checks summary | review and merge (fix PR) | CR-17, DAST-04, DAST-05, DAST-06, SAST-10 |
| [R3_F11_PR19_headers_before_raw_AF41.txt](4_Fixes_after_action_plan/R3_F11_PR19_headers_before_raw_AF41.txt) | PR19 headers before raw | before fix | DAST-04, DAST-05, DAST-06 |
| [R3_F12_PR19_headers_after_raw_AF42.txt](4_Fixes_after_action_plan/R3_F12_PR19_headers_after_raw_AF42.txt) | PR19 headers after raw | after fix | DAST-04, DAST-05, DAST-06 |
| [R3_F13_PR19_sonarqube_workflow_run_AF43.png](4_Fixes_after_action_plan/R3_F13_PR19_sonarqube_workflow_run_AF43.png) | PR19 sonarqube workflow run | after fix | SAST-10 |
| [R3_F14_PR19_sonarqube_overview_AF44.png](4_Fixes_after_action_plan/R3_F14_PR19_sonarqube_overview_AF44.png) | PR19 sonarqube overview | review and merge (fix PR) | SAST-10 |
| [R3_F15_PR19_S3516_issue_fixed_AF45.png](4_Fixes_after_action_plan/R3_F15_PR19_S3516_issue_fixed_AF45.png) | PR19 S3516 issue fixed | after fix | SAST-10 |
| [R3_F16_PR19_approved_review_AF46.png](4_Fixes_after_action_plan/R3_F16_PR19_approved_review_AF46.png) | PR19 approved review | review and merge (fix PR) | CR-17, DAST-04, DAST-05, DAST-06, SAST-10 |
| [R3_F17_PR19_merged_AF47.png](4_Fixes_after_action_plan/R3_F17_PR19_merged_AF47.png) | PR19 merged | review and merge (fix PR) | CR-17, DAST-04, DAST-05, DAST-06, SAST-10 |
| [R3_F18_sonarqube_api_measures_after_PR19_AF48.txt](4_Fixes_after_action_plan/R3_F18_sonarqube_api_measures_after_PR19_AF48.txt) | sonarqube api measures after PR19 | after fix | SAST-10 |
| [R3_F19_sonarqube_api_S3516_after_PR19_AF49.txt](4_Fixes_after_action_plan/R3_F19_sonarqube_api_S3516_after_PR19_AF49.txt) | sonarqube api S3516 after PR19 | after fix | SAST-10 |
| [R3_F20_sonarqube_api_new_code_issues_after_PR19_AF50.txt](4_Fixes_after_action_plan/R3_F20_sonarqube_api_new_code_issues_after_PR19_AF50.txt) | sonarqube api new code issues after PR19 (member e-mail or phone masked) | after fix | SAST-10 |
| [R3_F21_PR22_overview_AF86.png](4_Fixes_after_action_plan/R3_F21_PR22_overview_AF86.png) | PR22 overview | review and merge (fix PR) | CR-30, CR-31, DAST-14, DAST-16, DAST-17 |
| [R3_F22_PR22_files_changed_AF87.png](4_Fixes_after_action_plan/R3_F22_PR22_files_changed_AF87.png) | PR22 files changed | after fix | CR-30, CR-31, DAST-14, DAST-16, DAST-17 |
| [R3_F23_PR22_headers_before_main_AF88.png](4_Fixes_after_action_plan/R3_F23_PR22_headers_before_main_AF88.png) | PR22 headers before main | before fix | CR-30, CR-31, DAST-14, DAST-16, DAST-17 |
| [R3_F24_PR22_headers_after_AF89.png](4_Fixes_after_action_plan/R3_F24_PR22_headers_after_AF89.png) | PR22 headers after | after fix | CR-30, CR-31, DAST-14, DAST-16, DAST-17 |
| [R3_F25_PR22_browser_checks_before_after_AF90.png](4_Fixes_after_action_plan/R3_F25_PR22_browser_checks_before_after_AF90.png) | PR22 browser checks before after | before fix | CR-30, CR-31, DAST-14, DAST-16, DAST-17 |
| [R3_F26_PR22_before_signout_page_AF91.png](4_Fixes_after_action_plan/R3_F26_PR22_before_signout_page_AF91.png) | PR22 before signout page | before fix | CR-30, CR-31, DAST-14, DAST-16, DAST-17, NEW-03 |
| [R3_F27_PR22_before_error_page_AF91b.png](4_Fixes_after_action_plan/R3_F27_PR22_before_error_page_AF91b.png) | PR22 before error page | before fix | CR-30, CR-31, DAST-14, DAST-16, DAST-17, NEW-03 |
| [R3_F28_PR22_after_signout_page_unstyled_AF92.png](4_Fixes_after_action_plan/R3_F28_PR22_after_signout_page_unstyled_AF92.png) | PR22 after signout page unstyled | after fix | CR-30, CR-31, DAST-14, DAST-16, DAST-17, NEW-03 |
| [R3_F29_PR22_after_error_page_unstyled_AF92b.png](4_Fixes_after_action_plan/R3_F29_PR22_after_error_page_unstyled_AF92b.png) | PR22 after error page unstyled | after fix | CR-30, CR-31, DAST-14, DAST-16, DAST-17, NEW-03 |
| [R3_F30_PR22_after_CR30_admin_messages_escaped_AF93.png](4_Fixes_after_action_plan/R3_F30_PR22_after_CR30_admin_messages_escaped_AF93.png) | PR22 after CR30 admin messages escaped | after fix | CR-30, CR-31, DAST-14, DAST-16, DAST-17 |
| [R3_F31_PR22_checks_summary_AF94.png](4_Fixes_after_action_plan/R3_F31_PR22_checks_summary_AF94.png) | PR22 checks summary | review and merge (fix PR) | CR-30, CR-31, DAST-14, DAST-16, DAST-17 |
| [R3_F32_PR22_headers_before_raw_AF95.txt](4_Fixes_after_action_plan/R3_F32_PR22_headers_before_raw_AF95.txt) | PR22 headers before raw | before fix | CR-30, CR-31, DAST-14, DAST-16, DAST-17 |
| [R3_F33_PR22_headers_after_raw_AF96.txt](4_Fixes_after_action_plan/R3_F33_PR22_headers_after_raw_AF96.txt) | PR22 headers after raw | after fix | CR-30, CR-31, DAST-14, DAST-16, DAST-17 |
| [R3_F34_PR22_changes_requested_review_AF97.png](4_Fixes_after_action_plan/R3_F34_PR22_changes_requested_review_AF97.png) | PR22 changes requested review | review and merge (fix PR) | CR-30, CR-31, DAST-14, DAST-16, DAST-17 |
| [R3_F35_PR22_approved_review_AF106.png](4_Fixes_after_action_plan/R3_F35_PR22_approved_review_AF106.png) | PR22 approved review | review and merge (fix PR) | CR-30, CR-31, DAST-14, DAST-16, DAST-17 |
| [R3_F36_PR22_merged_with_approval_AF122.png](4_Fixes_after_action_plan/R3_F36_PR22_merged_with_approval_AF122.png) | PR22 merged with approval | review and merge (fix PR) | DAST-14, DAST-16, DAST-17, CR-30, CR-31 |

## 5. Member documents

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R3_D01_Secure_Coding_R3-01.pdf](5_Member_documents/R3_D01_Secure_Coding_R3-01.pdf) | R3 Secure Coding | member document | control rows above |
| [R3_D02_Action_Plan_Rows_R3-58.docx](5_Member_documents/R3_D02_Action_Plan_Rows_R3-58.docx) | R3 Action Plan Rows | member document | control rows above |
| [R3_D03_Evidence_Checklist_R3-59.txt](5_Member_documents/R3_D03_Evidence_Checklist_R3-59.txt) | R3 Evidence Checklist | member document | control rows above |
| [R3_D04_Fix_Guide_R3-60.docx](5_Member_documents/R3_D04_Fix_Guide_R3-60.docx) | R3 Fix Guide | member document | control rows above |

