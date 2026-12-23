<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/fx-dark.svg">
    <img src="docs/images/fx-light.svg" width="140" alt="Fx">
  </picture><br>
  Findx
</h1>

<p align="center">
  <strong>为 macOS 打造的原生多窗格文件管理器</strong><br>
  分栏管理文件，并集成多个 Mac 文件处理功能。
</p>

<p align="center">
  <a href="README.zh-CN.md"><img src="docs/images/zh-active.svg" alt="中文" height="32"></a> &nbsp; <a href="https://github.com/levy-ql/Findx#readme"><img src="docs/images/en.svg" alt="English" height="32"></a>
</p>

<p align="center">
  <a href="https://github.com/levy-ql/Findx/releases/latest"><img src="https://img.shields.io/badge/release-v1.0-5082e6" alt="release v1.0"></a>
  <img src="https://img.shields.io/badge/macOS-26%2B%20Apple%20Silicon-000000" alt="macOS 26+ Apple Silicon">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-orange" alt="license GPL-3.0"></a>
</p>

<p align="center">
  <strong><a href="https://github.com/levy-ql/Findx/releases/latest/download/Findx.dmg">下载 Findx.dmg</a></strong> ·
  <a href="#安装">安装</a> ·
  <a href="#功能一览">功能一览</a> ·
  <a href="#常用快捷键">快捷键</a> ·
  <a href="https://github.com/levy-ql/Findx/releases">发布页</a> ·
  <a href="#常见问题">常见问题</a> ·
  <a href="#反馈">反馈问题</a>
</p>

Findx 旨在提供原生的 macOS 体验，支持多窗格浏览，并内置压缩解压、PDF 处理等工具。

## 一个窗口，多个文件夹

把「下载」放在左边，右边上下打开「账单」和「照片」。收到的发票往上拖，旅行照片往下拖，整理完一批，左边还停在刚才的位置。

<p align="center">
  <img src="docs/images/panes-zh-Hans.webp" width="800" alt="拖动标签页拆分窗格，再把第三个文件夹放到右下方">
</p>

把标签页拖到窗格边缘就能分窗，也可以直接选用 **12 种布局**中的一种。每个窗格都有自己的标签页和视图，左边用画廊挑照片，右边用列表核对文件名。为不同项目建好工作区，下次打开就能接着整理。

## 文件分散在各处，也能一起分享

演示稿在桌面，预算表在文稿，刚改好的项目计划还在下载里。每找到一份，就按 <kbd>⌘J</kbd> 放进**暂存架**。收齐后，直接从暂存架把三份文件一起发给同事。

<p align="center">
  <img src="docs/images/shelf-zh-Hans.webp" width="800" alt="把项目计划、季度总结和年度预算依次放进暂存架">
</p>

已经拖起文件了？左右轻晃鼠标，就能唤出浮动暂存架。多个 Findx 窗口共用同一个暂存架，清空后原文件仍留在各自的文件夹里。

## 右键一步完成，不用再装一堆小工具

平时在 Mac 上整理文件，常要分别装解压缩软件、图片压缩工具、PDF 合并工具、对比工具和右键扩展。Findx 把这些高频处理功能直接收进右键菜单与右侧预览栏里，选中文件就能就地完成。

右键菜单支持自由排序、分组和新建子菜单，也可以按需接入已安装的访达扩展。双击压缩包直接解压到原路径；小于 50 MB 的压缩包不用解压，在右侧预览栏就能逐级查看并打开里面的文件。

## 功能一览

### 浏览与搜索

- **快速查看**　按空格预览文件，用方向键接着看同一目录（或分栏当前子目录）里的其他文件。
- **目录过滤**　用关键词、通配符或正则表达式缩小范围。需要再往下找时，勾选「子目录」。
- **保存搜索**　在 Spotlight 里组合类型、标签、日期和内容等条件。把「本周修改过的 PDF」存下来，下次打开就能看到更新后的结果。
- **文件夹视图**　按种类、日期、大小或访达标签分组；支持列表、图标、分栏和画廊四种视图，各自可调图标尺寸，并可为单个文件夹保存视图偏好或继承到子文件夹。

### 整理与编辑

