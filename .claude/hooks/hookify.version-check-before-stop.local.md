---
name: version-check-before-stop
enabled: true
event: stop
action: warn
---

⏸️ **Before You Finish: Version & Release Checklist**

Before marking work as complete, verify these items:

## 📦 Version Management

- [ ] **Version numbers updated** in relevant files:
  - `package.json` (if applicable)
  - `CHANGELOG.md` (new version section added)
  - Any version constants in code
  - README badges or version references

- [ ] **CHANGELOG.md updated** with:
  - New version number
  - Date of release
  - Summary of changes (Added, Changed, Fixed, Removed)
  - Breaking changes highlighted (if any)

- [ ] **Semantic versioning applied correctly**:
  - **Major** (v2.0.0): Breaking changes
  - **Minor** (v1.1.0): New features (backwards compatible)
  - **Patch** (v1.0.1): Bug fixes

## 🏷️ Git Tagging

- [ ] **Git tag created** for this version:
  ```bash
  git tag v1.0.1
  git push origin v1.0.1
  ```

- [ ] **Release notes prepared** (if creating GitHub release)

## ✅ Pre-Push Checks

- [ ] **Tests passing** - All tests run successfully
- [ ] **Build succeeds** - `npm run build` completes without errors
- [ ] **No uncommitted changes** - Clean working tree
- [ ] **Pushed to main** - Changes are live

## 🔍 Quick Commands

```bash
# Check current version in package.json
cat package.json | grep '"version"'

# View recent commits (for CHANGELOG)
git log --oneline -10

# Check existing tags
git tag -l "v*" | tail -5

# Create and push new tag
git tag v1.0.1 && git push origin v1.0.1

# View what changed since last tag
git log $(git describe --tags --abbrev=0)..HEAD --oneline
```

---

💡 **Tip**: This reminder helps prevent releasing without proper version tracking!

🔄 **To disable**: Set `enabled: false` in `.claude/hookify.version-check-before-stop.local.md`
