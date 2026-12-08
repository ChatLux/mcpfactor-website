---
name: blog-corrections-maintenance
description: Make scoped, safe corrections to existing MCP Factor blog articles, layouts, links, metadata, and media.
---

# Blog Corrections and Maintenance

Use this skill for any correction or maintenance request affecting an existing blog post or blog listing.

## Workflow
1. Identify the exact page, requested correction, and expected result.
2. Inspect both the current repository implementation and the live page when accessible.
3. Locate every dependent reference, including article source, listing cards, navigation, metadata, social previews, and shared templates.
4. Propose or make the smallest safe change that fully resolves the issue.
5. Preserve approved copy, assets, URLs, and unrelated functionality.
6. For image changes, follow Image and Media Asset Management.
7. Review the diff for unintended edits and check for broken links or missing assets.
8. Commit the correction to the correct branch.
9. Verify deployment and inspect the live result.

## Scope discipline
- A typo fix is not permission to rewrite the article.
- An image replacement is not permission to redesign the page.
- Do not remove archive references or approved content unless asked.
- If the requested fix requires broader work, explain the dependency and ask before expanding scope.

## Completion standard
State the issue found, files changed, commit, deployment result, live URL inspected, and whether the original issue is demonstrably resolved. Never equate a successful commit with a successful live correction.
