# AGENTS.md

## Release Workflow

1. Create branch `release/<version>` from main
2. Bump `version` in `package.json`
3. Commit: `release: <version>`
4. Push branch and create PR to main
5. Wait for CI checks to pass
6. Merge PR (merge commit, never squash)
7. Create and push tag `v<version>`

### Notes

- Security fixes: Include CVE/GHSA identifier in PR description
- Dependency updates: List major version changes
- All checks must pass before merge
