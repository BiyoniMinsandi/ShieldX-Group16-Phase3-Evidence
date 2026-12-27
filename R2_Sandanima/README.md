# R2 Sandanima H.A.E. (225099U)

**Risk:** R2: insecure file and receipt upload

**Control pull request(s):** #7 (secure file upload and receipt integrity)

**Fix pull request(s) after the action plan:** #14 (SAST-07, CR-09)

**Action plan IDs fixed after the action plan:** SAST-07, CR-09

**Control rows in the 24 Dec action plan (Group/Documents):** AP-07, AP-16 to AP-20

File names: `<member>_<folder letter><number>_<what it shows>_<original evidence number>`. B = before control, A = after control, M = review and merge, F = fix after the action plan, D = document. The original evidence number at the end (for example `AF18` or `R2-05`) is the number used in the report and in the earlier evidence zip; `FILE_MAP.csv` in the top folder lists the old and new path of every file.

The TC3 and TC8 retests after the fixes (AF_133 to AF_136) are the last four files in 4_Fixes_after_action_plan.

## 1. Before the control

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R2_B01_B01_before-upload_receipt_no_auth_R2-03.png](1_Before_control/R2_B01_B01_before-upload_receipt_no_auth_R2-03.png) | B01 before upload receipt no auth | before control | control rows above |
| [R2_B02_B02_before-upload_receipt_no_cookies_R2-04.png](1_Before_control/R2_B02_B02_before-upload_receipt_no_cookies_R2-04.png) | B02 before upload receipt no cookies | before control | control rows above |
| [R2_B03_B03_TC01_Before_Unauthorized_Receipt_R2-05.png](1_Before_control/R2_B03_B03_TC01_Before_Unauthorized_Receipt_R2-05.png) | B03 R2 TC01 Before Unauthorized Receipt | before control | control rows above |
| [R2_B04_B04_TC02_Before_Ownership_Code_R2-06.png](1_Before_control/R2_B04_B04_TC02_Before_Ownership_Code_R2-06.png) | B04 R2 TC02 Before Ownership Code | before control | control rows above |
| [R2_B05_B05_TC04_Before_Receipt_Overwrite_Code_R2-07.png](1_Before_control/R2_B05_B05_TC04_Before_Receipt_Overwrite_Code_R2-07.png) | B05 R2 TC04 Before Receipt Overwrite Code | before control | control rows above |
| [R2_B06_B06_TC05_TC06_Before_Frontend_Validation_R2-08.png](1_Before_control/R2_B06_B06_TC05_TC06_Before_Frontend_Validation_R2-08.png) | B06 R2 TC05 TC06 Before Frontend Validation | before control | control rows above |
| [R2_B07_B07_TC07_Before_Receipt_Link_Code_R2-09.png](1_Before_control/R2_B07_B07_TC07_Before_Receipt_Link_Code_R2-09.png) | B07 R2 TC07 Before Receipt Link Code | before control | control rows above |
| [R2_B08_B08_TC12_Before_Guest_Receipt_Link_R2-10.png](1_Before_control/R2_B08_B08_TC12_Before_Guest_Receipt_Link_R2-10.png) | B08 R2 TC12 Before Guest Receipt Link | before control | control rows above |

