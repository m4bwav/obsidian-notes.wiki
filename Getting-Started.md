New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` (macOS and Linux: `python3 --version`) prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. Optional: Obsidian, to read the notes as a vault, and its command line for the agent ([Install Obsidian](Install-Obsidian)). The lint does not need it.
3. The skill, as in [Install](#install) below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

As a plugin, in Claude Code (from the README; not run for this wiki):

```sh
/plugin marketplace add m4bwav/obsidian-notes
/plugin install obsidian-notes@obsidian-notes
```

For other agents, clone the repository and put `skills/obsidian-notes` where your agent looks for skills:

```sh
git clone https://github.com/m4bwav/obsidian-notes.git
```

| Agent | Folder |
|---|---|
| GitHub Copilot CLI, VS Code Copilot | `~/.agents/skills/obsidian-notes` or `<repo>/.github/skills/obsidian-notes` |
| Cursor | `<repo>/.cursor/skills/obsidian-notes` |
| Codex, OpenCode, Windsurf | `~/.agents/skills/obsidian-notes` |

A symlink or junction keeps it up to date with `git pull`. Cloning needs Git (<https://git-scm.com/downloads>); the [Releases](https://github.com/m4bwav/obsidian-notes/releases) page also ships the skill folder as a zip.

## First run

Ask your agent "lint my docs folder for Obsidian", or run the script yourself from the clone:

```sh
python skills/obsidian-notes/scripts/vault_lint.py notes
```

On a small test folder with one broken link and one note nothing links to, on Windows with Python 3.14 on 2026-12-06:

```text
vault-lint notes: 3 markdown files, 3 markdown links, 0 wikilinks
  errors 1: broken md links 1, broken wikilinks 0, ambiguous wikilinks 0, frontmatter 0
  warnings: orphans 1, folders without index 0, duplicate basenames 0, links outside root 0, unreadable files 0
  broken markdown links:
    README.md -> gone.md
  orphans (no inbound link):
    lonely.md
```

The exit code is 1 when there are errors and 0 when there are none. Fix the broken link, add a link to the orphan, and run it again. `--fix-index` writes missing index files; `--to-markdown-links` converts wikilinks; `--vault-init` sets the folder up for Obsidian. The README's [Quick use](https://github.com/m4bwav/obsidian-notes#quick-use) lists every option.

## Safety on big folders

`--fix-index` and `--to-markdown-links` write nothing on a user profile or a tree of more than 1,000 markdown files until you add `--yes`. The walk skips `AppData` unless you pass `--include-appdata`.
