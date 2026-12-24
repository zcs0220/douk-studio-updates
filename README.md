# DouK Studio 安卓版更新

本仓库用于发布 DouK Studio 安卓版的更新清单与安装包。

- 更新清单：`https://github.com/zcs0220/douk-studio-updates/releases/latest/download/mobile_update.json`
- 安装包：`https://github.com/zcs0220/douk-studio-updates/releases/latest/download/DouK-Studio-Android.apk`

## 安装与更新

首次请下载 Release 里的 `DouK-Studio-Android.apk` 安装（v1.2.0 起支持直接从 GitHub 检查更新）。安装后在 App 右上角打开「检查更新」，无论手机在 Wi-Fi 还是移动网络下都会读取本仓库的最新 Release。

每次更新都会校验清单中的 SHA-256，并依赖 Android 同签名覆盖安装保护，不要丢失签名 keystore。