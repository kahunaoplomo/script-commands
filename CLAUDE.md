# CLAUDE.md — AI Assistant Guide for script-commands

This file provides context for AI assistants (like Claude) working in this repository.

## Repository Overview

This is the **Raycast Script Commands** community repository — a collection of scripts that add custom commands to the [Raycast](https://raycast.com/) launcher for macOS. Scripts are written in multiple languages and follow a strict metadata convention so Raycast can discover and display them.

- **639+ executable scripts** across 19 categories
- **Primary language:** Bash (70%), with AppleScript, Python, Swift, Ruby, JavaScript, PHP support
- **Target platform:** macOS only (Raycast is macOS-exclusive)
- **Community-driven:** 40+ contributors; contributions arrive via pull requests

---

## Directory Structure

```
script-commands/
├── commands/               # All script commands (19 categories, 112+ subdirectories)
│   ├── apps/               # App integrations (Spotify, Things, Obsidian, etc.)
│   ├── browsing/           # Web browsing helpers
│   ├── communication/      # Slack, Zoom, Gmail, etc.
│   ├── conversions/        # Data/text conversion scripts
│   ├── dashboard/          # Inline/dashboard widgets (weather, countdowns, etc.)
│   ├── developer-utils/    # Git, Docker, AWS, Brew, GitHub, etc.
│   ├── media/              # Apple Music, Spotify, YouTube
│   ├── productivity/       # Productivity tools
│   ├── system/             # System-level scripts (audio, VPN, etc.)
│   ├── web-searches/       # Web search shortcuts
│   ├── ...                 # Other categories
│   ├── README.md           # AUTO-GENERATED — do not edit manually
│   └── extensions.json     # AUTO-GENERATED — do not edit manually
├── templates/              # Starter templates for each supported language
├── documentation/          # Supplementary docs (OUTPUTMODES.md, ARGUMENTS.md)
├── images/                 # Repository screenshots and assets
├── Tools/Toolkit/          # Swift-based CLI that generates docs and sets permissions
├── _enabled-commands/      # Git-ignored; user's personal enabled scripts
├── .github/                # GitHub Actions workflows and PR template
├── Makefile                # Build and automation commands
├── .swiftlint.yml          # SwiftLint config (applies only to Tools/Toolkit/)
├── CONTRIBUTING.md         # Contribution guidelines (read before making changes)
└── README.md               # Main project documentation
```

### Key rule: subdirectory grouping

Scripts are grouped by **service or topic**, not by language. Prefer:
```
commands/media/spotify/
commands/media/apple-music/
```
over a flat `commands/media/` containing everything.

Images for a script group go into an `images/` subdirectory next to the scripts:
```
commands/media/spotify/images/spotify-logo.png
commands/media/spotify/spotify-next-track.applescript
```

---

## Script Metadata Format

Every script **must** contain Raycast metadata as comments immediately after the shebang. Required fields:

```bash
#!/bin/bash

# @raycast.schemaVersion 1
# @raycast.title My Command Title
# @raycast.mode fullOutput
# @raycast.packageName My Package
```

### All metadata parameters

| Parameter | Required | Notes |
|---|---|---|
| `schemaVersion` | Yes | Always `1` |
| `title` | Yes | Title Case (Apple HIG) |
| `mode` | Yes | See output modes below |
| `packageName` | Yes | Required even though technically optional |
| `icon` | No | Emoji or image filename |
| `description` | No | Human-readable summary |
| `author` | No | Contributor name |
| `authorURL` | No | Link to author's social/profile |
| `argument1`–`argument3` | No | Input arguments; see `documentation/ARGUMENTS.md` |
| `needsConfirmation` | No | `true`/`false` |
| `refreshTime` | No | For `inline` mode items |
| `currentDirectoryPath` | No | Working directory |

### Output modes

| Mode | When to use |
|---|---|
| `fullOutput` | Commands that print multi-line content |
| `compact` | Long-running tasks; shows last line in a toast |
| `silent` | Instant operations (e.g., toggle a setting) |
| `inline` | Dashboard widgets with auto-refresh |

---

## File Naming Conventions

- **Lowercase, dash-case** for all script files and directories
  - `spotify-next-track.applescript` ✓
  - `SpotifyNextTrack.sh` ✗
- Use correct **file extensions** (`.sh`, `.py`, `.rb`, `.js`, `.swift`, `.applescript`, `.php`)
- Scripts that **require user configuration** (API keys, tokens) must include `.template.` in the filename:
  - `github-notifications.template.sh`
  - Users copy the file and remove `.template.` before using it

---

## Language and Style

- **American English** for all metadata, comments, and documentation
- **Title Case** for command titles (matches Apple Human Interface Guidelines)
- Squash "fix typo" commits before submitting; keep commit messages descriptive

---

## Dependency Guidelines

Prefer **no dependencies**. When a dependency is unavoidable:

1. Add a comment at the top of the file explaining the dependency and how to install it:
   ```bash
   # Dependency: This script requires `jq`: https://stedolan.github.io/jq/
   # Install via Homebrew: `brew install jq`
   ```
2. Add runtime checks that exit with a clear error if the dependency is missing:
   ```bash
   if ! command -v jq &> /dev/null; then
     echo "jq is required. Install with: brew install jq"
     exit 1
   fi
   ```
3. For app dependencies, note the required version and install source:
   ```bash
   # Note: Plash v2.2.0 required
   # Install via Mac App Store: https://apps.apple.com/app/id1494023538
   ```

**Avoid:** shallow npm packages, non-login shell hacks (`#!/bin/bash -l` is banned), transitive dependency chains.

---

## Non-Login Shell Requirement

All scripts run in a **non-login shell**. The `-l` flag after the shebang (`#!/bin/bash -l`) is **not allowed**. Do not rely on shell profiles (`~/.bash_profile`, `~/.zshrc`) being sourced.

---

## Auto-Generated Files — Do Not Edit

These files are regenerated automatically by the Toolkit after every push:

- `commands/README.md`
- `commands/extensions.json`

Any manual edits will be overwritten. Git attributes are configured to suppress diffs on these files.

---

## Build System (Makefile)

```bash
make build               # Build release version of the Toolkit (Swift)
make build-debug         # Build debug version
make gen-docs            # Regenerate commands/README.md and extensions.json
make gen-docs-and-commit # Generate docs and commit the result
make set-executable      # Mark all scripts as executable
make lint                # Run SwiftLint on Tools/Toolkit/
make fix                 # Auto-fix SwiftLint issues
make open                # Open Tools/Toolkit/ in Xcode
```

The Toolkit binary is symlinked to `./toolkit` after building. CI runs `set-executable` and `gen-docs` automatically on every push to master.

---

## CI/CD (GitHub Actions)

Workflow file: `.github/workflows/script-commands.yml`

Triggers on push to `master`. Steps:
1. Checkout with full history
2. Setup Xcode
3. Build Toolkit
4. Run `set-executable` (marks scripts as executable, commits if changed)
5. Run `gen-docs` (regenerates README and extensions.json, commits if changed)
6. Rebase and push back to master

---

## Contributing Workflow

1. **Fork** the repository
2. Create a **focused branch** (one logical change per PR)
3. Place scripts in the correct **category subdirectory**, creating subdirs as needed
4. Use a **template** from `templates/` as a starting point
5. Ensure all **required metadata** fields are present
6. Mark scripts needing user config with `.template.` in the filename
7. Add screenshots to the PR (required for new script commands)
8. **Rebase** your branch on `master` before opening a PR (no merge commits)
9. Fill in the **PR template** completely

---

## Templates

Located in `templates/`, one per supported language:

| File | Language |
|---|---|
| `script-command.template.sh` | Bash |
| `script-command.template.py` | Python 3 |
| `script-command.template.applescript` | AppleScript |
| `script-command.template.swift` | Swift |
| `script-command.template.rb` | Ruby |
| `script-command.template.js` | JavaScript (Node) |
| `script-command.template.php` | PHP |

Copy the relevant template, rename it (remove `.template.`), and fill in metadata.

---

## SwiftLint Configuration

SwiftLint applies **only** to `Tools/Toolkit/`. It is excluded from `commands/`, `templates/`, and `_enabled-commands/`. Configuration is in `.swiftlint.yml`. Indentation: 2 spaces.

---

## What AI Assistants Should Know

- **Never edit** `commands/README.md` or `commands/extensions.json` — they are auto-generated.
- **Always include** `packageName` in script metadata even though it is technically optional.
- **Scripts are macOS-only** — do not suggest Linux-only approaches or tools.
- **Non-login shells only** — no `-l` flag, no profile sourcing.
- **Prefer Bash** for simple tasks; only use other runtimes when there is a strong reason.
- **Check for existing scripts** in the relevant category before creating a new one.
- **Template files** (`.template.` in name) must not be modified without clear user intent.
- **Images** belong in an `images/` subdirectory inside the script's directory.
- When adding a script that requires an app or external dependency, always add install instructions as comments.
