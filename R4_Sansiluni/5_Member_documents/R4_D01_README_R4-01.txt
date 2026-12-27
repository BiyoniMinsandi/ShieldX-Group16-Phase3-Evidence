IS4660 Mini Project - Group 16 ShieldX
R4 Secret and Password Management - Sansiluni J.A.S. (225100T)
Branch: r4-secret-password-mgmt   Commits: 8ccc24a, 38bee72
Captured: 14 December 2026 (automated with Playwright + Chrome on localhost:3000)

1_Action_Plan
  R4_Sansiluni_Action_Plan.docx   Remediation action plan (code findings + npm audit SCA findings)

2_Evidence
  Screenshots_Before   Original code on branch main (fe6422a)
  Screenshots_After    R4 control on branch r4-secret-password-mgmt (38bee72)
  Logs_and_Results     Server console logs (secrets redacted), test results (R4_results.json),
                       npm audit output (ShieldX_npm_audit.json)

Test cases (before -> after)
  TC1  App started with JWT_SECRET removed         starts           -> refuses to start   PASS
  TC2  Admin token forged with fallback key        HTTP 200         -> HTTP 401           PASS
  TC3  Weak passwords (form and direct API)        3 of 4 accepted  -> 0 of 4 accepted    PASS
  TC4  Strong password [MASKED-TEST-PASSWORD]            HTTP 200         -> HTTP 200           PASS
  TC5  Admin session (adminToken cookie)           24 hours         -> 8 hours            PASS
  TC6  Guest session (NextAuth cookie)             720 h (30 days)  -> 8 hours            PASS

File name -> test case
  *_01_missing_secret_*      TC1      *_01/_02_forged_token_*  TC2
  *_03_register_*            TC3 (form)
  *_04_password_policy_api   TC3 + TC4 (direct API, browser check bypassed)
  *_05_guest_session_cookie  TC6      *_06_admin_session_cookie TC5

Note: the browser ran headless, so screenshots have no browser URL bar; each image has a
caption with the URL, branch, commit and capture time. Secret values are redacted.
Test accounts use @test.local emails on the local development database only.
