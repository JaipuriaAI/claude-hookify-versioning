# Claude Hookify: Automatic Versioning Hooks

> **Never forget to version your releases again.**
> Automatic reminders for CHANGELOG updates, semantic versioning, and git tagging in Claude Code.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Claude Code](https://img.shields.io/badge/Claude-Code-orange.svg)](https://claude.ai/code)
[![Hookify](https://img.shields.io/badge/Hookify-Enabled-green.svg)](https://docs.anthropic.com/claude/docs/hookify)

---

## 🎯 What This Does

This repository contains **two battle-tested hookify hooks** that automatically remind you to:

- ✅ **Update CHANGELOG.md** before pushing to main
- ✅ **Increment version numbers** using semantic versioning
- ✅ **Create git tags** for releases
- ✅ **Write release notes** for important changes
- ✅ **Verify pre-push checks** (tests, build, clean tree)

**Result**: Your project maintains professional version history without manual effort.

---

## 📦 What's Included

This package includes:

| File | Purpose |
|------|---------|
| `.claude/hooks/hookify.version-update-reminder.local.md` | Fires on `git push` to main |
| `.claude/hooks/hookify.version-check-before-stop.local.md` | Fires when Claude Code session ends |
| `docs/C4-IMPORT-INSTRUCTIONS.md` | Complete C4-style documentation |
| `docs/CHANGELOG-TEMPLATE.md` | Ready-to-use CHANGELOG template |
| `LICENSE` | MIT License |

---

## 🚀 Quick Start (30 seconds)

### Option 1: Manual Copy (Recommended)

```bash
# 1. Clone this repo
git clone https://github.com/YOUR_USERNAME/claude-hookify-versioning.git
cd claude-hookify-versioning

# 2. Copy hooks to your project
cp -r .claude/hooks/* YOUR_PROJECT_PATH/.claude/

# 3. Copy CHANGELOG template (if you don't have one)
cp docs/CHANGELOG-TEMPLATE.md YOUR_PROJECT_PATH/CHANGELOG.md

# Done! Hooks are now active in your project.
```

### Option 2: Direct Download

```bash
# Download hooks directly to your project
cd YOUR_PROJECT_PATH

# Create .claude directory if it doesn't exist
mkdir -p .claude

# Download both hooks
curl -o .claude/hookify.version-update-reminder.local.md \
  https://raw.githubusercontent.com/YOUR_USERNAME/claude-hookify-versioning/main/.claude/hooks/hookify.version-update-reminder.local.md

curl -o .claude/hookify.version-check-before-stop.local.md \
  https://raw.githubusercontent.com/YOUR_USERNAME/claude-hookify-versioning/main/.claude/hooks/hookify.version-check-before-stop.local.md
```

### Option 3: Git Submodule

```bash
# Add as submodule (for keeping hooks up-to-date)
cd YOUR_PROJECT_PATH
git submodule add https://github.com/YOUR_USERNAME/claude-hookify-versioning.git .claude/versioning
ln -s .claude/versioning/.claude/hooks/* .claude/
```

---

## 📖 How It Works

### Hook 1: Version Update Reminder (on `git push`)

```
You run: git push origin main
         ↓
Hook fires: ⚠️ Version Update Reminder
         ↓
Shows checklist:
  □ CHANGELOG.md updated?
  □ Version number incremented?
  □ Git tag created?
         ↓
You verify and proceed
```

**Example Output:**
```
⚠️ Version Update Reminder: Pushing to Main

Before pushing to main, verify version numbers are updated:

✓ CHANGELOG.md updated with v1.2.0
✓ package.json version bumped to 1.2.0
✓ Git tag created: git tag v1.2.0

Quick Commands:
  git tag -l "v*"              # Check existing tags
  git tag v1.2.0               # Create new tag
  git push origin v1.2.0       # Push tag
```

---

### Hook 2: Version Check Before Stop (on session end)

```
Claude Code session ends
         ↓
Hook fires: ⏸️ Final Checklist
         ↓
Shows comprehensive checklist:
  □ All version files updated?
  □ CHANGELOG entry complete?
  □ Semantic versioning correct?
  □ Tests passing?
  □ Build succeeds?
         ↓
You review before closing
```

---

## 📚 Full Documentation

| Document | Description |
|----------|-------------|
| **[C4 Import Instructions](docs/C4-IMPORT-INSTRUCTIONS.md)** | Complete step-by-step guide with C4 architecture patterns |
| **[CHANGELOG Template](docs/CHANGELOG-TEMPLATE.md)** | Professional CHANGELOG.md template following Keep a Changelog format |
| **[Customization Guide](docs/CUSTOMIZATION.md)** | How to modify hooks for your workflow |

---

## 🎓 Semantic Versioning Guide

These hooks encourage proper semantic versioning:

| Change Type | Version Bump | Example |
|------------|--------------|---------|
| **Breaking changes** | Major | v1.0.0 → v2.0.0 |
| **New features** | Minor | v1.0.0 → v1.1.0 |
| **Bug fixes** | Patch | v1.0.0 → v1.0.1 |

Learn more: [semver.org](https://semver.org)

---

## ⚙️ Configuration

### Enabling/Disabling Hooks

Edit the frontmatter in each hook file:

```yaml
---
name: version-update-reminder
enabled: true  # Change to false to disable
event: bash
action: warn   # Options: warn, block, allow
---
```

### Customizing Messages

The hook content is markdown below the frontmatter. Edit freely:

```markdown
---
name: version-update-reminder
enabled: true
event: bash
action: warn
---

Your custom message here!

- Custom checklist item 1
- Custom checklist item 2
```

---

## 🧪 Testing the Hooks

### Test Hook 1 (Git Push Reminder)

```bash
# Create a test commit
echo "test" > test.txt
git add test.txt
git commit -m "test: Testing version hooks"

# Try pushing (hook should fire)
git push origin main

# You should see the version reminder!
```

### Test Hook 2 (Session End Reminder)

```bash
# Start Claude Code session
claude

# Make some changes, then exit
# Hook should fire before session ends
```

---

## 🔧 Requirements

- **Claude Code** (latest version)
- **Hookify** plugin enabled
- **Git** repository
- **CHANGELOG.md** file (or use our template)

---

## 🤝 Contributing

Contributions welcome! Please:

1. Fork this repository
2. Create a feature branch (`git checkout -b feature/amazing-hook`)
3. Commit changes (`git commit -m 'feat: Add amazing hook'`)
4. Push to branch (`git push origin feature/amazing-hook`)
5. Open a Pull Request

---

## 📝 License

MIT License - feel free to use in your projects!

---

## 🙏 Credits

Created for the [Rehearsal AI](https://tryrehearsal.ai) project.

**Inspiration:**
- [Keep a Changelog](https://keepachangelog.com/)
- [Semantic Versioning](https://semver.org/)
- [Conventional Commits](https://www.conventionalcommits.org/)

---

## 📞 Support

- **Issues**: [GitHub Issues](https://github.com/YOUR_USERNAME/claude-hookify-versioning/issues)
- **Discussions**: [GitHub Discussions](https://github.com/YOUR_USERNAME/claude-hookify-versioning/discussions)
- **Email**: support@gradeless.ai

---

## ⭐ Show Your Support

If these hooks helped your project, give us a star! ⭐

It helps other developers discover this tool.

---

**Made with 🤖 by Claude Code**