## 2. After the control

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R2_A01_A01_After_Valid_Receipt_Upload-with_receipt_R2-11.png](2_After_control/R2_A01_A01_After_Valid_Receipt_Upload-with_receipt_R2-11.png) | A01 R2 After Valid Receipt Upload with receipt | after control | control rows above |
| [R2_A02_A02_After_Pending_Receipt_Replacement_R2-12.png](2_After_control/R2_A02_A02_After_Pending_Receipt_Replacement_R2-12.png) | A02 R2 After Pending Receipt Replacement | after control | control rows above |
| [R2_A03_A03_After_Valid_Receipt_Without_Image_R2-13.png](2_After_control/R2_A03_A03_After_Valid_Receipt_Without_Image_R2-13.png) | A03 R2 After Valid Receipt Without Image | after control | control rows above |
| [R2_A04_A04_After_Upload_Grant_Consumed_R2-14.png](2_After_control/R2_A04_A04_After_Upload_Grant_Consumed_R2-14.png) | A04 R2 After Upload Grant Consumed | after control | control rows above |
| [R2_A05_A05_After_Receipt_Image_Preservation_R2-15.png](2_After_control/R2_A05_A05_After_Receipt_Image_Preservation_R2-15.png) | A05 R2 After Receipt Image Preservation | after control | control rows above |
| [R2_A06_A06_After_Secure_Receipt_Transaction_R2-16.png](2_After_control/R2_A06_A06_After_Secure_Receipt_Transaction_R2-16.png) | A06 R2 After Secure Receipt Transaction | after control | control rows above |
| [R2_A07_A07_After_Transactional_Receipt_Protection_R2-17.png](2_After_control/R2_A07_A07_After_Transactional_Receipt_Protection_R2-17.png) | A07 R2 After Transactional Receipt Protection | after control | control rows above |
| [R2_A08_A08_TC05_TC06_After_File_Validation_Helper_Code-1_R2-18.png](2_After_control/R2_A08_A08_TC05_TC06_After_File_Validation_Helper_Code-1_R2-18.png) | A08 R2 TC05 TC06 After File Validation Helper Code 1 | after control | control rows above |
| [R2_A09_A09_TC07_After_Trusted_Asset_Verification_Code_R2-19.png](2_After_control/R2_A09_A09_TC07_After_Trusted_Asset_Verification_Code_R2-19.png) | A09 R2 TC07 After Trusted Asset Verification Code | after control | control rows above |
| [R2_A10_A10_TC02_After_Upload_Grant_Authorization_R2-20.png](2_After_control/R2_A10_A10_TC02_After_Upload_Grant_Authorization_R2-20.png) | A10 R2 TC02 After Upload Grant Authorization | after control | control rows above |
| [R2_A11_A11_After_Security_Audit_Helper_R2-21.png](2_After_control/R2_A11_A11_After_Security_Audit_Helper_R2-21.png) | A11 R2 After Security Audit Helper | after control | control rows above |
| [R2_A12_A12_After_Upload_Grant_Verification_Code_R2-22.png](2_After_control/R2_A12_A12_After_Upload_Grant_Verification_Code_R2-22.png) | A12 R2 After Upload Grant Verification Code | after control | control rows above |
| [R2_A13_A13_Final_Registered_Guest_Booking_R2-23.png](2_After_control/R2_A13_A13_Final_Registered_Guest_Booking_R2-23.png) | A13 R2 Final Registered Guest Booking | after control | control rows above |
| [R2_A14_A13_Final_Registered_Guest_Booking_R2-24.webp](2_After_control/R2_A14_A13_Final_Registered_Guest_Booking_R2-24.webp) | A13 R2 Final Registered Guest Booking | after control | control rows above |
| [R2_A15_A14_Final_Registered_Guest_Receipt_R2-25.png](2_After_control/R2_A15_A14_Final_Registered_Guest_Receipt_R2-25.png) | A14 R2 Final Registered Guest Receipt | after control | control rows above |
| [R2_A16_A14_Final_Registered_Guest_Receipt_R2-26.webp](2_After_control/R2_A16_A14_Final_Registered_Guest_Receipt_R2-26.webp) | A14 R2 Final Registered Guest Receipt | after control | control rows above |
| [R2_A17_A15_Final_Receipt_Audit_Events_R2-27.png](2_After_control/R2_A17_A15_Final_Receipt_Audit_Events_R2-27.png) | A15 R2 Final Receipt Audit Events | after control | control rows above |
| [R2_A18_A15_Final_Receipt_Audit_Events_R2-28.webp](2_After_control/R2_A18_A15_Final_Receipt_Audit_Events_R2-28.webp) | A15 R2 Final Receipt Audit Events | after control | control rows above |
| [R2_A19_A16_Final_Booking_Ownership_Code_R2-29.png](2_After_control/R2_A19_A16_Final_Booking_Ownership_Code_R2-29.png) | A16 R2 Final Booking Ownership Code | after control | control rows above |
| [R2_A20_A16_Final_Booking_Ownership_Code_R2-30.webp](2_After_control/R2_A20_A16_Final_Booking_Ownership_Code_R2-30.webp) | A16 R2 Final Booking Ownership Code | after control | control rows above |
| [R2_A21_A17_Final_Receipt_Operation_Authorization_R2-31.png](2_After_control/R2_A21_A17_Final_Receipt_Operation_Authorization_R2-31.png) | A17 R2 Final Receipt Operation Authorization | after control | control rows above |
| [R2_A22_A17_Final_Receipt_Operation_Authorization_R2-32.webp](2_After_control/R2_A22_A17_Final_Receipt_Operation_Authorization_R2-32.webp) | A17 R2 Final Receipt Operation Authorization | after control | control rows above |
| [R2_A23_A18_Final_Guest_Receipt_Permissions_R2-33.png](2_After_control/R2_A23_A18_Final_Guest_Receipt_Permissions_R2-33.png) | A18 R2 Final Guest Receipt Permissions | after control | control rows above |
| [R2_A24_A18_Final_Guest_Receipt_Permissions_R2-34.webp](2_After_control/R2_A24_A18_Final_Guest_Receipt_Permissions_R2-34.webp) | A18 R2 Final Guest Receipt Permissions | after control | control rows above |
| [R2_A25_A19_R5_Shared_Booking_Access_Verification_R2-35.png](2_After_control/R2_A25_A19_R5_Shared_Booking_Access_Verification_R2-35.png) | A19 R2 R5 Shared Booking Access Verification | after control | control rows above |
| [R2_A26_A19_R5_Shared_Booking_Access_Verification_R2-36.webp](2_After_control/R2_A26_A19_R5_Shared_Booking_Access_Verification_R2-36.webp) | A19 R2 R5 Shared Booking Access Verification | after control | control rows above |
| [R2_A27_A20_Final_Upload_Grant_Lifecycle_R2-37.png](2_After_control/R2_A27_A20_Final_Upload_Grant_Lifecycle_R2-37.png) | A20 R2 Final Upload Grant Lifecycle | after control | control rows above |
| [R2_A28_A20_Final_Upload_Grant_Lifecycle_R2-38.webp](2_After_control/R2_A28_A20_Final_Upload_Grant_Lifecycle_R2-38.webp) | A20 R2 Final Upload Grant Lifecycle | after control | control rows above |
| [R2_A29_V01_Final_Implementation_Commit_R2-39.png](2_After_control/R2_A29_V01_Final_Implementation_Commit_R2-39.png) | V01 R2 Final Implementation Commit | after control | control rows above |
| [R2_A30_V02_Final_Prisma_Validation_R2-40.png](2_After_control/R2_A30_V02_Final_Prisma_Validation_R2-40.png) | V02 R2 Final Prisma Validation | after control | control rows above |
| [R2_A31_V03_Final_ESLint_Validation_R2-41.png](2_After_control/R2_A31_V03_Final_ESLint_Validation_R2-41.png) | V03 R2 Final ESLint Validation | after control | control rows above |
| [R2_A32_V04_Final_Build_Exit_Code_R2-42.png](2_After_control/R2_A32_V04_Final_Build_Exit_Code_R2-42.png) | V04 R2 Final Build Exit Code | after control | control rows above |
| [R2_A33_V05_Final_Commit_History_R2-43.png](2_After_control/R2_A33_V05_Final_Commit_History_R2-43.png) | V05 R2 Final Commit History | after control | control rows above |
| [R2_A34_V06_Final_Changed_Files_R2-44.png](2_After_control/R2_A34_V06_Final_Changed_Files_R2-44.png) | V06 R2 Final Changed Files | after control | control rows above |
| [R2_A35_V06_Final_Changed_Files_R2-45.webp](2_After_control/R2_A35_V06_Final_Changed_Files_R2-45.webp) | V06 R2 Final Changed Files | after control | control rows above |
| [R2_A36_V07_Final_Code_Contribution_R2-46.png](2_After_control/R2_A36_V07_Final_Code_Contribution_R2-46.png) | V07 R2 Final Code Contribution | after control | control rows above |
| [R2_A37_V07_Final_Code_Contribution_R2-47.webp](2_After_control/R2_A37_V07_Final_Code_Contribution_R2-47.webp) | V07 R2 Final Code Contribution | after control | control rows above |

