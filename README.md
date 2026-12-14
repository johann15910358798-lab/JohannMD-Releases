# JohannMD for macOS

[下载最新版安装包](https://github.com/johann15910358798-lab/JohannMD-Releases/releases/latest) · [查看所有版本](https://github.com/johann15910358798-lab/JohannMD-Releases/releases)

JohannMD 可以在同一个窗口里读写 Markdown、查看 JSON 和 HTML 源码，也能打开思维导图。所有导图都在本机解析，无需登录。

## 安装

支持 macOS 13 或更高版本。Apple 芯片和 Intel Mac 共用同一个安装包。

1. 在最新版本的 Assets 中下载以 `.dmg` 结尾的文件。
2. 如已安装旧版，保存正在编辑的文稿，按 ⌘Q 退出 JohannMD。
3. 打开 DMG，将 JohannMD 拖到 Applications 文件夹，再从“应用程序”启动。

当前安装包使用本地签名，未经 Apple 公证。首次打开时，macOS 可能提示无法验证开发者。每个版本附有 `SHA256SUMS.txt`，可在下载目录运行 `shasum -a 256 -c SHA256SUMS.txt` 核对安装包。

## 自动更新

从 1.17.0 起，JohannMD 默认在启动时及运行期间每 6 小时检查一次 [GitHub 最新正式版](https://github.com/johann15910358798-lab/JohannMD-Releases/releases/latest)。新版本会在后台下载。看到菜单栏图标旁的小点或程序坞上的“新”字时，打开 JohannMD 菜单，选择“安装 JohannMD …”后点“重启并安装”。有未保存的文稿时，可以先保存或取消安装。

也可以从 JohannMD 菜单手动“检查更新…”或取消勾选“自动检查并下载更新”。1.16.x 及更早版本需要手动安装一次带更新功能的版本。

## 阅读思维导图

拖入文件或按 ⌘O 打开。在右上角切换导图与大纲，左上角切换画布。导图会按可用空间自动选择展开层级，并参考 XMind 中的左右分支信息。可以从布局菜单改成双向、向左或向右。

- 点数字展开下一层，鼠标移到已展开的分支旁可以收起。用“层级”选择全图展开深度。
- 单击主题看完整文字和备注。双击带子主题的分支单独阅读，按 Esc 返回。
- 拖动空白处平移，双指捏合或用 ⌘+ 和 ⌘− 缩放。右下角可以适应窗口或回到中心主题。
- ⌘F 同时搜索主题和备注。结果包括收起的分支，按回车定位下一处。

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

