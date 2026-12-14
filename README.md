# JohannMD for macOS

[下载最新版安装包](https://github.com/johann15910358798-lab/JohannMD-Releases/releases/latest) · [查看所有版本](https://github.com/johann15910358798-lab/JohannMD-Releases/releases)

JohannMD 可以在同一个窗口里读写 Markdown、查看 JSON 和 HTML 源码，也能打开思维导图。所有导图都在本机解析，无需登录。

## 安装

支持 macOS 13 或更高版本。Apple 芯片和 Intel Mac 共用同一个安装包。

1. 在最新版本的 Assets 中下载以 `.dmg` 结尾的文件。
2. 如已安装旧版，保存正在编辑的文稿，按 ⌘Q 退出 JohannMD。
3. 打开 DMG，将 JohannMD 拖到 Applications 文件夹，再从“应用程序”启动。

当前安装包使用本地签名，未经 Apple 公证。首次打开时，macOS 可能提示无法验证开发者。每个版本附有 `SHA256SUMS.txt`，可在下载目录运行 `shasum -a 256 -c SHA256SUMS.txt` 核对安装包。

## 阅读思维导图

拖入文件或按 ⌘O 打开。右上角可以在导图和大纲间切换。点分支旁的加减号展开或收起，拖动空白处平移，点右下角的“适应窗口”查看全图。多画布文稿可在左上角切换画布，⌘F 查找当前画布的主题和备注。

| 来源 | 文件扩展名 |
| --- | --- |
| XMind 新版和旧版 | `.xmind` |
| MindNode | `.mindnode` |
| MindManager | `.mmap`、`.xmmap` |
| FreeMind、Freeplane | `.mm` |
| ProcessOn 思维导图 | `.pos` |
| 百度脑图 | `.km` |
| SimpleMind | `.smmx` |
| OPML 大纲 | `.opml` |

导图为只读视图。JohannMD 按主题层级重新排版，保留可读取的文字和备注，不显示原样式、图片、附件或跨分支连线。暂不支持加密导图、ProcessOn 流程图以及部分旧版 MindNode 文稿。

## 快捷键与权限

普通阅读、编辑和前台双击右 Command 无需辅助功能权限。若希望在其他应用中也能双击右 Command 打开最近文稿，请从 JohannMD 菜单手动开启后台快捷键。

此仓库专用于分发安装包和更新说明。GitHub 自动生成的 Source code 压缩包仅含本仓库的说明文件。

