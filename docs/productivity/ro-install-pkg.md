## What it does

`ro-install-pkg` audits candidate Arch Linux and AUR packages from a website, GitHub repository, or package query, adds the chosen package to the Chezmoi `packages.json` single source of truth, installs it cleanly, ensures its desktop icon renders properly in Clavis Spotlight and Dock, and ships the change via a pull request. The [agent](https://www.aihero.dev/ai-coding-dictionary/agent) never overwrites unrelated local dotfiles during installation and never leaves a GUI app with a stale generic icon in Clavis.

## When to reach for it

You invoke this by typing `/ro-install-pkg`, and the agent won't reach for it on its own. Reach for it whenever you discover a tool or desktop application and want it vetted, installed declaratively, and committed to your dotfiles.

| Situation | What to do |
| --- | --- |
| You have an AUR package name, GitHub URL, or website to evaluate and install | Type `/ro-install-pkg` with the link or package name |
| You want to pick between competing AUR packages (`-bin`, `-appimage`, source) | Type `/ro-install-pkg`; it audits PKGBUILDs and pauses for your pick |
| You only want to upgrade tools already in your dotfiles stack | Run `make stack-update` or `rf-stack-update` instead |

## Prerequisites

This skill assumes an Arch Linux machine with `pacman`, `yay`, `chezmoi`, and `gh`, plus a Chezmoi dotfiles repository whose `packages.json` drives a `01-install-packages.sh` script. The icon and Dock verification step uses `magick`, `qs` (Quickshell), and `clavis-shell.service` when running under Niri and Clavis.

## Audit, SSoT install, and Clavis icon verification

The workflow has one guiding rule: **verify before installing, and reload before closing**.

1. **Upstream and PKGBUILD audit:** compares official repos and AUR candidates by checking real upstream URLs, SHA-256 digests against GitHub Releases, dependency hygiene (catching stale Electron lists or missing `webkit2gtk-4.1`), `!strip` flags, and `/usr/bin` symlinks.
2. **Scoped Chezmoi apply:** edits `.chezmoidata/packages.json` inside `chezmoi source-path`, validates it with `make packages-check`, and runs only `01-install-packages.sh` so uncommitted local config tweaks stay untouched.
3. **Spotlight and Dock icon fix:** for GUI apps, runs `03-hicolor-icons.sh`, verifies PNG contrast and `StartupWMClass` uniqueness against Clavis `DockModel.js` in a fresh Quickshell process, and restarts `clavis-shell.service` so Qt's in-memory icon cache picks up the new icon.
4. **Clean PR shipping:** commits on a feature branch without AI trailers, opens a PR to `master`, squash-merges it, and fast-forwards the local Chezmoi source checkout.

## Common questions

**Why does a newly installed app show a generic icon in Clavis Spotlight or Dock even when its PNG exists in `/usr/share/icons/hicolor/`?**

`clavis-shell.service` caches icon themes in memory at startup. Even after `pacman` updates the hicolor cache on disk, Quickshell keeps falling back to the generic executable icon until `systemctl --user restart clavis-shell.service` runs.

**Will running this overwrite my uncommitted changes in `~/.config/`?**

No. The skill targets only `$HOME/01-install-packages.sh` (and `$HOME/03-hicolor-icons.sh` for GUI apps) instead of running a full `chezmoi apply --force`.

## It's working if

- Before installing, you see a clear verdict comparing AUR/repo options with verified SHA-256 checksums and real PKGBUILD findings.
- After installing, `pacman -Qi <pkg>` reports the package, and the app displays its real icon in both Clavis Spotlight and Dock.
- Your Chezmoi source repository ends cleanly on `master` with the merged PR commit and no leftover feature branch.

## Where it fits

`ro-install-pkg` is a **reach-for-it-anytime standalone** for adding new packages to an Arch + Chezmoi + Clavis workstation. For the complete map of skills, consult [ask-matt](https://aihero.dev/skills-ask-matt).
