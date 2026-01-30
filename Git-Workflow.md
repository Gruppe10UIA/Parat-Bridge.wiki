# Git Workflow

## Branch Strategy

### Main Branches

| Branch | Purpose |
|--------|---------|
| `deployment` | Production-ready code |
| `development` | Integration branch for features |

### Feature Branches

Create a new branch for each feature or fix:

```bash
git checkout development
```
```bash
git pull
```
```bash
git checkout -b feature/your-feature-name
```

### Branch Naming

- `feature/` - New features (e.g., `feature/add-sensor-node`)
- `fix/` - Bug fixes (e.g., `fix/mqtt-connection`)
- `refactor/` - Code refactoring (e.g., `refactor/cleanup-flow-structure`)
- `docs/` - Documentation changes (e.g., `docs/update-readme`)

## Commit Messages

Keep commits small and descriptive.

```
Add MQTT connection handling

Fix temperature sensor timeout

Update docker-compose port mapping
```

- Start with a verb (Add, Fix, Update, Remove, Refactor)
- Keep the first line under 50 characters
- Use present tense
- Use English for all commit messages.

## Pull Request Process

### Before Creating a PR

Update your branch with latest changes from development:

```bash
git checkout development
```
```bash
git pull
```
```bash
git checkout feature/your-feature-name
```
```bash
git merge development
```

Resolve any conflicts, then push.

### Creating the PR

1. Push your branch to GitHub
```bash
git push -u origin feature/your-feature-name
```

2. Create a Pull Request to `development` branch
3. Request review from at least one team member
4. Merge after approval

See [PR Review Guidelines](pr-review-guidelines.md) for the review process. (must add actual link)

## Quick Reference

| Action | Command |
|--------|---------|
| Check status | `git status` |
| Stage all changes | `git add .` |
| Commit | `git commit -m "message"` |
| Push | `git push` |
| Pull latest | `git pull` |