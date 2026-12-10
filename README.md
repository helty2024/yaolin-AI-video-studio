# 追光影视

> **装在自己电脑上的短剧制作软件。从新建项目，到选画面风格、写剧本和分镜，再到生成视频，都在这一个客户端里完成。**

这是追光影视的公开仓库。这里放的是说明文档和 [Releases](https://github.com/helty2024/yaolin-AI-video-studio/releases) 里的安装包，**没有完整的应用源码**。平时使用请直接下载安装包，不用自己编译。

---

## 先看清两个版本号

这两个数字不是同一个东西。请分开看：

| 你在哪里看到 | 版本 | 意思 |
|---|---|---|
| 本机客户端：设置 → 更新 | **当前版本 v2.7.3** | 这台电脑上正在用的追光影视 |
| GitHub 的 Releases | **正式安装包 v2.5.2**（Windows） | 现在能从 GitHub 下载的正式 Windows 安装包 |
| GitHub 的 Releases | **正式安装包 v2.5.1**（Mac） | 现在能从 GitHub 下载的正式 Mac 安装包。v2.5.2 没有另发 Mac 包 |

下面这张图是本机追光影视的「设置 → 更新」页。左上角软件名是「追光影视」。页面里写着 **当前版本 v2.7.3**，同时写着 **最新发布 · 追光影视 v2.5.2**。也就是说：电脑里已经是 2.7.3，GitHub 上能下载的正式包还停在 2.5.2。

<p align="center">
  <img src="docs/screenshots/03-update-current-v2.7.3.png" alt="追光影视设置里的更新页：当前版本 v2.7.3，GitHub 最新发布 v2.5.2" width="860" />
  <br />
  <em>设置 → 更新：当前版本 v2.7.3；GitHub 最新发布仍是追光影视 v2.5.2</em>
</p>

2.7.3 的 Windows 正式安装包在 2026-11-20 已经打好，交给测试人员用过，但当时**没有发到 GitHub**。现在这台办公机上，记录里的那个安装包路径已经找不到这份文件。所以本页介绍的是 2.7.3 这个客户端本身有什么，**不能**理解成 GitHub 上已经有 2.7.3 的下载。

---

## 这是什么

追光影视是一款本地安装的短剧创作客户端。你在「项目启动台」新建一个短剧项目，在设置里选画面风格，再按步骤做剧本、角色和场景、分镜，以及视频提示词和视频。

它适合想在自己电脑上做短剧的人。生成视频、生成图片会按你接入的服务商计费，软件本身不会替你去跑这些付费生成。

<p align="center">
  <img src="docs/screenshots/01-project-launchpad.png" alt="追光影视项目启动台" width="720" />
  <br />
  <em>项目启动台：从新建第一个短剧项目开始</em>
</p>

<p align="center">
  <img src="docs/screenshots/02-style-presets.png" alt="追光影视设置里的风格预设" width="720" />
  <br />
  <em>设置 → 风格预设：选一种画面风格</em>
</p>

---

## 2.7.3 有什么不一样

2.7.3 仍然是追光影视的短剧客户端，接在 2.5 这条正式短剧线上。相对 GitHub 上的 2.5.2，后面这几版主要多了这些、也改了这些：

### 1. 多了一种提示词写法：小说体（无时间轴）

从 2.7.0 起，视频提示词多了一种独立写法，名字叫 **「小说体（无时间轴）」**。

- 它像写小说一样描述画面。
- 不按「0–3 秒、3–6 秒」这样切开。
- 不标注景别，也不写镜头运动。
- 原来的「标准」和「小说体」都还在，没有被替换。
- 默认仍是「标准」。换了这种写法之后，已经写好的提示词不会马上变，要重新生成才会变成新写法。

### 2. 镜头衔接修过，但下一镜不会自动生成

从 2.7.2 起，视频制作里的「镜头衔接」修过这些问题：

- 生成视频时，会把这一镜的开头画面、结尾画面真正带上。如果所用的模型不支持这种严格的首尾画面控制，不会拿一张普通参考图冒充。
- 生成前会检查整集。发现必须拦住的问题，就不会继续生成。
- 这一镜的片子出来之后，会自动抽出最后一帧，留给后面衔接用。
- 相邻两镜是不是同一个机位，会按场景、时间、正反打来判断。吃不准就标成待确认，不随便编。

请注意：**自动抽出最后一帧，不等于下一镜已经自动生成好了。** 下一镜仍要你自己确认后再生成。

### 3. 按钮挪了位置，视频页更干净

这是 2.7.3 这一版自己改的界面：

- 去掉了几乎每个页面右下角都飘着的「音频资产」按钮，避免挡住「生成」。
- 「音频资产」只留在两个地方：资产制作页里「重提角色」旁边，以及视频制作页里「参考素材」那一行的右侧。
- 「镜头衔接」改成视频制作页顶部、挨着「视频制作」标题的小按钮。点开后，面板仍从右下角弹出。
- 视频制作页不再显示「框架：…」「核心智能体：…」这类长说明。标题「视频制作」还在。完整说明仍在设置里。

---

## 下载

GitHub 上现在能下载的正式安装包：

**Windows 正式版：[v2.5.2](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v2.5.2)** · **macOS 正式版：[v2.5.1](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v2.5.1)** · 全部历史包见 [Releases](https://github.com/helty2024/yaolin-AI-video-studio/releases)

### Windows 10 / 11（x64）— v2.5.2

| 文件 | 直链 |
|------|------|
| Setup 安装包 | [ZhuiguangDramaAI-2.5.2-Win10-11-x64-Setup.exe](https://github.com/helty2024/yaolin-AI-video-studio/releases/download/v2.5.2/ZhuiguangDramaAI-2.5.2-Win10-11-x64-Setup.exe) |

```
SHA256 (Setup.exe)
37a5c7a56aea41160b07d0ad9e99cb436e254abe4b4d218ce0b27efefd5ff37e
```

大小：154203748 字节。

### macOS（Apple Silicon / arm64）— v2.5.1

v2.5.2 没有新的 Mac 安装包。Mac 请用 v2.5.1：

| 文件 | 直链 |
|------|------|
| DMG | [ZhuiguangDramaAI-2.5.1-macOS-arm64.dmg](https://github.com/helty2024/yaolin-AI-video-studio/releases/download/v2.5.1/ZhuiguangDramaAI-2.5.1-macOS-arm64.dmg) |

```
SHA256 (DMG)
651d2e8f4cb5474ba4df7d6848a514fc9faf39add44d14703f178a714a715925
```

安装包文件名里的 `ZhuiguangDramaAI` 是打包时的文件名。

**GitHub 上没有 2.7.3 的安装包。** 不要把上面的 2.5.2 或 2.5.1 当成 2.7.3。

---

## 安装

### Windows（v2.5.2）

1. 先关掉正在运行的追光影视。
2. 运行 `ZhuiguangDramaAI-2.5.2-Win10-11-x64-Setup.exe`（通常需要管理员权限）。
3. 默认安装到 `C:\Program Files\ZhuiguangDramaAI`。
4. 如果旧目录不能覆盖安装：先在「应用和功能」里卸载旧版，再安装这一版。
5. 安装包没有做代码签名。Windows 可能提示无法验证发布者。先核对上面的 SHA256，再决定是否运行。不要因此关闭系统安全防护。

### macOS（arm64，v2.5.1）

1. 退出旧版，打开 DMG，把应用拖到「应用程序」。
2. 如果系统拦截：到「系统设置 → 隐私与安全性」选择仍要打开。
3. 这个包是临时签名、没有公证，只支持 Apple Silicon。

---

## 版本对照

| 版本 | 是什么 | 在不在 GitHub 上 |
|------|--------|------------------|
| **本机客户端 2.7.3** | 这台电脑上的追光影视。设置 → 更新页写着「当前版本 v2.7.3」 | 没有对应的 GitHub 安装包 |
| [v2.5.2](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v2.5.2) | GitHub 当前正式版，只有 Windows 安装包，2026-11-10 | 有 |
| [v2.5.1](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v2.5.1) | 上一份同时有 Windows 和 Mac 的正式安装版。Mac 请用这个 | 有 |
| [v3.0.19-DEV](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v3.0.19-DEV) | 2026-11-25 的预发布，只有程序文件，没有安装包。不是正式安装版 | 有，但是预发布 |

仓库里的 [`RELEASE_NOTES.md`](./RELEASE_NOTES.md) 是版本索引。每个版本改了什么，以对应的 Release 页面为准。

---

## 常见问题

### 本仓库有完整应用源码吗？

没有。公开的是说明文档、服装资产相关的模块，以及 Releases 里的安装包。不能从这里自己编译出完整客户端。

### 为什么电脑里是 2.7.3，GitHub 下载却是 2.5.2？

因为 2.7.3 当时只做成了给测试人员的安装包，没有上传到 GitHub。本机客户端已经更新到 2.7.3，GitHub 上能下载的正式包仍是 Windows v2.5.2 和 Mac v2.5.1。

### 为什么 Windows 是 2.5.2，Mac 还是 2.5.1？

v2.5.2 只发了 Windows 安装包。Mac 请继续用 v2.5.1。不要把旧的 Mac 包理解成和 Windows 的 v2.5.2 功能完全一样。

### Windows 提示无法验证发布者？

安装包没有做代码签名。核对 SHA256 后可以继续，不要因此关闭系统安全防护。

### Mac 提示无法验证开发者？

这个包没有公证。按系统提示，在「隐私与安全性」里选择仍要打开，或者右键再打开。

---

**追光影视** — 本机客户端 **2.7.3** · GitHub 正式下载 Windows [v2.5.2](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v2.5.2) · macOS [v2.5.1](https://github.com/helty2024/yaolin-AI-video-studio/releases/tag/v2.5.1)
