# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Features that are coming in the next release

### Changed
- Changes to existing functionality

### Deprecated
- Features that will be removed in upcoming releases

### Removed
- Features that have been removed

### Fixed
- Bug fixes

### Security
- Security fixes or updates

---

## [1.0.0] - 2026-01-14

### Added
- Initial release of the project
- Core functionality implemented
- Basic documentation
- Test suite

### Changed
- N/A (initial release)

### Fixed
- N/A (initial release)

---

## How to Use This Template

### Version Number Format

Follow [Semantic Versioning](https://semver.org/):

- **MAJOR** version (X.0.0): Breaking changes
- **MINOR** version (0.X.0): New features (backwards compatible)
- **PATCH** version (0.0.X): Bug fixes

### Categories

Use these standard categories:

| Category | Use For | Example |
|----------|---------|---------|
| **Added** | New features | "Added dark mode support" |
| **Changed** | Changes to existing features | "Improved API response time by 40%" |
| **Deprecated** | Soon-to-be removed features | "Deprecated /api/v1 endpoint (use /api/v2)" |
| **Removed** | Removed features | "Removed legacy authentication system" |
| **Fixed** | Bug fixes | "Fixed memory leak in user service" |
| **Security** | Security fixes | "Patched XSS vulnerability in search" |

### Example Entry

```markdown
## [1.2.0] - 2026-01-15

### Added
- **User Dashboard**: New analytics dashboard for tracking user activity
  - Real-time visitor count
  - 30-day activity graph
  - Export to CSV functionality
- **Dark Mode**: Added system-wide dark mode toggle
  - Persists user preference in localStorage
  - Respects OS color scheme by default

### Changed
- **API Performance**: Optimized database queries, reducing average response time from 450ms to 180ms
- **UI/UX**: Redesigned navigation menu with improved accessibility
  - Better keyboard navigation
  - ARIA labels for screen readers

### Fixed
- **Auth Bug**: Fixed session timeout not triggering logout (#123)
- **Mobile**: Corrected layout issues on iOS Safari
- **Performance**: Resolved memory leak in WebSocket connections

### Security
- Updated dependencies to patch CVE-2026-12345
- Implemented rate limiting on authentication endpoints
```

### Tips

1. **Be Specific**: Instead of "Fixed bugs", write "Fixed login form not submitting on Firefox"
2. **Link to Issues**: Reference GitHub issues/PRs: "Fixed #123"
3. **User-Focused**: Write for users, not developers. Explain impact.
4. **Group Related Changes**: Keep related items together
5. **Date Format**: Use YYYY-MM-DD (ISO 8601)
6. **Latest First**: Newest versions at the top

### Workflow

1. **During Development**: Add to `[Unreleased]` section
2. **Before Release**:
   - Move unreleased items to new version section
   - Update version number
   - Add release date
   - Create git tag: `git tag v1.2.0`
3. **After Release**: Push changelog and tags

### Automation

Use these hooks to remind you:
- `hookify.version-update-reminder.local.md` - Fires on git push
- `hookify.version-check-before-stop.local.md` - Fires on session end

---

## Bad vs Good Examples

### ❌ Bad

```markdown
## [1.1.0] - 2026-01-14

- Fixed stuff
- Updated things
- Made improvements
```

**Problems:**
- Too vague
- No categorization
- No context

### ✅ Good

```markdown
## [1.1.0] - 2026-01-14

### Added
- **Search Filters**: Added ability to filter search results by date, category, and author
- **Export Feature**: Users can now export data as CSV or JSON

### Changed
- **Performance**: Reduced page load time by 60% through lazy loading
- **UI**: Updated button styles to match new brand guidelines

### Fixed
- **Login Issue**: Fixed "Invalid credentials" error when using special characters in password (#42)
- **Mobile Responsive**: Corrected navbar collapse on screens < 768px wide (#38)
```

**Why it's good:**
- Categorized clearly
- Specific and actionable
- User-focused language
- References issues

---

## Resources

- [Keep a Changelog](https://keepachangelog.com/en/1.0.0/) - Official guide
- [Semantic Versioning](https://semver.org/spec/v2.0.0.html) - Versioning spec
- [Conventional Commits](https://www.conventionalcommits.org/) - Commit message format
- [GitHub Release Notes](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases) - GitHub docs