## 3. Review and merge of the control pull request

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R2_M01_PR7_leader_test_results_PRREVIEW-01.txt](3_Review_and_merge/R2_M01_PR7_leader_test_results_PRREVIEW-01.txt) | leader's tests of PR #7 (R2) on a database copy: tsc 0 errors, R2 tests 7/7, token/ownership checks 403/200, approved receipt 409 | review and merge (control PR) | control rows above |
| [R2_M02_P03_review_approved_leader_PRREVIEW-02.png](3_Review_and_merge/R2_M02_P03_review_approved_leader_PRREVIEW-02.png) | leader's approving review on PR #7 (Imasha unavailable for re-approval) | review and merge (control PR) | control rows above |
| [R2_M03_P04_merged_PRREVIEW-03.png](3_Review_and_merge/R2_M03_P04_merged_PRREVIEW-03.png) | PR #7 merged into main with a merge commit (d965788, 18 Dec) | review and merge (control PR) | control rows above |
| [R2_M04_R01_Final_PR_Approval_R2-48.png](3_Review_and_merge/R2_M04_R01_Final_PR_Approval_R2-48.png) | R01 R2 Final PR Approval | review and merge (control PR) | control rows above |
| [R2_M05_R01_Final_PR_Approval_R2-49.webp](3_Review_and_merge/R2_M05_R01_Final_PR_Approval_R2-49.webp) | R01 R2 Final PR Approval | review and merge (control PR) | control rows above |
| [R2_M06_R02_Review_Given_Submitted_R2-50.png](3_Review_and_merge/R2_M06_R02_Review_Given_Submitted_R2-50.png) | R02 R2 Review Given R1 Submitted | review and merge (control PR) | control rows above |
| [R2_M07_R02_Review_Given_Submitted_R2-51.webp](3_Review_and_merge/R2_M07_R02_Review_Given_Submitted_R2-51.webp) | R02 R2 Review Given R1 Submitted | review and merge (control PR) | control rows above |
| [R2_M08_R03_CR01_Reviewer_Feedback_Response_R2-52.png](3_Review_and_merge/R2_M08_R03_CR01_Reviewer_Feedback_Response_R2-52.png) | R03 R2 CR01 Reviewer Feedback Response | review and merge (control PR) | control rows above |
| [R2_M09_R03_CR01_Reviewer_Feedback_Response_R2-53.webp](3_Review_and_merge/R2_M09_R03_CR01_Reviewer_Feedback_Response_R2-53.webp) | R03 R2 CR01 Reviewer Feedback Response | review and merge (control PR) | control rows above |
| [R2_M10_F01_CR01_After_Regression_Tests_R2-54.png](3_Review_and_merge/R2_M10_F01_CR01_After_Regression_Tests_R2-54.png) | F01 R2 CR01 After Regression Tests | review and merge (control PR) | control rows above |
| [R2_M11_F01_CR01_After_Regression_Tests_R2-55.webp](3_Review_and_merge/R2_M11_F01_CR01_After_Regression_Tests_R2-55.webp) | F01 R2 CR01 After Regression Tests | review and merge (control PR) | control rows above |
| [R2_M12_F02_CR01_After_TypeScript_Validation_R2-56.png](3_Review_and_merge/R2_M12_F02_CR01_After_TypeScript_Validation_R2-56.png) | F02 R2 CR01 After TypeScript Validation | review and merge (control PR) | control rows above |
| [R2_M13_F02_CR01_After_TypeScript_Validation_R2-57.webp](3_Review_and_merge/R2_M13_F02_CR01_After_TypeScript_Validation_R2-57.webp) | F02 R2 CR01 After TypeScript Validation | review and merge (control PR) | control rows above |
| [R2_M14_F03_CR01_After_Production_Build_R2-58.png](3_Review_and_merge/R2_M14_F03_CR01_After_Production_Build_R2-58.png) | F03 R2 CR01 After Production Build | review and merge (control PR) | control rows above |
| [R2_M15_F03_CR01_After_Production_Build_R2-59.webp](3_Review_and_merge/R2_M15_F03_CR01_After_Production_Build_R2-59.webp) | F03 R2 CR01 After Production Build | review and merge (control PR) | control rows above |
| [R2_M16_F04_CR01_Final_TypeScript_Validation_R2-60.png](3_Review_and_merge/R2_M16_F04_CR01_Final_TypeScript_Validation_R2-60.png) | F04 R2 CR01 Final TypeScript Validation | review and merge (control PR) | control rows above |
| [R2_M17_F04_CR01_Final_TypeScript_Validation_R2-61.webp](3_Review_and_merge/R2_M17_F04_CR01_Final_TypeScript_Validation_R2-61.webp) | F04 R2 CR01 Final TypeScript Validation | review and merge (control PR) | control rows above |
| [R2_M18_F05_CR01_Final_Staged_Changes_R2-62.png](3_Review_and_merge/R2_M18_F05_CR01_Final_Staged_Changes_R2-62.png) | F05 R2 CR01 Final Staged Changes | review and merge (control PR) | control rows above |
| [R2_M19_F05_CR01_Final_Staged_Changes_R2-63.webp](3_Review_and_merge/R2_M19_F05_CR01_Final_Staged_Changes_R2-63.webp) | F05 R2 CR01 Final Staged Changes | review and merge (control PR) | control rows above |
| [R2_M20_F06_CR01_Fix_Commit_R2-64.png](3_Review_and_merge/R2_M20_F06_CR01_Fix_Commit_R2-64.png) | F06 R2 CR01 Fix Commit | review and merge (control PR) | control rows above |
| [R2_M21_F06_CR01_Fix_Commit_R2-65.webp](3_Review_and_merge/R2_M21_F06_CR01_Fix_Commit_R2-65.webp) | F06 R2 CR01 Fix Commit | review and merge (control PR) | control rows above |
| [R2_M22_G01_CR01_Guest_Booking_Confirmation_R2-66.png](3_Review_and_merge/R2_M22_G01_CR01_Guest_Booking_Confirmation_R2-66.png) | G01 R2 CR01 Guest Booking Confirmation | review and merge (control PR) | control rows above |
| [R2_M23_G01_CR01_Guest_Booking_Confirmation_R2-67.webp](3_Review_and_merge/R2_M23_G01_CR01_Guest_Booking_Confirmation_R2-67.webp) | G01 R2 CR01 Guest Booking Confirmation | review and merge (control PR) | control rows above |
| [R2_M24_G02_CR01_Guest_Upload_Page_R2-68.png](3_Review_and_merge/R2_M24_G02_CR01_Guest_Upload_Page_R2-68.png) | G02 R2 CR01 Guest Upload Page | review and merge (control PR) | control rows above |
| [R2_M25_G02_CR01_Guest_Upload_Page_R2-69.webp](3_Review_and_merge/R2_M25_G02_CR01_Guest_Upload_Page_R2-69.webp) | G02 R2 CR01 Guest Upload Page | review and merge (control PR) | control rows above |
| [R2_M26_G03_CR01_Guest_Upload_Success_R2-70.png](3_Review_and_merge/R2_M26_G03_CR01_Guest_Upload_Success_R2-70.png) | G03 R2 CR01 Guest Upload Success | review and merge (control PR) | control rows above |
| [R2_M27_G03_CR01_Guest_Upload_Success_R2-71.webp](3_Review_and_merge/R2_M27_G03_CR01_Guest_Upload_Success_R2-71.webp) | G03 R2 CR01 Guest Upload Success | review and merge (control PR) | control rows above |
| [R2_M28_G04_CR01_Unregistered_Guest_Database_R2-72.png](3_Review_and_merge/R2_M28_G04_CR01_Unregistered_Guest_Database_R2-72.png) | G04 R2 CR01 Unregistered Guest Database | review and merge (control PR) | control rows above |
| [R2_M29_G04_CR01_Unregistered_Guest_Database_R2-73.webp](3_Review_and_merge/R2_M29_G04_CR01_Unregistered_Guest_Database_R2-73.webp) | G04 R2 CR01 Unregistered Guest Database | review and merge (control PR) | control rows above |
| [R2_M30_G05_CR01_Guest_Receipt_Database_R2-74.png](3_Review_and_merge/R2_M30_G05_CR01_Guest_Receipt_Database_R2-74.png) | G05 R2 CR01 Guest Receipt Database | review and merge (control PR) | control rows above |
| [R2_M31_G05_CR01_Guest_Receipt_Database_R2-75.webp](3_Review_and_merge/R2_M31_G05_CR01_Guest_Receipt_Database_R2-75.webp) | G05 R2 CR01 Guest Receipt Database | review and merge (control PR) | control rows above |
| [R2_M32_U01_CR01_Registered_Upload_Success_R2-76.png](3_Review_and_merge/R2_M32_U01_CR01_Registered_Upload_Success_R2-76.png) | U01 R2 CR01 Registered Upload Success | review and merge (control PR) | control rows above |
| [R2_M33_U01_CR01_Registered_Upload_Success_R2-77.webp](3_Review_and_merge/R2_M33_U01_CR01_Registered_Upload_Success_R2-77.webp) | U01 R2 CR01 Registered Upload Success | review and merge (control PR) | control rows above |
| [R2_M34_U02_CR01_Registered_Receipt_Database_R2-78.png](3_Review_and_merge/R2_M34_U02_CR01_Registered_Receipt_Database_R2-78.png) | U02 R2 CR01 Registered Receipt Database | review and merge (control PR) | control rows above |
| [R2_M35_U02_CR01_Registered_Receipt_Database_R2-79.webp](3_Review_and_merge/R2_M35_U02_CR01_Registered_Receipt_Database_R2-79.webp) | U02 R2 CR01 Registered Receipt Database | review and merge (control PR) | control rows above |

