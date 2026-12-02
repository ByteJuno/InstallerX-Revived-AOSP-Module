# InstallerX Revived AOSP Module

**简体中文** | [English](README_EN.md)

自动同步构建的 Magisk / KernelSU / APatch 模块，将 [InstallerX Revived](https://github.com/wxxsfxyzm/InstallerX-Revived) 安装为系统默认安装包安装程序（`com.android.packageinstaller`）。

## 工作方式

- GitHub Actions 每 6 小时检查一次上游最新发布版本（正式版或预览版，取较新者）。
- 若该版本尚未构建，则从上游源码使用 `-PAPP_ID=com.android.packageinstaller` 编译，使用本仓库固定密钥签名，并按官方 AOSP 模块目录结构打包（`system/priv-app/PackageInstaller/PackageInstaller.apk`）。
- 同步更新 `update.json`，Root 管理器可直接检测到更新并一键刷入升级。

## 安装

1. 从 [Releases](../../releases/latest) 下载最新的 ZIP 包，在 Magisk / KernelSU / APatch 中刷入。
2. 重启手机。

新版本发布会推送到 Telegram 频道 [@ByteJuno](https://t.me/ByteJuno)，欢迎关注。

模块 ID 为 `com.android.packageinstaller`，与官方 AOSP 模块一致，可直接覆盖更新。

## 注意事项

- APK 使用本仓库自有密钥签名，与上游官方签名不同。从官方模块切换过来时，系统安装器签名会变更一次；之后本仓库的后续更新签名保持固定。
- APK 的 `versionCode` 为 `1000000000 + 上游提交数`（git commit count），以确保高于系统自带安装器的版本号（例如 ColorOS 17 自带 `17000001`），避免被 `PackageManager` 忽略，且后续更新不会降级。
- 请勿手动覆盖安装其他 `com.android.packageinstaller` APK：`/data` 分区中更高 `versionCode` 的更新会遮蔽本模块替换的系统安装器。
- 除修改应用 ID 与 `versionCode` 偏移外，构建产物均基于上游未修改源码。如遇到应用本身的问题，请仅在官方构建同样复现时再向上游反馈。

## 许可证

模块脚本采用 GPL-3.0 协议，与上游保持一致。
