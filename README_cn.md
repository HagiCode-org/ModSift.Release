# ModSift.Release

[English](./README.md)

ModSift 的公开下载镜像。ModSift 是一个面向 PC 游戏模组的安全扫描桌面工具:在你启用模组之前,列出模组里有哪些值得留意的 API 调用和代码位置,由你自己决定是否启用。规则命中不代表模组有恶意。它读取《逃离鸭科夫》和《深空当铺》的 Steam 创意工坊模组。

**[发布页](https://github.com/HagiCode-org/ModSift.Release/releases)** · **[文档](https://github.com/HagiCode-org/ModSift.Docs)**

## 下载

在[发布页](https://github.com/HagiCode-org/ModSift.Release/releases)获取最新版本。每个版本包含:

- `ModSift-linux-x64-<version>.zip` 和 `ModSift-<version>-linux-x64.tar.gz`,另有一个 `.AppImage`:Linux x64
- `ModSift-win32-x64-<version>.zip`、`Setup` 安装包 `.exe` 和便携版 `.exe`:Windows x64
- `ModSift-<version>-arm64.dmg`(Apple 芯片)和 `ModSift-<version>-x64.dmg`(Intel):macOS
- `ModSift-win-x64-<version>-unsigned.msix`:未签名的 Microsoft Store 包(由商店签名)

解压 zip 后运行,或运行安装包、便携版 `.exe`。ModSift 在你自己的电脑上读取创意工坊内容,并离线扫描。

macOS 版没有签名和公证,首次打开会被系统拦截。到“系统设置 → 隐私与安全性”点击“仍要打开”,或执行 `xattr -dr com.apple.quarantine /Applications/ModSift.app`。

## 关于本仓库

- 本仓库只放下载文件。应用代码在别处开发,不在这里公开。
- 发布文件由同一版本标签的构建复制而来,所以本页版本与构建一致。
- ModSift 是专有软件,保留所有权利。你可以下载并运行已发布的构建,详见 [LICENSE](./LICENSE)。

## 链接

- 文档:<https://github.com/HagiCode-org/ModSift.Docs>
- Hagicode:<https://hagicode.com>
