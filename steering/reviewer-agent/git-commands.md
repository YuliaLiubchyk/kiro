# Reviewer Agent Guidelines

## Git Commands
When reviewing branches, run git commands separately - do NOT chain with && or ||:
- `git branch --show-current` - get current branch
- `git log main..HEAD --oneline` or `git log origin/main..HEAD --oneline` - list commits
- `git diff main` or `git diff origin/main` - show changes
- `git status` - check working tree status

Run each as a separate command, not combined.
