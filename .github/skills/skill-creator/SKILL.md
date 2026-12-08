---
name: skill-creator
description: Design, write, validate, version, and maintain reusable agent skills in the portable SKILL.md format.
---

# Skill Creator

Use this skill whenever creating a new reusable skill, revising an existing skill, or converting a conversation procedure into a maintainable skill.

## Core principle
A skill is an operational instruction package, not merely a checklist pasted into a chat. It must be portable, discoverable, scoped, testable, and maintained as a versioned file.

## Required format
Each skill lives in its own directory and contains a file named exactly `SKILL.md`.

Every SKILL.md begins with YAML frontmatter:
```yaml
---
name: short-lowercase-hyphenated-name
description: A concise statement of what the skill does and when to use it.
---
```

The frontmatter name must match the directory/skill identifier. Keep the description specific enough to support reliable skill selection.

## Creation workflow
1. Define the recurring job, intended user, trigger conditions, and expected outcome.
2. Separate reusable process from one-off project details.
3. Identify required inputs, permissions, tools, constraints, and failure cases.
4. Write direct, imperative instructions. Prefer concrete steps and acceptance criteria over vague advice.
5. Include scope boundaries, safety rules, and explicit conditions requiring user approval.
6. Include verification and honest failure reporting.
7. Keep the skill focused. Split unrelated responsibilities into separate skills and link related skills by name.
8. Avoid hard-coded credentials, private data, transient URLs, and assumptions about tool availability.
9. Validate YAML frontmatter, filename, directory name, links, terminology, and consistency.
10. Test the skill against at least one realistic task and record gaps.
11. Version changes through the repository and retain a clear change history.

## Installation and execution distinction
- Saving SKILL.md files in GitHub stores and versions the instructions; it does not automatically make GitHub Actions, GitHub Pages, ChatGPT, or every connected agent execute them.
- To make an agent use a skill, its runtime must support the Agent Skills format and be configured to discover/load the relevant skill directory, or the agent/workflow must explicitly reference the instructions.
- To make a GitHub Actions workflow enforce a procedure, implement explicit workflow steps or scripts. A Markdown skill alone is not executable automation.
- To make ChatGPT use a skill, the ChatGPT environment must support skill installation or the instructions must be made available through an explicitly connected workflow. A repository copy alone does not install it into ChatGPT.

## Maintenance
- Inspect an existing skill before changing it.
- Preserve useful behavior and avoid breaking compatibility.
- Update the description when triggers or scope change.
- Review related skills for consistency.
- Test after revisions and report whether the file was saved, discovered, installed, or actually executed. These are separate states.
