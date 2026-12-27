ShieldX - IS4660 Group 16 - Evidence pack
Project: White Vintage Bungalow hotel booking app
Repo:    https://github.com/BiyoniMinsandi/white-vintage-bungalow-shieldx-group16
Exported: 2026-12-15

1_SCA_npm_audit/
  npm_audit_baseline.json   Full npm audit report (SCA baseline)
  A14_npm_audit.png         Screenshot: 31 vulnerabilities (1 low, 6 moderate, 17 high, 7 critical)

2_SAST_SonarQube/  (project key: shieldx-hotel)
  metrics_history_all_scans.json        Vulnerabilities, bugs, hotspots, code smells for every scan (baseline -> now)
  metrics_current.json                  Latest scan totals
  quality_gate_status_current.json      Latest quality gate result and conditions
  quality_gate_definition_ShieldX_way.json  Team gate: Sonar way without the coverage condition (no automated test suite)
  analyses_list.json                    All analyses with commit and quality gate events
  vulnerabilities.json                  All vulnerabilities found
  new_code_issues.json                  Issues in new code since the baseline (R4 email regex, rule S8786)

3_CI_GitHub_Actions/
  sonarqube_workflow_runs.json          Workflow run history (push to main + manual)
  sonarqube.yml                         CI workflow (self-hosted runner, pinned actions, GPG-verified scanner)
  sonar-project.properties              Scanner configuration

4_Pull_Requests/
  PR1_R4_details_and_review.json        PR #1 (R4 secret and password management): description, tests, approval
  PR1_R4.diff                           Code changes in PR #1
