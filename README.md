# 观澜 Windows 内测版

[下载 Windows x64 安装包](https://github.com/laurenzhong/guanlan-desktop-updates/releases/latest/download/Guanlan-Windows-x64.exe) · [查看版本说明和 SHA-256](https://github.com/laurenzhong/guanlan-desktop-updates/releases/latest)

此仓库只用于发布内测程序。标记为 Latest 的版本仍是内测版。下载和检查更新均无需 GitHub 账号。

## 首次使用

1. 下载 `Guanlan-Windows-x64.exe`。安装器尚无 Windows 发布者签名。请核对下载地址，在 PowerShell 中运行 `Get-FileHash .\Guanlan-Windows-x64.exe -Algorithm SHA256`，与对应版本说明中的摘要比较。来源不明或不一致时请勿运行。
2. 退出旧版，备份重要资料，为当前 Windows 用户安装到专用程序目录。启动后可在登录前检查更新。工作台需要观澜账号，当前仅内测项目的组织成员邮箱能收到注册和找回邮件。账号登录不会把其他电脑上的资料同步过来。
3. 使用 alpha.4 或更早版本的用户需要手动安装一次联网版。打开「检查更新」，看到「在线更新」即可确认接入。

## 后续更新

启动时和运行期间每六小时自动检查一次，也可以从登录页、工作台设置或托盘检查。需要能访问 GitHub 及其下载服务。客户端向 GitHub 请求公开文件，网络服务会接收 IP 地址等正常连接信息。更新检查不发送账号密码、工作区或交易记录。

发现新版后，程序会在后台下载并校验。先保存草稿，再选择「重启并更新」并确认。重启会短暂停止监控，需要重新登录。兼容的上一版可从更新窗口切回，回退程序不会回退个人资料。请保留最初安装的程序目录，并在系统盘为工作区保留至少 2 GiB，另为每个版本留出约 500 MB。

离线或下载失败时，当前版本仍可继续使用。请稍后重试。`latest.json`、`update.json` 和 `Guanlan-Windows-x64.bin` 供客户端校验和更新使用，无需手动下载。GitHub 自动提供的 Source code 压缩包只含本仓库的说明文件。
