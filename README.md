# aim — AppImage Manager

A lightweight Bash CLI for installing, updating, pruning, and uninstalling Linux `*.AppImage` applications distributed via GitHub Releases (e.g. Bambu Studio, FreeCAD, OrcaSlicer).

## Features

- **Version check & updates**: Compares locally installed versions against the latest GitHub release (stable or pre-release).
- **Multi-distro / multi-arch asset matching**: Filters release `*.AppImage` assets by regex (`asset_pattern`), with an interactive picker when multiple assets match.
- **Stable symlinks**: Installs versioned AppImages into `/opt/<app>/`, maintains a stable `<App>.AppImage` symlink and an optional `/usr/local/bin/<app>` symlink on `PATH`.
- **Keep latest *N* versions**: Retain the latest `N` AppImage versions (`keep_versions` / `--keep <N|all>`) for easy rollback, and prune older versions anytime.
- **Safe uninstaller**: Removes only `aim`-managed files (`*.AppImage`, `.version`, symlinks), verifies `bin_symlink` targets `install_dir`, and uses `rmdir` so unrelated files are never deleted.
- **`doas` and `sudo` support**: Auto-detects `doas` (when `/etc/doas.conf` exists) or `sudo`, and only elevates when the target directory isn't writable. Override with `--priv` or `AIM_PRIV_CMD`.
- **Ad-hoc installs**: Manage apps from `aim.conf` or install one-off GitHub repos directly via `--repo`.

## Requirements

- `bash` 4.3+
- `curl`
- `jq`
- GNU coreutils / findutils (`find`, `readlink`, `install`, `date`)
- `doas` or `sudo` (only when installing into root-owned paths like `/opt` or `/usr/local/bin`)

## Setup

```bash
git clone https://github.com/mrmena/aim.git
cd aim
chmod +x aim

# Put aim on your PATH (symlink resolution finds aim.conf automatically)
ln -sfn "$(pwd)/aim" ~/.local/bin/aim

# Create your config from the example template
cp aim.conf.example aim.conf
# Or store it in XDG config:
# mkdir -p ~/.config/aim && cp aim.conf.example ~/.config/aim/aim.conf
```

## Usage

```bash
# List configured apps, installed versions, and retained counts
aim list

# Check all configured apps (or a single app) for updates
aim check
aim check freecad

# Install or update an app (or all configured apps)
aim install bambustudio
aim install freecad --keep 3
aim update --all

# Inspect retained local versions and prune older ones
aim versions bambustudio
aim prune --all --keep 1

# Uninstall an app cleanly (add --yes to skip confirmation)
aim uninstall freecad

# Ad-hoc install without editing aim.conf
aim install orcaslicer --repo https://github.com/SoftFever/OrcaSlicer --pattern 'Ubuntu2404.*\.AppImage$'

# Show version or full CLI help
aim --version
aim --help
```

## Configuration

Config lookup order (first match wins):

1. `--config <file>` or `$AIM_CONFIG`
2. `${XDG_CONFIG_HOME:-~/.config}/aim/aim.conf` (if it exists)
3. `<script_dir>/aim.conf`

See [`aim.conf.example`](aim.conf.example) for all supported keys and examples.

### Environment variables

| Variable | Description | Default |
| --- | --- | --- |
| `AIM_CONFIG` | Override config file path | auto (see above) |
| `AIM_INSTALL_ROOT` | Default parent directory for installs | `/opt` |
| `AIM_BIN_DIR` | Default directory for `PATH` symlinks | `/usr/local/bin` |
| `AIM_KEEP_VERSIONS` | Default number of versions to keep (`N >= 1` or `all`) | `2` |
| `AIM_PRIV_CMD` | Force privilege command (`doas`, `sudo`, etc.) | auto (`doas` → `sudo`) |
| `GITHUB_TOKEN` | Optional GitHub token to raise API rate limits | unset |
