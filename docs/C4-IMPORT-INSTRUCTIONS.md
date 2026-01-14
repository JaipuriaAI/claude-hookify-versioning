# C4 Import Instructions: Claude Hookify Versioning

> **Complete architectural guide for importing and using automatic versioning hooks in your Claude Code projects.**

This document follows C4 architecture principles to provide clear, layered documentation for developers.

---

## Table of Contents

1. [Context Level: System Overview](#1-context-level-system-overview)
2. [Container Level: Component Architecture](#2-container-level-component-architecture)
3. [Component Level: Hook Mechanics](#3-component-level-hook-mechanics)
4. [Code Level: Implementation Guide](#4-code-level-implementation-guide)
5. [Integration Scenarios](#5-integration-scenarios)
6. [Troubleshooting](#6-troubleshooting)

---

## 1. Context Level: System Overview

### What Problem Does This Solve?

**Problem:**
- Developers forget to update CHANGELOG.md before releases
- Version numbers get out of sync across files
- Git tags are missed, making rollbacks difficult
- Release notes are incomplete or missing
- Semantic versioning is applied inconsistently

**Solution:**
This hookify system provides **automatic reminders at critical moments**:
- When pushing to main branch (pre-deployment)
- When ending Claude Code session (final review)

### System Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                    Developer Workflow                        │
│                                                               │
│  ┌──────────┐      ┌──────────┐      ┌──────────┐          │
│  │  Code    │ ───> │  Commit  │ ───> │   Push   │          │
│  │ Changes  │      │ Changes  │      │ to Main  │          │
│  └──────────┘      └──────────┘      └─────┬────┘          │
│                                              │               │
│                                              ▼               │
│                                    ┌──────────────────┐     │
│                                    │  Hook 1 Fires:   │     │
│                                    │  Version Check   │     │
│                                    │  Reminder        │     │
│                                    └──────────────────┘     │
│                                                               │
│  ┌──────────┐                                                │
│  │  End     │ ───────────────────────────────────┐          │
│  │ Session  │                                     │          │
│  └──────────┘                                     ▼          │
│                                        ┌──────────────────┐  │
│                                        │  Hook 2 Fires:   │  │
│                                        │  Final Checklist │  │
│                                        └──────────────────┘  │
└─────────────────────────────────────────────────────────────┘
```

### Who Is This For?

| Persona | Use Case |
|---------|----------|
| **Solo Developer** | Maintain professional version history for side projects |
| **Team Lead** | Enforce versioning standards across team |
| **Open Source Maintainer** | Ensure consistent releases and changelogs |
| **DevOps Engineer** | Automate version tracking in CI/CD pipelines |

---

## 2. Container Level: Component Architecture

### File Structure in Your Project

After importing, your project will have:

```
your-project/
├── .claude/
│   ├── hookify.version-update-reminder.local.md    ← Hook 1
│   ├── hookify.version-check-before-stop.local.md  ← Hook 2
│   └── settings.local.json                         ← Claude settings
├── CHANGELOG.md                                     ← Version history
├── package.json                                     ← NPM version
└── README.md                                        ← Project docs
```

### Hook Architecture

```
┌───────────────────────────────────────────────────────────┐
│                    Hook System                             │
│                                                             │
│  ┌─────────────────────────────────────────────────┐      │
│  │  Hook 1: version-update-reminder                │      │
│  │                                                   │      │
│  │  Event: bash                                      │      │
│  │  Trigger: git push.*main                         │      │
│  │  Action: warn                                     │      │
│  │                                                   │      │
│  │  Output: Version checklist + quick commands      │      │
│  └─────────────────────────────────────────────────┘      │
│                                                             │
│  ┌─────────────────────────────────────────────────┐      │
│  │  Hook 2: version-check-before-stop              │      │
│  │                                                   │      │
│  │  Event: stop                                      │      │
│  │  Trigger: Claude Code session end                │      │
│  │  Action: warn                                     │      │
│  │                                                   │      │
│  │  Output: Comprehensive pre-close checklist       │      │
│  └─────────────────────────────────────────────────┘      │
└───────────────────────────────────────────────────────────┘
```

### Data Flow

```
User Action                Hook Response               Result
────────────               ─────────────               ──────
git push main    ───>    Regex match detected   ───>   Show checklist
                         pattern: git\s+push.*main      Remind about:
                                                        - CHANGELOG
                                                        - Version bump
                                                        - Git tag

Session end      ───>    Stop event detected    ───>   Show checklist
                                                        Remind about:
                                                        - Version files
                                                        - Tests
                                                        - Build status
```

---

## 3. Component Level: Hook Mechanics

### Hook 1: Version Update Reminder

**File:** `.claude/hookify.version-update-reminder.local.md`

**Frontmatter Configuration:**
```yaml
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
```

**Component Breakdown:**

| Field | Purpose | Options |
|-------|---------|---------|
| `name` | Hook identifier | Any string (no spaces) |
| `enabled` | Toggle hook on/off | `true` or `false` |
| `event` | When to trigger | `bash`, `stop`, `start`, etc. |
| `action` | What to do | `warn`, `block`, `allow` |
| `conditions` | When to fire | Regex pattern matching |

**Trigger Logic:**
```javascript
// Pseudo-code for hook trigger
if (event === 'bash' && command.match(/git\s+push\s+.*main/)) {
  if (enabled === true) {
    if (action === 'warn') {
      displayMessage(markdownContent);
      allowCommandToProceed();
    }
  }
}
```

### Hook 2: Version Check Before Stop

**File:** `.claude/hookify.version-check-before-stop.local.md`

**Frontmatter Configuration:**
```yaml
---
name: version-check-before-stop
enabled: true
event: stop
action: warn
---
```

**Component Breakdown:**

| Field | Purpose | Behavior |
|-------|---------|----------|
| `event: stop` | Fires when session ends | Triggered by user exit or timeout |
| `action: warn` | Non-blocking | Shows message but allows exit |
| No conditions | Always fires on stop | Universal reminder |

---

## 4. Code Level: Implementation Guide

### Step 1: Prerequisites Check

Before importing, verify:

```bash
# Check if Claude Code is installed
claude --version

# Check if your project is a git repo
git status

# Check if .claude directory exists
ls -la .claude 2>/dev/null || echo "Need to create .claude directory"
```

### Step 2: Import Methods (Choose One)

#### Method A: Direct Copy (Recommended for Single Project)

```bash
# Navigate to this repository
cd /path/to/claude-hookify-versioning

# Copy hooks to your project
cp .claude/hooks/hookify.version-update-reminder.local.md \
   /path/to/your-project/.claude/

cp .claude/hooks/hookify.version-check-before-stop.local.md \
   /path/to/your-project/.claude/
```

#### Method B: Symbolic Links (Recommended for Multiple Projects)

```bash
# Create central hooks repository
mkdir -p ~/claude-hooks
cd ~/claude-hooks
git clone https://github.com/YOUR_USERNAME/claude-hookify-versioning.git

# Link to your project
cd /path/to/your-project
mkdir -p .claude

ln -s ~/claude-hooks/claude-hookify-versioning/.claude/hooks/hookify.version-update-reminder.local.md \
      .claude/hookify.version-update-reminder.local.md

ln -s ~/claude-hooks/claude-hookify-versioning/.claude/hooks/hookify.version-check-before-stop.local.md \
      .claude/hookify.version-check-before-stop.local.md
```

**Benefits of Symbolic Links:**
- One source of truth for all projects
- Update once, applies everywhere
- Easy to version control hook updates

#### Method C: Git Submodule (Recommended for Teams)

```bash
cd /path/to/your-project

# Add as submodule
git submodule add https://github.com/YOUR_USERNAME/claude-hookify-versioning.git \
  .claude/versioning

# Create symbolic links
ln -s .claude/versioning/.claude/hooks/* .claude/

# Commit submodule
git add .gitmodules .claude/versioning
git commit -m "feat: Add versioning hooks via submodule"
```

**Benefits of Submodules:**
- Team shares same hooks
- Version controlled updates
- Can pin to specific versions

### Step 3: Verify Installation

```bash
# Check hooks are present
ls -la .claude/hookify.*.md

# Expected output:
# hookify.version-update-reminder.local.md
# hookify.version-check-before-stop.local.md

# Verify hook syntax
head -10 .claude/hookify.version-update-reminder.local.md

# Should show YAML frontmatter:
# ---
# name: version-update-reminder
# enabled: true
# ...
```

### Step 4: Test Hooks

#### Test Hook 1 (Git Push Reminder)

```bash
# Create a test file
echo "Test hook system" > test-hooks.txt
git add test-hooks.txt
git commit -m "test: Verify versioning hooks"

# Try to push (hook should fire)
git push origin main

# Expected output:
# ⚠️ Version Update Reminder: Pushing to Main
# [Checklist appears here]
```

#### Test Hook 2 (Session End Reminder)

```bash
# Start Claude Code session
claude

# In Claude Code, type:
# "Let's test the stop hook"

# Then exit Claude Code (Ctrl+D or /exit)

# Expected output:
# ⏸️ Before You Finish: Version & Release Checklist
# [Checklist appears here]
```

### Step 5: Initialize CHANGELOG.md

If you don't have a CHANGELOG.md:

```bash
# Copy template from this repo
cp docs/CHANGELOG-TEMPLATE.md /path/to/your-project/CHANGELOG.md

# Or create manually:
cat > CHANGELOG.md << 'EOF'
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial project setup

## [1.0.0] - 2026-01-14

### Added
- First release
EOF
```

### Step 6: Configure Version File (package.json)

For Node.js projects:

```bash
# Check current version
cat package.json | grep '"version"'

# Update version manually:
# Edit package.json and change version field

# Or use npm:
npm version patch  # 1.0.0 -> 1.0.1
npm version minor  # 1.0.0 -> 1.1.0
npm version major  # 1.0.0 -> 2.0.0
```

For Python projects (setup.py or pyproject.toml):

```python
# setup.py
setup(
    name="your-package",
    version="1.0.0",  # Update this
    ...
)

# pyproject.toml
[project]
version = "1.0.0"  # Update this
```

---

## 5. Integration Scenarios

### Scenario 1: Existing Project with No Versioning

**Situation:** You have a project but no CHANGELOG or version tracking.

**Steps:**

1. **Import hooks** (Method A, B, or C above)
2. **Create CHANGELOG.md** from template
3. **Add version to package.json** (or equivalent)
4. **Create initial release:**
   ```bash
   # Document current state as v1.0.0
   echo "## [1.0.0] - $(date +%Y-%m-%d)" >> CHANGELOG.md
   echo "### Added" >> CHANGELOG.md
   echo "- Initial release" >> CHANGELOG.md

   # Update package.json version to 1.0.0
   npm version 1.0.0 --no-git-tag-version

   # Create git tag
   git add CHANGELOG.md package.json
   git commit -m "chore: Initialize versioning at v1.0.0"
   git tag v1.0.0
   git push origin main --tags
   ```

### Scenario 2: Existing Project with Manual Versioning

**Situation:** You version manually but want automation.

**Steps:**

1. **Import hooks**
2. **Verify existing CHANGELOG** format matches Keep a Changelog
3. **Test hooks:**
   ```bash
   # Make a small change
   echo "# test" >> README.md
   git add README.md
   git commit -m "docs: Test versioning hooks"

   # Try pushing (hook reminds you)
   git push origin main

   # Hook fires: "Did you update CHANGELOG?"
   # You realize: "Oh right!"

   # Update CHANGELOG
   echo "- Updated documentation" >> CHANGELOG.md

   # Bump version
   npm version patch

   # Create tag
   git tag v1.0.1

   # Now push
   git push origin main --tags
   ```

### Scenario 3: Team Onboarding

**Situation:** You want your team to use these hooks.

**Steps:**

1. **Add hooks via submodule** (Method C)
   ```bash
   git submodule add https://github.com/YOUR_USERNAME/claude-hookify-versioning.git .claude/versioning
   ln -s .claude/versioning/.claude/hooks/* .claude/
   git add .gitmodules .claude/versioning .claude/hookify.*
   git commit -m "feat: Add team versioning hooks"
   git push origin main
   ```

2. **Update team documentation:**
   ```markdown
   # Developer Setup

   ## Install Hooks

   After cloning this repo:

   ```bash
   # Initialize submodules
   git submodule update --init --recursive

   # Verify hooks are active
   ls -la .claude/hookify.*.md
   ```

   Hooks will now remind you to:
   - Update CHANGELOG.md before pushing
   - Increment version numbers
   - Create git tags
   ```

3. **Share versioning workflow:**
   ```bash
   # Create team versioning guide
   cat > docs/VERSIONING.md << 'EOF'
   # Versioning Guide

   ## Making a Release

   1. Update CHANGELOG.md with changes
   2. Bump version: npm version [patch|minor|major]
   3. Create git tag: git tag vX.Y.Z
   4. Push: git push origin main --tags

   The hookify hooks will remind you if you forget!
   EOF
   ```

### Scenario 4: CI/CD Integration

**Situation:** You want version checks in your CI pipeline.

**Steps:**

1. **Import hooks** (they run locally)
2. **Add CI version validation:**

```yaml
# .github/workflows/version-check.yml
name: Version Check

on:
  pull_request:
    branches: [main]

jobs:
  check-version:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Check CHANGELOG updated
        run: |
          if git diff origin/main...HEAD -- CHANGELOG.md | grep -q "^+"; then
            echo "✅ CHANGELOG.md updated"
          else
            echo "❌ CHANGELOG.md not updated"
            exit 1
          fi

      - name: Check version bumped
        run: |
          CURRENT=$(cat package.json | jq -r .version)
          git checkout origin/main
          PREVIOUS=$(cat package.json | jq -r .version)
          git checkout -

          if [ "$CURRENT" != "$PREVIOUS" ]; then
            echo "✅ Version bumped: $PREVIOUS -> $CURRENT"
          else
            echo "❌ Version not bumped"
            exit 1
          fi
```

### Scenario 5: Monorepo with Multiple Packages

**Situation:** You have a monorepo with multiple versioned packages.

**Steps:**

1. **Import hooks to monorepo root**
2. **Customize hook for monorepo:**

```bash
# Edit .claude/hookify.version-update-reminder.local.md
# Add package-specific checks:

## Monorepo Checklist

Check each changed package:

- [ ] **packages/api** - Version updated?
- [ ] **packages/web** - Version updated?
- [ ] **packages/shared** - Version updated?

Each package should have:
- Updated CHANGELOG.md
- Incremented version in package.json
- Git tag with package prefix (e.g., api-v1.0.1, web-v2.3.0)

## Tagging Convention

```bash
# Tag format: [package]-v[version]
git tag api-v1.0.1
git tag web-v2.3.0
git push --tags
```

---

## 6. Troubleshooting

### Issue 1: Hook Not Firing

**Problem:** Git push doesn't trigger the hook.

**Diagnosis:**
```bash
# Check hook exists
ls -la .claude/hookify.version-update-reminder.local.md

# Check hook is enabled
head -5 .claude/hookify.version-update-reminder.local.md
# Should show: enabled: true

# Check pattern matches your command
echo "git push origin main" | grep -E "git\s+push\s+.*main"
# Should match
```

**Solutions:**

1. **Hook disabled:**
   ```bash
   # Edit hook file
   # Change: enabled: false
   # To:     enabled: true
   ```

2. **Wrong pattern:**
   ```bash
   # If you push with different command like:
   # git push -u origin main

   # Edit hook pattern to:
   pattern: git\s+push.*main
   ```

3. **Claude Code not detecting hooks:**
   ```bash
   # Restart Claude Code
   claude --restart

   # Or reload hooks
   claude --reload-hooks
   ```

### Issue 2: Hook Fires Too Often

**Problem:** Hook triggers on non-main branches.

**Solution:**
```bash
# Edit .claude/hookify.version-update-reminder.local.md
# Make pattern more specific:

conditions:
  - field: command
    operator: regex_match
    pattern: git\s+push\s+(origin\s+)?main$
```

### Issue 3: CHANGELOG Format Issues

**Problem:** Hook reminds you but you're unsure what to write.

**Solution:**
```bash
# Use the CHANGELOG template
cp docs/CHANGELOG-TEMPLATE.md CHANGELOG.md

# Follow Keep a Changelog format:
## [1.1.0] - 2026-01-14

### Added
- New feature X

### Changed
- Improved Y

### Fixed
- Bug Z

### Removed
- Deprecated API endpoint
```

### Issue 4: Semantic Versioning Confusion

**Problem:** Unsure whether to bump major, minor, or patch.

**Reference Guide:**

| Change Type | Version Bump | Example | When to Use |
|------------|--------------|---------|-------------|
| **Breaking change** | Major | 1.0.0 → 2.0.0 | API changes, removed features, incompatible updates |
| **New feature** | Minor | 1.0.0 → 1.1.0 | New functionality, backwards compatible |
| **Bug fix** | Patch | 1.0.0 → 1.0.1 | Bug fixes, small tweaks, no new features |

**Examples:**
```bash
# Breaking change: Removed /api/v1 endpoint
npm version major  # 1.5.3 -> 2.0.0

# New feature: Added dark mode
npm version minor  # 1.5.3 -> 1.6.0

# Bug fix: Fixed typo in footer
npm version patch  # 1.5.3 -> 1.5.4
```

### Issue 5: Git Tags Not Pushing

**Problem:** Created tag locally but it's not on GitHub.

**Solution:**
```bash
# Check local tags
git tag -l

# Push specific tag
git push origin v1.2.0

# Push all tags
git push --tags

# Verify on GitHub
git ls-remote --tags origin
```

### Issue 6: Hook Conflicts with Other Hooks

**Problem:** Multiple hooks firing, causing confusion.

**Solution:**
```bash
# List all active hooks
ls -la .claude/hookify.*.md

# Disable conflicting hooks by editing their frontmatter:
---
enabled: false  # Temporarily disable
---

# Or rename to .disabled:
mv .claude/hookify.conflicting-hook.local.md \
   .claude/hookify.conflicting-hook.local.md.disabled
```

---

## Summary

**You've learned:**
- ✅ System architecture (C4 Context)
- ✅ Component breakdown (C4 Container)
- ✅ Hook mechanics (C4 Component)
- ✅ Implementation steps (C4 Code)
- ✅ Integration scenarios
- ✅ Troubleshooting common issues

**Next steps:**
1. Choose an import method
2. Copy hooks to your project
3. Initialize CHANGELOG.md
4. Test with a git push
5. Share with your team!

**Questions?**
- Check [README.md](../README.md) for quick reference
- See [CHANGELOG-TEMPLATE.md](CHANGELOG-TEMPLATE.md) for versioning format
- Open an issue on GitHub

---

**Happy versioning! 🎉**
