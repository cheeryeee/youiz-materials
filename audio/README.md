# 原始口播

本地音频使用素材 ID 命名；索引在 [audio-catalog.json](../audio-catalog.json)。大文件从 [素材 Release](https://github.com/cheeryeee/youiz-materials/releases/tag/materials-2026-12-11) 下载，Git 不追踪 MP3 原件。

在仓库根目录执行：

```powershell
gh release download materials-2026-12-11 --repo cheeryeee/youiz-materials --pattern '*.mp3' --dir audio
```
