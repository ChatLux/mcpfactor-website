---
name: github-deployment-verification
description: Safely commit MCP Factor website changes, monitor the correct deployment workflow, and verify production.
---

# GitHub Deployment and Verification

Use this skill whenever a website change is committed or a deployment is requested.

## Before writing
1. Confirm repository identity, default branch, current branch head, and deployment workflow.
2. Inspect relevant files and workflow configuration.
3. Confirm the target branch is the intended publishing branch. Do not assume GitHub Pages or any deployment target from repository name alone.
4. Review the proposed scope and avoid unrelated changes.

## Commit and deploy
1. Make the requested changes.
2. Review the complete diff.
3. Commit with a descriptive message.
4. Record the commit SHA and branch.
5. Locate the workflow or deployment check triggered by that commit.
6. Confirm whether it started, completed, failed, or was skipped.
7. If it fails, inspect the actual failure details before retrying.

## Production verification
1. Open the exact production URL.
2. Verify the changed content and assets, not merely the page response code.
3. Check relevant image requests, links, metadata, and responsive presentation where tools permit.
4. If cache behavior is suspected, distinguish cached output from a failed deployment and gather evidence before concluding.
5. Never claim live success when only the commit or workflow is confirmed.

## Four distinct states
- Prepared: changes are ready locally or in the editing process.
- Committed: GitHub contains the change in the intended branch.
- Deployed: the configured deployment workflow completed successfully.
- Verified live: the production page visibly serves the intended change.

Report each state separately. GitHub does not automatically execute arbitrary Markdown instructions stored in a repository. An agent or workflow must explicitly load or reference a skill for it to guide execution.
