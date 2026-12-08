---
name: image-media-management
description: Select, prepare, store, reference, and verify images and media used in MCP Factor website content.
---

# Image and Media Asset Management

Use this skill whenever a blog image, featured image, social preview, or supporting media asset is added, replaced, resized, or corrected.

## Editorial identity rules
- For author-led articles featuring Danny, use an image of Danny only when an approved likeness image is supplied or available from an explicitly approved reference.
- Never use an unrelated man, stock-photo stranger, or AI-generated person as a stand-in for Danny.
- Supporting visuals may be conceptual illustrations, diagrams, or product/context imagery. Do not depict another person as the author.
- Never save a reference image for future use unless the user explicitly asks or accepts that action.

## Workflow
1. Identify the exact asset and its intended placement. Inspect the actual image, not just its filename.
2. Verify pixel dimensions, aspect ratio, format, orientation, visual content, and legibility.
3. Follow the site's established editorial dimensions. Prefer landscape 16:9 for blog covers and supporting editorial images unless the design explicitly requires another ratio.
4. Preserve approved artwork and typography. Do not crop, regenerate, retouch, or otherwise alter an approved image without permission.
5. Optimize a copy for web delivery when appropriate; retain the approved original and avoid perceptible quality loss.
6. Use descriptive filenames and place assets in the repository's established public asset directory.
7. Confirm that the asset bytes are actually committed to the repository. A local upload or generated image is not a repository asset.
8. Update all affected references: article body, article hero, blog listing, Open Graph/social metadata, structured data, and responsive variants where applicable.
9. Check paths, file extensions, case sensitivity, dimensions, and any build-time asset rules.
10. Inspect the rendered live page on desktop and mobile where possible.

## Failure handling
If the file cannot be transferred or committed, state exactly where the process stopped. Do not claim an upload based on having generated or inspected the image. Do not substitute a different image without approval.

## Acceptance criteria
The intended image is present in the repository, referenced by the correct page and metadata, loads successfully in production, and displays with the intended crop and aspect ratio.
