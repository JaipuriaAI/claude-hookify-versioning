---
name: version-update-reminder
enabled: true
event: bash
action: warn
conditions:
  - field: command
    operator: regex_match
    pattern: git\s+push\s+.*main
---

⚠️ **Version Update Reminder: Pushing to Main**

Before pushing to main, verify version numbers are updated:

## Version Update Checklist

- [ ] **CHANGELOG.md** updated with new version and changes
- [ ] **Version number** incremented appropriately:
  - Major: Breaking changes (v1.0.0 → v2.0.0)
  - Minor: New features (v1.0.0 → v1.1.0)
  - Patch: Bug fixes (v1.0.0 → v1.0.1)
- [ ] **Release notes** written (if applicable)
- [ ] **Git tag** created with version (e.g., `git tag v1.0.1`)

## Files to Check

Common version files in this project:
- `CHANGELOG.md` - Version history
- `package.json` - NPM version (if applicable)
- `README.md` - Version badges or references
- Any version constants in code

## Quick Commands

```bash
# Check what changed since last commit
git diff HEAD~1

# View recent commits
git log --oneline -5

# Check if git tag exists for this version
git tag -l "v*"

# Create a version tag (after verifying version is updated)
git tag v1.0.1 && git push origin v1.0.1
```

---

💡 **Tip**: Use semantic versioning (semver.org) for consistent version numbering.

🔄 **To disable this reminder**: Set `enabled: false` in `.claude/hookify.version-update-reminder.local.md`
