# Git Flow Workflow

**Source:** `Parks-Project-Theme/README.md`

Git Flow branching strategy for Shopify theme development.

## Setup
```bash
git flow init
```

## Feature Development
```bash
git flow feature start feature-name
# ... work ...
git flow feature finish feature-name
```

## Release
```bash
git flow release start version-name
git flow release finish version-name
```

## Hotfix
```bash
git flow hotfix start hotfix-name
git flow hotfix finish hotfix-name
```

## Best Practices
- Always create feature branches from `develop`
- If feature takes days: merge `develop` into feature branch at start and end of each day
- This reduces merge conflicts by keeping the branch current

## Branch Roles
| Branch | Purpose |
|--------|---------|
| `main` | Stable, production-ready code |
| `develop` | WIP — latest features being tested |
| `feature/*` | Individual feature work |
| `release/*` | Preparing a new release |
| `hotfix/*` | Urgent production fixes |

## Resources
- [Git Flow Cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/)
- [Atlassian Gitflow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
