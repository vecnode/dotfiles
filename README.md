# 🗃️ ~ dotfiles

Dotfiles for Windows 11, Ubuntu and disposable Vagrant VMs.

![Windows 11](https://img.shields.io/badge/Windows-11-0078D4?logo=windows&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-Ubuntu%20%7C%20Arch-FCC624?logo=linux&logoColor=black) [![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Keep this list current:** every new setting in a script
gets its own line here.

### Windows 11

`setup_dotfiles.bat` → `global_configs.ps1`

- Self-elevates via UAC, backs up and installs `~/.ssh/config`.
- Disables TIPC keystroke collection.
- Opts out of language-list exposure to websites.
- Disables suggested content in Settings.
- Disables speech, inking and typing personalization.
- Disables Windows feedback prompts (SIUF).
- Disables Start menu app suggestions.
- Sets diagnostic telemetry to Basic.
- Shows file extensions in Explorer.
- Stops network thumbnail caching (Thumbs.db).
- Disables Bing results in Start search.
- Removes Bing Finance/News/Sports/Weather, OfficeHub and Get Started.
- Disables consumer features (automatic app reinstalls).
- Disables Defender cloud protection.
- Disables Defender automatic sample submission.
- Shows hidden files in Explorer.
- Shows the full path in the Explorer title bar.
- Disables the Narrator hotkey (Win+Enter).
- Adds extra CloudContent hardening.
- Blocks OneDrive sync.
- Hides OneDrive from Explorer and startup.
- Disables sleep and monitor timeouts, AC and battery.
- Disables hibernation.
- Disables the screensaver.
- Sets a solid black wallpaper.
- Enables Win32 long paths.
- Disables license-validation scheduled tasks.
- Firewall-blocks `sppsvc` (activation phone-home).

### Ubuntu 22.04 / 24.04

`setup_dotfiles.sh` → `global_configs.sh`

- Refuses to run as root; installs `~/.ssh/config` at 0600.
- Writes a runnable dconf restore script before changing keys.
- Disables online search providers in the GNOME overview.
- Disables GNOME Software promos and background downloads.
- Disables crash upload (whoopsie) and generation (apport).
- Disables the apport crash prompt.
- Opts out of `ubuntu-report` telemetry.
- Opts out of popularity-contest, config and timer.
- Disables Canonical Pro/ESM and MOTD phone-home timers.
- Disables MOTD advertising (`ENABLED=0`).
- Empties the apt ESM advertising hook.
- Removes and holds GNOME bloat packages, then autoremoves.
- Holds snap auto-refresh for 60 days.
- Reports configured GNOME Online Accounts instead of deleting them.
- Shows hidden files, full paths and local-only thumbnails in Files.
- Disables the Orca screen reader and its hotkey.
- Disables sleep and screen blanking, AC and battery.
- Ignores the lid switch (logind drop-in).
- Masks hibernation targets.
- Disables the screensaver and screen lock.
- Sets a solid black background, light and dark.
- Raises inotify and file-max limits for large builds.

### Vagrant VMs

`install.sh`

- Symlinks `.bashrc`, `.vimrc` and `.gitconfig` into `$HOME`.
- Symlinks `.bashrc_arch` or `.bashrc_ubuntu` for the guest distro.
- Backs up existing files to `*.bak.<timestamp>`.
- Creates `~/.vim/undo`, `~/.vim/backup` and `~/.vim/swap`.
- Installs `btop`, `firefox` and `konsole` (+`inkscape` on Ubuntu).
- `.bashrc`: vim as editor, long history, aliases.
- `.bashrc_arch`: Firefox as `$BROWSER`, pacman aliases.

## Layout

- `vn-personal/win11/` — Windows 11.
- `vn-personal/ubuntu/` — Ubuntu 22.04 / 24.04.
- `vagrant/` — VM dotfiles: `common/`, `arch-linux/`, `ubuntu-linux`.
- `install.sh` — links `vagrant/` into `$HOME`, installs packages.

## Usage

- Windows 11: `cd vn-personal\win11; .\setup_dotfiles.bat`
- Ubuntu: `cd vn-personal/ubuntu; ./setup_dotfiles.sh --dry-run`
- Vagrant guest: `./install.sh`

## License

MIT © vecnode. See [LICENSE](LICENSE).
