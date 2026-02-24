# PR Review Guidelines

## Overview

All pull requests to `development` must be reviewed and approved by at least one team member before merging.

## Reviewer Responsibilities

When reviewing a PR, check the following:

### Code Quality
- Code is readable and easy to understand
- No unnecessary duplication
- Naming is clear and consistent
- No leftover debug code or commented-out blocks

### Testing
- Changes have been tested locally before the PR is created
- Edge cases and potential failure points have been considered

### Documentation
- Any relevant wiki pages are updated to reflect the changes
- Complex logic is commented where needed

## Review Process

1. Assign yourself as a reviewer on the PR
2. Read through the changes and leave comments where needed
3. Use **Request changes** if something must be fixed before merging
4. Use **Approve** when the PR is ready to merge
5. The PR author is responsible for merging after approval

## Leaving Comments

- Be constructive and specific — explain *why* something should change, not just *what*
- Distinguish between blocking issues and suggestions:
  - **Must fix:** Something that needs to be resolved before merging
  - **Suggestion:** A non-blocking improvement worth considering
- Keep the tone collaborative — we're all working toward the same goal

## Merging

- Merge into `development`, never directly into `deployment`
- Use **Squash and merge** — this is the only merge strategy enabled in the repo
- Feature branches are deleted automatically after merging

## Related Pages

- [Git Workflow](https://github.com/Gruppe10UIA/Parat-Bridge/wiki/git-workflow)