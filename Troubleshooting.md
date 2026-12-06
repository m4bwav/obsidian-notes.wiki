Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, use `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `vault_lint.py` starts.** The Python is older than 3.9. Install a newer one.

## The lint

- **It exits 1.** That is the signal for errors (broken or ambiguous links, bad frontmatter), not a crash. The report above the exit lists them.
- **`--fix-index` or `--to-markdown-links` wrote nothing.** On a user profile or a tree of more than 1,000 markdown files they wait for `--yes`.
- **Files are listed as unreadable.** The script skips files it cannot open (permissions, odd encodings) and lists them instead of stopping.

## Obsidian

- **`--probe` shows an empty `cli_version`.** The command line is off, or the terminal was opened before it was turned on. See [Turn on the command line](Install-Obsidian#turn-on-the-command-line).
- **`app_found` is empty.** The app is not installed where the probe looks. The lint does not need it; see [Install Obsidian](Install-Obsidian) if you want it.
