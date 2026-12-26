# 无名杀 · 金阙（Yomi 自制版）

[最新 Windows 稳定版与更新说明](https://github.com/Yongming06/yomi-release/releases/latest)　·　[直接下载完整包](https://github.com/Yongming06/yomi-release/releases/latest/download/yomi-full-win64.zip)　·　[历史版本](https://github.com/Yongming06/yomi-release/releases)

## 第一次玩

下载 Windows 64 位完整包 `yomi-full-win64.zip`，解压到一个新的空文件夹，再双击 `YomiNoname.exe`。同一版本同时提供带版号和不带版号的完整包时，下载其中一个即可。

## 有旧版和存档

**请先退出所有游戏窗口，把旧游戏文件夹备份到另一个位置。** 保留 `yomi-data`、重要录像和手工导出的文件。仅导出设置无法备份录像库和自定义卡面。

1. 先看[最新稳定版说明](https://github.com/Yongming06/yomi-release/releases/latest)，核对自己的版本、允许升级的起始版本和附件。不要用旧目录里的 `更新.cmd` 或 `updater.cmd` 覆盖原版。
2. 如果当版提供离线增量，且你的原目录完全符合要求，请按当版说明配齐同一次发布的增量 ZIP、`Yomi-Update.cmd` 和 `Yomi-Update.ps1`。更新工具会在原目录旁创建新版。不要自行将增量 ZIP 解压到旧目录。
3. 如果起始版本不符、原目录改过、升级中断或提示校验失败，保留原目录和备份。可以把完整包解压到另一个空目录单独体验。新目录不会自动合并旧进度。
4. 升级后先在新版里核对存档槽、设置、录像和自定义卡面。遇到空档先退出，确认实际使用的版本、数据目录和端口。**不要清档、卸载或用空数据覆盖旧存档。**

需要回退时，先关闭新版，再打开保留的旧版。两个目录的进度不会自动同步。v0.21.0 重开时可能把身份局反贼选将数重设为 3，并开启动画，切换前请记下这两项偏好。

## 版本说明

稳定版以 [Releases 最新稳定版](https://github.com/Yongming06/yomi-release/releases/latest) 为准。带 Alpha 或 Beta 后缀的是测试版本。版本变化、已知限制和对应源码请优先查看该次发布的说明与附件。

## 📜 源码（GPL 3.0）

本程序基于《无名杀》（<https://github.com/libnoname/noname>，GPL 3.0）修改而来，
**禁止商用**。本体和自制内容的历史补丁见 [`source/patches/`](source/patches/)。新版本如附带源码补丁包，请使用与该版本匹配的附件和构建说明。

- 历史补丁的上游基底提交为 `fb3f2011d063`
- 重建旧版请参阅 [`source/HOW-TO-BUILD.md`](source/HOW-TO-BUILD.md)