## 4. Fixes after the action plan

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R2_F00_01_FIX1_before_sonar_issue_FIXBEFORE-01.png](4_Fixes_after_action_plan/R2_F00_01_FIX1_before_sonar_issue_FIXBEFORE-01.png) | S7773 open at upload-receipt/route.ts:35 before R2's fix (also in Sandanima's fix pack) | before fix | before evidence for open fixes (AP-07 R2, AP-41/AP-26/AP-45/AP-46/AP-47 R3) |
| [R2_F00_02_S7773_SonarQube_issue_R2-83.txt](4_Fixes_after_action_plan/R2_F00_02_S7773_SonarQube_issue_R2-83.txt) | R2 S7773 SonarQube issue | before fix | SAST-07, CR-09 |
| [R2_F01_PR14_overview_AF14.png](4_Fixes_after_action_plan/R2_F01_PR14_overview_AF14.png) | PR14 overview | review and merge (fix PR) | CR-09, SAST-07 |
| [R2_F02_PR14_files_changed_diff_AF16.png](4_Fixes_after_action_plan/R2_F02_PR14_files_changed_diff_AF16.png) | PR14 files changed diff | after fix | CR-09, SAST-07 |
| [R2_F03_PR14_CR09_before_long_input_accepted_AF17.png](4_Fixes_after_action_plan/R2_F03_PR14_CR09_before_long_input_accepted_AF17.png) | PR14 CR09 before long input accepted | before fix | CR-09 |
| [R2_F04_PR14_CR09_after_long_input_rejected_AF18.png](4_Fixes_after_action_plan/R2_F04_PR14_CR09_after_long_input_rejected_AF18.png) | PR14 CR09 after long input rejected | after fix | CR-09 |
| [R2_F05_PR14_checks_summary_AF19.png](4_Fixes_after_action_plan/R2_F05_PR14_checks_summary_AF19.png) | PR14 checks summary | review and merge (fix PR) | CR-09, SAST-07 |
| [R2_F06_PR14_sonarqube_workflow_run_AF20.png](4_Fixes_after_action_plan/R2_F06_PR14_sonarqube_workflow_run_AF20.png) | PR14 sonarqube workflow run | after fix | SAST-07 |
| [R2_F07_PR14_sonarqube_overview_AF21.png](4_Fixes_after_action_plan/R2_F07_PR14_sonarqube_overview_AF21.png) | PR14 sonarqube overview | review and merge (fix PR) | SAST-07 |
| [R2_F08_PR14_S7773_issue_closed_AF22.png](4_Fixes_after_action_plan/R2_F08_PR14_S7773_issue_closed_AF22.png) | PR14 S7773 issue closed | after fix | SAST-07 |
| [R2_F09_PR14_approved_review_AF23.png](4_Fixes_after_action_plan/R2_F09_PR14_approved_review_AF23.png) | PR14 approved review | review and merge (fix PR) | CR-09, SAST-07 |
| [R2_F10_PR14_merged_AF24.png](4_Fixes_after_action_plan/R2_F10_PR14_merged_AF24.png) | PR14 merged | review and merge (fix PR) | CR-09, SAST-07 |
| [R2_F11_sonarqube_api_measures_after_PR14_AF26.txt](4_Fixes_after_action_plan/R2_F11_sonarqube_api_measures_after_PR14_AF26.txt) | sonarqube api measures after PR14 | after fix | SAST-07 |
| [R2_F12_sonarqube_api_S7773_issues_after_PR14_AF27.txt](4_Fixes_after_action_plan/R2_F12_sonarqube_api_S7773_issues_after_PR14_AF27.txt) | sonarqube api S7773 issues after PR14 (member e-mail or phone masked) | after fix | SAST-07 |
| [R2_F13_sonarqube_api_new_code_issues_after_PR14_AF28.txt](4_Fixes_after_action_plan/R2_F13_sonarqube_api_new_code_issues_after_PR14_AF28.txt) | sonarqube api new code issues after PR14 (member e-mail or phone masked) | after fix | SAST-07 |
| [R2_F14_TC03_after_fix_approved_receipt_409_AF133.png](4_Fixes_after_action_plan/R2_F14_TC03_after_fix_approved_receipt_409_AF133.png) | TC3 retest: uploading a new receipt for a booking whose receipt is already APPROVED is refused with 409 Conflict ("Receipt cannot be replaced in its current state") | after fix | R2 control retest (TC3, TC8) on main after the fixes |
| [R2_F15_TC03_after_fix_receipt_unchanged_APPROVED_AF134.png](4_Fixes_after_action_plan/R2_F15_TC03_after_fix_receipt_unchanged_APPROVED_AF134.png) | TC3 retest: the bank transfer receipt in the database is unchanged and still APPROVED after the refused upload | after fix | R2 control retest (TC3, TC8) on main after the fixes |
| [R2_F16_TC08_after_fix_unauthorized_receipt_403_AF135.png](4_Fixes_after_action_plan/R2_F16_TC08_after_fix_unauthorized_receipt_403_AF135.png) | TC8 retest: a receipt upload without access to the booking (incognito, signed out) is refused with 403 Forbidden ("Receipt access denied") | after fix | R2 control retest (TC3, TC8) on main after the fixes |
| [R2_F17_TC08_after_fix_RECEIPT_ACCESS_DENIED_audit_event_AF136.png](4_Fixes_after_action_plan/R2_F17_TC08_after_fix_RECEIPT_ACCESS_DENIED_audit_event_AF136.png) | TC8 retest: the refused attempt is written to the audit log as RECEIPT_ACCESS_DENIED | after fix | R2 control retest (TC3, TC8) on main after the fixes |

## 5. Member documents

| File | What it shows | Before / after control / after fix | Action plan IDs |
|---|---|---|---|
| [R2_D01_00_START_HERE_R2-01.html](5_Member_documents/R2_D01_00_START_HERE_R2-01.html) | 00 START HERE | member document | control rows above |
| [R2_D02_Fix_Guide_R2-02.docx](5_Member_documents/R2_D02_Fix_Guide_R2-02.docx) | R2 Fix Guide | member document | control rows above |
| [R2_D03_Action_Plan_Rows_R2-80.docx](5_Member_documents/R2_D03_Action_Plan_Rows_R2-80.docx) | R2 Action Plan Rows | member document | control rows above |
| [R2_D04_Evidence_Checklist_R2-81.txt](5_Member_documents/R2_D04_Evidence_Checklist_R2-81.txt) | R2 Evidence Checklist | member document | control rows above |

