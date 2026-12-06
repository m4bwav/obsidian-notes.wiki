**Obsidian is optional.** obsidian-notes reads and writes plain markdown files, so the lint, the index writer and the link converter work without it. Install Obsidian to read your notes as a vault (links, backlinks, graph view). Turn on its command line too if you want the agent to ask Obsidian directly, for example to list your vaults.

## Do you already have it?

Run the skill's probe from the clone:

```sh
python skills/obsidian-notes/scripts/vault_lint.py --probe
```

On the PC that ran these pages, on 2026-12-06, with the app installed and the command line not yet turned on:

```text
{
  "cli_on_path": "D:\\Program Files\\Obsidian\\obsidian.COM",
  "cli_shim": "D:\\Program Files\\Obsidian\\Obsidian.com",
  "cli_version": "",
  "vaults": [],
  "app_found": "D:\\Program Files\\Obsidian\\Obsidian.exe",
  "enable": "Obsidian > Settings > General > Command line interface (needs the 1.12.7+ installer; restart the terminal afterwards, or call cli_shim by full path)"
}
```

`app_found` shows the app; an empty `cli_version` means the command line is off.

## Windows

1. Go to the official download page, <https://obsidian.md/download>, and click the Windows download.
2. Run the installer; Obsidian opens when it finishes.

Or with winget:

```sh
winget install --id Obsidian.Obsidian --exact
```

## macOS

Not tested on macOS; written from <https://obsidian.md/download>, read 2026-12-06. Download the `.dmg`, open it and drag Obsidian into Applications.

## Linux

Not tested on Linux; written from <https://obsidian.md/download>, read 2026-12-06. The page offers an AppImage, a `.deb` for Debian and Ubuntu, and a Flatpak and Snap.

## Open a folder as a vault

In Obsidian, choose **Open folder as vault** and pick your notes folder. Running `vault_lint.py <folder> --vault-init` first writes `.obsidian/app.json` so Obsidian makes relative markdown links and ignores build folders, plus matching `.gitignore` lines.

## Turn on the command line

1. In Obsidian, open **Settings**, then **General**.
2. Turn on **Command line interface**. It needs an install made with the 1.12.7 or later installer; if the switch is missing, download and run the current installer.
3. Close the terminal and open a new one, then run the probe again: `cli_version` should show a version and `vaults` your vaults.

The command line was not turned on for this wiki, so its output after step 3 is not shown.
