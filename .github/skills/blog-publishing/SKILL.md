---
name: blog-publishing
description: Publish or revise MCP Factor blog articles with editorial, SEO, link, image, and production-verification discipline.
---

# Blog Publishing

Use this skill for every new MCP Factor blog post and substantial article revision.

## Operating rules
- Treat the GitHub repository as the intended source of truth for the website only after confirming the correct repository, branch, and deployment configuration.
- Inspect the current implementation before editing. Never assume prior conversation claims describe the current files.
- Preserve approved copy, author voice, facts, and editorial intent. Do not silently rewrite meaning.
- Never invent citations, links, dates, author credentials, image sources, deployment outcomes, or file paths.
- Make the smallest complete change. Keep unrelated content untouched.

## Workflow
1. Confirm article title, slug, author attribution, publication date, final copy, intended category, and requested links.
2. Inspect the blog template, existing articles, listing/index, metadata conventions, and deployment workflow.
3. Check headings, spelling, grammar, factual consistency, internal links, external references, and canonical URL.
4. Prepare SEO title, meta description, canonical URL, Open Graph and social-preview metadata consistent with the site's existing conventions.
5. Confirm the approved featured image and supporting assets using the Image and Media Asset Management skill.
6. Add the article using the repository's established format and update every required index/listing.
7. Review the full diff for accidental changes, duplicate content, broken references, and inconsistent metadata.
8. Commit to the correct branch only when the requested scope is clear.
9. Verify the relevant deployment workflow and inspect the actual production URL.
10. Report exactly what was changed and what was verified.

## Acceptance criteria
- Article renders at the intended URL.
- Listing card and featured image are correct.
- Metadata and canonical URL are correct.
- All links and images resolve.
- Desktop and mobile presentation are checked where browser access permits.
- No claim of completion is made before live verification.

## Required handoff
Report changed files, commit SHA, deployment status, live URL checked, checks performed, and unresolved issues. Distinguish prepared, committed, deployed, and verified-live states.
