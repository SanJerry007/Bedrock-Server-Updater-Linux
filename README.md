# Minecraft Bedrock Server Updater for Linux

[简体中文](README_CN.md)

Update an existing Minecraft Bedrock Dedicated Server on Linux with a Python script that backs up the server and keeps its worlds and settings.

Run the updater once per server directory. It estimates the installed version from the newest vanilla behavior pack. When it detects a newer release, it downloads the Linux server from Minecraft, archives the existing installation, then applies the update. You control when the server stops and starts.

## Quick Start

Use Python 3.8 or later. Clone the updater separately from your server and install its dependency.

```sh
git clone https://github.com/SanJerry007/Bedrock-Server-Updater-Linux.git
cd Bedrock-Server-Updater-Linux
python3 -m venv .venv
. .venv/bin/activate
python -m pip install requests
```

Stop the server. Replace `/srv/bedrock` with its absolute directory, without a trailing slash. Give the updater its own download directory because cleanup deletes files there.

```sh
python auto_update.py --server_dir /srv/bedrock \
  --download_dir "$HOME/.cache/bedrock-updater"
```

The default is an in-place update. Worlds, `allowlist.json`, and `permissions.json` stay in place. In `server.properties`, existing keys keep their values, new keys get the release defaults, and retired keys are dropped. Check the output, restore the executable bit with `chmod +x /srv/bedrock/bedrock_server`, then restart the server.

## Backup and Directory Options

| Option | Behavior |
| --- | --- |
| `--backup_dir` | Writes a timestamped ZIP to a sibling directory named `server_backups` by default. Use a dedicated backup directory outside the server tree. |
| `--backup_type 7z` | Creates a 7z archive instead. Install the optional dependency with `python -m pip install py7zr`. |
| `--keep_backup_num 5` | Keeps the five newest backups. The default (`-1`) keeps all backups. |
| `--keep_cache_num 1` | Keeps the latest downloaded archive. The default (`0`) removes all regular files in the download directory after an update. |
| `--target_dir` | **Moves the installation.** Use a new directory outside the original tree. The updater copies worlds and access files, merges properties, then deletes the original directory. Recover other custom files from the backup. |

## Compare Bedrock Server Updaters

| Tool | When to Choose It | Backup and Restart |
| --- | --- | --- |
| [Bedrock Server Updater for Linux](auto_update.py) | You already have a Linux server directory and want a standalone Python command. | Archives the installation before updating. You restart the server. |
| [Bachperson’s Bedrock Server Updater](https://github.com/Bachperson/Bedrock-Server-Updater) | You manage multiple Windows server directories with PowerShell. This project began as a Python rewrite of that script. | Backs up configuration files and restarts the configured servers. |
| [LinuxGSM](https://linuxgsm.com/servers/mcbserver/) | You want one Linux tool to install, start, monitor, and update Bedrock. | Provides a separate whole-server backup command. An update restarts a running server. [Update documentation](https://docs.linuxgsm.com/commands/update) |

## Verified Run

On Ubuntu 24.04 under WSL, one in-place update downloaded Bedrock 1.26.66.1 into a synthetic installation. Its pre-update ZIP contained all four sample files byte for byte. After the update, the world file and both access lists still matched, and the merged properties kept the configured server name. The run checked files only.

## License

[MIT](LICENSE).
