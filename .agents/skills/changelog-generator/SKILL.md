---
name: changelog-generator
description: Generate changelogs and change summaries for cabin-fit.
---

# Changelog Generator

Use this skill when you need to:
- Generate a changelog for recent changes
- Summarize what changed in the latest commit
- Create a change summary for a pull request
- Analyze the commit history

## Generating Changelogs
The changelog is typically generated from the git history. Common formats:
- Conventional commits
- Git log summary
- Custom templates

## Common Operations
- `git log --oneline` for quick overview
- `git log --since=<date>` for recent changes
- Generate a summary of commits in a specific branch

## Notes
- The project likely uses git for version control
- Changelogs help track changes for maintainers and users
- Consider using conventional commits for better tooling support
- PR descriptions should include changelogs