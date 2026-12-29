Written on: surface-arm · codex · 2026-12-29

# Revision 12 publication

Micah explicitly approved publication after the local review: "You can push it". The reviewed revision-12 data commit is 806d6527d7f62831cc59fbd27b9b0f5d9ad0d36e. Approval metadata was committed as 3fd8b9ba70026acd32b5e62ce08cdf5a2b5c14c8 and pushed to main.

## Deployment repair

The first Pages run passed source validation, all eight tests, build, configuration and upload, then failed to discover the newly uploaded artifact. Retrying that run created a second artifact with the same name; deployment rejected the ambiguity. Both failures are recorded in https://github.com/minerclass/frontier-codex-observatory/actions/runs/52543954362 .

The workflow now gives each run attempt a unique artifact name and checks its visibility before deployment. The bounded check uses Python's standard library, the job's temporary GitHub token, and explicit Actions read permission. Tokens are never printed. Both upload and deployment receive the same name; no existing artifact is deleted. The reviewed benchmark JSON, numbered snapshots and chart HTML remain unchanged.

The workflow YAML and embedded Python syntax were validated locally. The repaired workflow and live page will be verified after this commit is pushed. No atlas files or another harness's contribution were modified.

Primary action/API references:

- https://github.com/actions/upload-pages-artifact/blob/v4/action.yml
- https://github.com/actions/deploy-pages/blob/v4/action.yml
- https://docs.github.com/en/rest/actions/artifacts#list-workflow-run-artifacts


## Verified public output

The repaired workflow completed successfully: https://github.com/minerclass/frontier-codex-observatory/actions/runs/52545030002 . It deployed source commit 4823908eda66acc1f93c7dc1666b984bfacd47e6.

The public site serves revision 12 with 41 model labels and 370 observations. Live index.html, data.json, atlas-submission.json and the revision-12 snapshot match the reviewed local build byte for byte. The exact raw main/data.json feed and refs/heads/main/data.json also match. Generated notes contain identical text after normalizing Windows CRLF versus Linux LF line endings.

Twelve focused live browser checks passed, including both Moonshot comparison rows, source-type filters, the missing independent Kimi result, embedded/feed agreement and mobile width. Desktop and mobile screenshots were visually inspected. No uncaught page errors were observed. The existing favicon 404 is unrelated to the published content.

The local machine-readable verification receipt is ignored output/weekly-review-2026-12-29/publication-verification.json; screenshots are ignored output/playwright/publication12-*.png. Earlier local validation remains in docs/revision-12-validation.md. The Atlas source feed is verified; the Atlas comparison interface and other harnesses were not edited or reviewed during publication.
