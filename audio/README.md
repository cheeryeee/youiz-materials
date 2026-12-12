# 完整原始口播

本地文件使用素材 ID 命名；索引在 [audio-catalog.json](../audio-catalog.json)。完整原件存放于 [素材 Releases](https://github.com/cheeryeee/youiz-materials/releases)，Git 不追踪这些大文件。

在仓库根目录执行以下命令下载两批原件，已有同名文件时先核对索引中的 SHA256：

```powershell
gh release download materials-2026-12-11 --repo cheeryeee/youiz-materials --pattern '*.mp3' --dir audio
gh release download materials-2026-12-12 --repo cheeryeee/youiz-materials --pattern '*.mp3' --dir audio
```