- **自定义右键菜单**　自由排序、分组、新建子菜单，并按需接入第三方访达扩展；常用动作包括复制完整路径 / 文件名 / 终端路径、在分屏或终端中打开、用所选项目新建文件夹、彻底删除与锁定。
- **压缩与解压**　压缩时自动剔除 `.DS_Store`、`__MACOSX` 等 macOS 隐藏文件，兼容 Windows 解压不乱码；双击压缩包直接解压到原路径，小于 50 MB 的压缩包可在右侧预览栏直接浏览子目录并打开内部文件。
- **图片与 PDF**　支持体积压缩（标准、强力或指定目标 MB）、主流格式互转、Word / PDF / 图片按顺序合并、OCR 提取文字、移除隐私元数据、去背景、旋转翻转以及提取指定页面。
- **文件对比与校验**　直接对比两个文本文件或文件夹的差异；批量重命名、哈希校验和边栏 Markdown 编辑一并内置。
- **访达服务**　在访达中选中文件，通过「服务」菜单加入暂存架、批量重命名或压缩归档。

### 传输与校验

- **服务器与云盘**　在窗格里直接浏览 SFTP、FTP、WebDAV 和 S3，或通过云服务向导连接 Google Drive、OneDrive、Dropbox 和 Box。
- **跨窗格拖放**　把本地文件拖进远程目录即可上传。并排打开两个服务器目录，还能直接在两边拖放文件。
- **文件夹同步**　先预览本地文件夹的更新清单，再决定是否执行。只在目标目录中出现的文件会保留。
- **文件校验**　比较原件和副本的哈希值，或粘贴发布者提供的校验值，检查下载的文件是否完整。

## 安装

需要搭载 **Apple 芯片**、运行 **macOS 26 或更高版本**的 Mac。

1. [下载 Findx.dmg](https://github.com/levy-ql/Findx/releases/latest/download/Findx.dmg) 并打开。
2. 将 **Findx** 拖入「应用程序」文件夹，从那里启动。

安装包已内置 7-Zip 和 rclone，无需另装 Homebrew。

> 当前版本采用本地签名，尚未通过 Apple 公证。首次打开时，macOS 可能会显示安全提示。

## 常用快捷键

| 操作 | 快捷键 |
| --- | --- |
| 切换窗格 / 切换标签页 | <kbd>Tab</kbd> / <kbd>⌃Tab</kbd> |
| 新建标签页 / 恢复关闭的标签页或窗格 | <kbd>⌘T</kbd> / <kbd>⇧⌘T</kbd> |
| 输入文件夹路径 | <kbd>⌘L</kbd> |
| 过滤当前目录 / 打开 Spotlight 搜索 | <kbd>⌘F</kbd> / <kbd>⌥⌘F</kbd> |
| 复制 / 移动到另一窗格 | <kbd>⇧⌘C</kbd> / <kbd>⇧⌘M</kbd> |
| 加入暂存架 / 显示或隐藏浮动暂存架 | <kbd>⌘J</kbd> / <kbd>⌃⌘J</kbd> |
| 连接服务器 | <kbd>⌘K</kbd> |

## 常见问题

<details>
<summary>目标文件夹里已经有同名文件，会被覆盖吗？</summary>

在本地复制或移动时，Findx 会保留两个文件。文件夹同步则按修改时间判断是否需要更新，执行前会列出要更新的文件供你确认。

</details>

<details>
<summary>移错或删错了文件，怎么找回来？</summary>

在本次会话中按 <kbd>⌘Z</kbd> 撤销本地文件操作。若原位置后来出现了新的同名文件，撤销时会保留新文件。已经退出应用的话，可以到系统废纸篓找回删除的文件。

</details>

## 反馈

可以先[搜索已有问题](https://github.com/levy-ql/Findx/issues)，也可以[提交新问题](https://github.com/levy-ql/Findx/issues/new)。遇到故障时，请附上 macOS 和 Findx 版本、操作步骤以及实际结果。上传截图前，记得遮住个人路径和服务器地址。

## 致谢

Findx 使用 [rclone](https://rclone.org/) 连接远程存储，使用 [7-Zip](https://www.7-zip.org/) 处理压缩包，并通过 [Swift Markdown](https://github.com/swiftlang/swift-markdown) 解析 Markdown 文档。

特别感谢 [OpenAI Codex](https://openai.com/codex/) 和 [Google Antigravity](https://antigravity.google/) 在开发、调试和测试过程中提供的帮助。

## 许可证

本仓库中的 Findx 源代码采用 [GNU 通用公共许可证第 3 版](LICENSE)（仅限第 3 版，`GPL-3.0-only`）。[第三方组件](docs/THIRD-PARTY-NOTICES.md)沿用各自的许可证。
