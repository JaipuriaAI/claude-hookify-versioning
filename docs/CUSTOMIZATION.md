# Customization Guide

> **Tailor the versioning hooks to match your team's workflow.**

This guide shows how to customize the hookify hooks for different scenarios.

---

## Table of Contents

1. [Hook Anatomy](#hook-anatomy)
2. [Common Customizations](#common-customizations)
3. [Advanced Patterns](#advanced-patterns)
4. [Team-Specific Workflows](#team-specific-workflows)

---

## Hook Anatomy

Every hookify hook has two parts:

### 1. Frontmatter (YAML Configuration)

```yaml
---
name: version-update-reminder    # Unique identifier
enabled: true                    # Toggle on/off
event: bash                      # When to trigger
action: warn                     # What to do
conditions:                      # Optional: when to fire
  - field: command
    operator: regex_match
    pattern: git\s+push\s+.*main
---
```

### 2. Content (Markdown Message)

```markdown
⚠️ **Version Update Reminder**

Your custom message here with:
- Checklists
- Code blocks
- Links
- **Formatting**
```

---

## Common Customizations

### 1. Change Branch Pattern

**Default:** Triggers on push to `main`

**Customize for:**
- Production branch: `master`, `production`
- Release branches: `release/*`
- Multiple branches: `main|develop|staging`

```yaml
# Match any branch with 'release' in name
conditions:
  - field: command
    operator: regex_match
    pattern: git\s+push.*release

# Match main OR master
conditions:
  - field: command
    operator: regex_match
    pattern: git\s+push.*(main|master)

# Match release branches like release/v1.2.0
conditions:
  - field: command
    operator: regex_match
    pattern: git\s+push.*release/v\d+\.\d+\.\d+
```

### 2. Block Instead of Warn

**Default:** Shows warning but allows push

**Customize to:** Block push until checklist confirmed

```yaml
---
name: version-update-reminder
enabled: true
event: bash
action: block  # Changed from 'warn'
conditions:
  - field: command
    operator: regex_match
    pattern: git\s+push\s+.*main
---

⛔ **PUSH BLOCKED: Version Not Updated**

You MUST update these files before pushing:

Required:
- [ ] CHANGELOG.md
- [ ] package.json version

Push will be blocked until you confirm updates.

To bypass (not recommended):
  git push --no-verify
```

### 3. Add Project-Specific Files

**Default:** Checks CHANGELOG.md and package.json

**Customize for:**
- Python: `setup.py`, `pyproject.toml`
- Rust: `Cargo.toml`
- Ruby: `gemspec`
- Monorepo: Multiple package.json files

```markdown
## Files to Check

Version files in this project:
- `CHANGELOG.md` - Version history
- `package.json` - NPM version
- `setup.py` - Python package version
- `docs/VERSION.txt` - Documentation version
- `mobile/ios/Info.plist` - iOS app version
- `mobile/android/build.gradle` - Android app version

Monorepo:
- `packages/api/package.json`
- `packages/web/package.json`
- `packages/shared/package.json`
```

### 4. Custom Versioning Commands

**Default:** Generic npm version commands

**Customize for:**
- Cargo: `cargo bump`
- Poetry: `poetry version`
- Custom scripts: `./scripts/bump-version.sh`

```markdown
## Version Bump Commands

JavaScript/TypeScript:
  npm version [patch|minor|major]
  yarn version --[patch|minor|major]

Python (Poetry):
  poetry version patch  # 1.0.0 -> 1.0.1
  poetry version minor  # 1.0.0 -> 1.1.0
  poetry version major  # 1.0.0 -> 2.0.0

Rust:
  cargo bump patch
  cargo bump minor
  cargo bump major

Custom Script:
  ./scripts/bump-version.sh [patch|minor|major]
```

### 5. Add CI/CD Checks

```markdown
## CI/CD Checklist

Before pushing to main:

- [ ] **Tests passing**: `npm test`
- [ ] **Build succeeds**: `npm run build`
- [ ] **Linting passes**: `npm run lint`
- [ ] **Types check**: `npm run typecheck`
- [ ] **Coverage > 80%**: `npm run test:coverage`

GitHub Actions will also verify:
- All CI checks must pass
- CHANGELOG must be updated
- Version must be bumped
```

---

## Advanced Patterns

### Pattern 1: Multi-Stage Reminders

Create progressive reminders as code moves through stages:

**Development Branch:**
```yaml
# .claude/hookify.dev-push-reminder.local.md
---
name: dev-push-reminder
enabled: true
event: bash
action: warn
conditions:
  - field: command
    operator: regex_match
    pattern: git\s+push.*develop
---

🟡 **Development Push**

Light reminder:
- Tests passing?
- Code reviewed?
```

**Staging Branch:**
```yaml
# .claude/hookify.staging-push-reminder.local.md
---
name: staging-push-reminder
enabled: true
event: bash
action: warn
conditions:
  - field: command
    operator: regex_match
    pattern: git\s+push.*staging
---

🟠 **Staging Push**

Medium reminder:
- Tests passing?
- QA approved?
- Version bumped?
- CHANGELOG updated?
```

**Production Branch:**
```yaml
# .claude/hookify.production-push-reminder.local.md
---
name: production-push-reminder
enabled: true
event: bash
action: block  # Block on production!
conditions:
  - field: command
    operator: regex_match
    pattern: git\s+push.*(main|master|production)
---

🔴 **PRODUCTION PUSH BLOCKED**

Full checklist required:
- [ ] All tests passing
- [ ] QA approval obtained
- [ ] Version bumped
- [ ] CHANGELOG updated
- [ ] Git tag created
- [ ] Release notes written
- [ ] Stakeholders notified
```

### Pattern 2: Auto-Tag Suggestion

Generate git tag commands dynamically:

```markdown
## Auto-Tag Helper

Current version in package.json: **1.2.3**

Suggested next versions:
- Patch (bug fix): `git tag v1.2.4`
- Minor (new feature): `git tag v1.3.0`
- Major (breaking): `git tag v2.0.0`

After creating tag:
  git push origin v1.2.4  # Replace with actual version
```

### Pattern 3: Commit Message Validator

```yaml
---
name: commit-message-validator
enabled: true
event: bash
action: warn
conditions:
  - field: command
    operator: regex_match
    pattern: git\s+commit
---

📝 **Commit Message Guide**

Use Conventional Commits format:

Format:
  <type>(<scope>): <subject>

Types:
  feat:     New feature
  fix:      Bug fix
  docs:     Documentation
  style:    Formatting
  refactor: Code restructure
  test:     Tests
  chore:    Maintenance

Examples:
  feat(auth): Add OAuth2 login
  fix(api): Resolve timeout on /users endpoint
  docs(readme): Update installation steps
```

### Pattern 4: Monorepo Version Control

```markdown
## Monorepo Versioning

Changed packages in this commit:
  git diff --name-only HEAD~1 | grep '^packages/'

For each changed package, update:

1. **packages/api**
   - [ ] CHANGELOG.md updated
   - [ ] package.json version bumped
   - [ ] Tag: `git tag api-v1.2.0`

2. **packages/web**
   - [ ] CHANGELOG.md updated
   - [ ] package.json version bumped
   - [ ] Tag: `git tag web-v2.3.0`

3. **packages/shared**
   - [ ] CHANGELOG.md updated
   - [ ] package.json version bumped
   - [ ] Tag: `git tag shared-v0.5.0`

Push all tags:
  git push --tags
```

---

## Team-Specific Workflows

### Workflow 1: GitFlow

```yaml
# .claude/hookify.gitflow-release.local.md
---
name: gitflow-release
enabled: true
event: bash
action: block
conditions:
  - field: command
    operator: regex_match
    pattern: git\s+push.*release/
---

🌊 **GitFlow Release Process**

You're pushing a release branch.

Required steps:
1. [ ] Finish feature development
2. [ ] Merge develop → release/vX.Y.Z
3. [ ] Update CHANGELOG.md
4. [ ] Bump version in package.json
5. [ ] Run full test suite: `npm test`
6. [ ] Build production: `npm run build`
7. [ ] Create release tag: `git tag vX.Y.Z`
8. [ ] Merge release → main
9. [ ] Merge release → develop
10. [ ] Delete release branch

GitFlow commands:
  git flow release start X.Y.Z
  git flow release finish X.Y.Z
```

### Workflow 2: Trunk-Based Development

```yaml
# .claude/hookify.trunk-based.local.md
---
name: trunk-based
enabled: true
event: bash
action: warn
conditions:
  - field: command
    operator: regex_match
    pattern: git\s+push.*main
---

🌳 **Trunk-Based Development**

Pushing directly to main.

Quick checklist:
- [ ] Small change (< 200 lines)?
- [ ] Feature flag enabled (if applicable)?
- [ ] Tests passing?
- [ ] Pair reviewed?

For larger changes:
- Use feature flags to hide incomplete work
- Deploy frequently (multiple times per day)
- Version bumps on user-facing changes only
```

### Workflow 3: Continuous Deployment

```yaml
# .claude/hookify.continuous-deployment.local.md
---
name: continuous-deployment
enabled: true
event: bash
action: warn
conditions:
  - field: command
    operator: regex_match
    pattern: git\s+push.*main
---

🚀 **Continuous Deployment**

This push will trigger automatic deployment!

Pre-deployment checklist:
- [ ] **Tests**: All green in CI
- [ ] **Build**: Production build succeeds
- [ ] **Version**: Bumped in package.json
- [ ] **CHANGELOG**: Updated with changes
- [ ] **Migrations**: Database migrations tested
- [ ] **Rollback Plan**: Know how to revert
- [ ] **Monitoring**: Set up alerts for new version

Deployment will occur in ~5 minutes.

Monitor deployment:
  Production: https://app.example.com
  Metrics: https://grafana.example.com
  Logs: https://logs.example.com
```

---

## Testing Custom Hooks

### 1. Syntax Check

```bash
# Verify YAML frontmatter
head -10 .claude/hookify.your-custom-hook.local.md

# Should show valid YAML
---
name: your-custom-hook
enabled: true
...
---
```

### 2. Regex Pattern Testing

```bash
# Test pattern matches your command
echo "git push origin main" | grep -E "git\s+push.*main"

# Should output the command if it matches
```

### 3. Dry Run

```bash
# Create test file
echo "test" > test-hook.txt
git add test-hook.txt
git commit -m "test: Testing custom hook"

# Try pushing (hook should fire)
git push origin main

# Verify hook message appears
```

### 4. Toggle During Testing

```yaml
# Temporarily disable during debugging
enabled: false

# Re-enable when ready
enabled: true
```

---

## Sharing Custom Hooks

### 1. Team Templates

Create `.claude/templates/` directory:

```bash
your-project/
├── .claude/
│   ├── templates/
│   │   ├── team-version-reminder.md
│   │   ├── ci-deployment-check.md
│   │   └── README.md
│   └── hookify.version-update-reminder.local.md  # Active hook
```

Team members can copy templates:

```bash
cp .claude/templates/team-version-reminder.md \
   .claude/hookify.version-update-reminder.local.md
```

### 2. Version Control

```bash
# Add hooks to .gitignore (personal preferences)
echo ".claude/*.local.md" >> .gitignore

# OR commit hooks (shared team standards)
git add .claude/hookify.*.md
git commit -m "chore: Add team versioning hooks"
```

### 3. Documentation

Create `.claude/HOOKS.md`:

```markdown
# Team Hooks

## Active Hooks

### version-update-reminder
- **Trigger**: git push to main
- **Action**: Warning
- **Purpose**: Remind to update CHANGELOG and version

### ci-deployment-check
- **Trigger**: git push to production
- **Action**: Block
- **Purpose**: Verify all CI checks before deploy

## Customization

To modify hooks:
1. Edit `.claude/hookify.*.md`
2. Test with dummy push
3. Commit changes
4. Share with team
```

---

## Examples Repository

See real-world examples:
- [Rehearsal AI](https://github.com/YOUR_ORG/rehearsal-frontpage/.claude/)
- [More examples](https://github.com/YOUR_USERNAME/claude-hookify-examples)

---

## Resources

- [Hookify Documentation](https://docs.anthropic.com/claude/docs/hookify)
- [Regex Tester](https://regex101.com/)
- [YAML Validator](https://www.yamllint.com/)
- [Semantic Versioning](https://semver.org/)

---

**Need help?** Open an issue on GitHub or contact support@gradeless.ai
