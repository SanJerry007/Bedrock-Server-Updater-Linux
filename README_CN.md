# Linux 版 Minecraft 基岩版服务器更新工具

[English](README.md)

用 Python 脚本更新已有的 Linux 版 Minecraft 基岩版专用服务器（BDS）。更新前会备份服务器目录，并保留存档和设置。

每次运行处理一个服务器目录。脚本根据最新的原版行为包估算本地版本，检测到新版后，从 Minecraft 下载 Linux 服务端，备份原目录，再更新文件。停服和启动的时间由你决定。

## 快速开始

需要 Python 3.8 或更高版本。在服务器目录外克隆本仓库并安装依赖。

```sh
git clone https://github.com/SanJerry007/Bedrock-Server-Updater-Linux.git
cd Bedrock-Server-Updater-Linux
python3 -m venv .venv
. .venv/bin/activate
python -m pip install requests
```

先停服。把 `/srv/bedrock` 换成服务器的绝对路径，末尾不要加斜杠。给下载缓存单独建一个目录，脚本更新后会清理里面的文件。

```sh
python auto_update.py --server_dir /srv/bedrock \
  --download_dir "$HOME/.cache/bedrock-updater"
```

默认在原目录更新，存档、`allowlist.json` 和 `permissions.json` 都保留在原处。脚本合并 `server.properties` 时，沿用新旧版本共有设置项的旧值，新增项取新版默认值，删除新版已弃用的项。查看输出，运行 `chmod +x /srv/bedrock/bedrock_server` 恢复执行权限，然后启动服务器。

## 备份和目录选项

| 选项 | 用法 |
| --- | --- |
| `--backup_dir` | 默认将带时间戳的 ZIP 存入服务器的同级目录 `server_backups`。自定义备份目录时，在服务器目录外选一个专用目录。 |
| `--backup_type 7z` | 以 7z 格式备份。先运行 `python -m pip install py7zr` 安装可选依赖。 |
| `--keep_backup_num 5` | 保留最近五份备份。默认值 `-1` 表示全部保留。 |
| `--keep_cache_num 1` | 保留最新的下载包。默认值 `0` 表示更新后删除下载目录里的所有普通文件。 |
| `--target_dir` | **会迁移服务器并删除原目录。** 在原目录之外指定一个新目录。脚本复制存档、白名单和权限文件，合并设置，然后删除原目录。其他自定义文件可从备份中取回。 |

## 基岩版服务器更新工具对比

| 工具 | 适用场景 | 备份与重启 |
| --- | --- | --- |
| [本项目](auto_update.py) | 已有 Linux 服务器目录，只需要一条独立的 Python 更新命令。 | 更新前备份整个安装目录，由你重启服务器。 |
| [Bachperson 的基岩版更新工具](https://github.com/Bachperson/Bedrock-Server-Updater) | 用 PowerShell 管理多个 Windows 服务器目录。本项目最初就是用 Python 重写这个脚本。 | 备份配置文件，并重启配置中列出的服务器。 |
| [LinuxGSM](https://linuxgsm.com/servers/mcbserver/) | 想用同一个 Linux 工具安装、启动、监控和更新基岩版服务器。 | 提供独立的整服备份命令。如果更新前服务器正在运行，更新后会自动重启。[更新命令文档](https://docs.linuxgsm.com/commands/update) |

## 实测结果

在 WSL 的 Ubuntu 24.04 中，用模拟的服务器目录做了一次原地更新，下载了基岩版 1.26.66.1。更新前生成的 ZIP 收录了全部四个样本文件，内容逐字节一致。更新后，存档文件、白名单和权限文件的内容仍与原件一致，合并后的设置也保留了原服务器名称。这次实测只检查了文件。

## 许可证

[MIT](LICENSE)。
