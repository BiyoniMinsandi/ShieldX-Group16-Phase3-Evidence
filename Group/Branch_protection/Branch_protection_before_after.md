# Branch protection of main: before and after PROC-01

| Setting | Before (until 26 Dec 2026) | After (26 Dec 2026, exported 28 Dec 2026) |
|---|---|---|
| Require a pull request before merging | On | On |
| Required approving reviews | 1 | 1 |
| Do not allow bypassing the above settings (enforce_admins) | **Off** (administrator could merge without approval) | **On** |
| Allow force pushes | Off | Off |
| Allow deletions | Off | Off |

Before: screenshots `01` to `04` and `05` (bypass off); after: `06` (bypass on) and `07` (before/after side by side). After: `main_branch_protection_after_PROC01_github_api.json` (exported with `gh api repos/<owner>/<repo>/branches/main/protection`).

Effect: the eight CI pull requests #10 to #13 and #15 to #18 were merged with administrator bypass before this change. Since the change, each pull request needs an approval from another member before merge (see `../Pull_requests/`).
