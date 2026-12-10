# 版本索引

> 每个版本的完整说明以 GitHub Releases 页面为准。本文件只用来对照版本号。

## 先分清现在的版本

| 版本 | 说明 |
|------|------|
| **GitHub Latest · v2.7.3** | [追光影视 v2.7.3](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v2.7.3)，2026-12-10 15:40（亚洲/上海）发布。正式版，不是预发布。只有 Mac（Apple 芯片）DMG `ZhuiguangDramaAI-2.7.3-macOS-arm64.dmg`，234474528 字节，SHA256 `7a79156f6a30e8777f51d60472c1eae033d8bd6e8620c694873f68e715f0a168`。同页还有 `ZhuiguangDramaAI-2.7.3-macOS-arm64.dmg.sha256` 和 `RELEASE-NOTES-v2.7.3.md`。这份 DMG 按已安装的 Mac 追光影视 2.7.3 重新打包，临时签名，没有公证。发布页没有 Windows 安装包。 |
| **本机客户端 2.7.3** | 追光影视本机短剧客户端。设置 → 更新页显示「当前版本 v2.7.3」。[README](./README.md) 里的更新页截图拍在这次发布之前，当时页面上的最新发布还是 v2.5.2。 |
| **Windows 正式版 v2.5.2** | GitHub 上现在能下载的正式 Windows 安装包。 |
| **Mac v2.5.1** | 更早的 Mac 安装包，还能下载。现在的 Mac 下载是 v2.7.3。 |

## 追光影视 2.7.3

追光影视短剧客户端 2.7.3。Mac 安装包已经发到 GitHub，见 [v2.7.3](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v2.7.3)。2026-11-20 打过的 Windows 安装包这次没有找到，所以这一版没有附上 Windows 安装包。Mac 的 DMG 是按已安装的 Mac 客户端重新打包的。

相对 v2.5.2，这条线后来加上了：

- 新增提示词写法「小说体（无时间轴）」：按小说方式写画面，不按秒切开，不标景别。
- 镜头衔接修复：生成时带上首尾画面；生成前的硬问题会拦住生成；片子出来后自动抽出最后一帧。抽出最后一帧不等于下一镜已经生成。
- 2.7.3 调整按钮位置：去掉全局右下角的「音频资产」悬浮按钮；音频入口只在资产制作和视频制作里；镜头衔接改到视频制作页顶部的小按钮；视频页不再显示框架和核心智能体的长说明。

更新页截图见 [README](./README.md)。那张图拍在 v2.7.3 发布之前，页面上写的最新发布仍是 v2.5.2。

## GitHub 正式版

- **[v2.7.3](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v2.7.3)** — 当前 GitHub Latest，只有 Mac（Apple 芯片）安装包  
  - 2026-12-10 15:40（亚洲/上海）  
  - DMG SHA256: `7a79156f6a30e8777f51d60472c1eae033d8bd6e8620c694873f68e715f0a168`  
  - 大小：234474528 字节

- **[v2.5.2](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v2.5.2)** — Windows 正式安装包。现在的 Windows 下载用这个  
  - 2026-11-10（亚洲/上海）  
  - SHA256: `37a5c7a56aea41160b07d0ad9e99cb436e254abe4b4d218ce0b27efefd5ff37e`

- **[v2.5.1](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v2.5.1)** — 更早的 Mac 正式安装包。现在的 Mac 下载是 v2.7.3  
  - DMG SHA256: `651d2e8f4cb5474ba4df7d6848a514fc9faf39add44d14703f178a714a715925`

## 预发布

- **[v3.0.19-DEV](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v3.0.19-DEV)** — 2026-11-25 预发布，只有程序文件，没有安装包。不是正式安装版。

## 更早的版本

- [v2.5.0](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v2.5.0) — 音频资产管理
- [v2.4.1](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v2.4.1) 及更早，见 [Releases](https://github.com/helty2024/yaolin-AI-video-studio/releases)
