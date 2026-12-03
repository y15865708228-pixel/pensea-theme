# Pensea · 思海

Pensea 是为中文阅读与写作设计的 Obsidian 主题。浅色用柔白纸面衬墨色文字，深色用蓝灰侧栏与浅色文字。名字取自法语 *penser*（思考）与英语 *sea*（海）。主题可独立使用，也可搭配 Pensea 插件。

![Pensea 1.1.5：左侧为浅色桌面文件树，右侧为深色手机模拟阅读界面](pensea.png)

## 安装

在 Obsidian 的「设置 → 外观 → 主题 → 管理」中搜索 **Pensea**，选择安装并启用。[社区主题页面](https://community.obsidian.md/themes/pensea)

手动安装时，从发行页下载同一版本的 `theme.css` 和 `manifest.json`，放入笔记库的 `.obsidian/themes/Pensea/` 文件夹，再到外观设置中选用 Pensea。[GitHub Releases](https://github.com/y15865708228-pixel/pensea-theme/releases)

如果已经使用 BRAT，可在其设置中选择「Add Beta Theme」并输入主题仓库地址。[Pensea 主题仓库](https://github.com/y15865708228-pixel/pensea-theme)

## 阅读与写作

- 桌面标题默认使用衬线体，手机标题沿用正文字体，让汉字和 `1688`、`V1.1` 这样的数字混排更协调。手机标题使用等高数字字形，具体效果随所选字体而定。
- 文件树优先使用系统中文界面字体。手机文件树默认使用三档字号。以 16 像素的导航字号为例，顶层为 18 像素，第二层为 16 像素，第三层及更深为 15 像素。同层的文件夹与笔记同字号。调整界面字号时，各档随之调整，第二层和深层在小字号下可同为 15 像素。可以在「设置 → 外观」中分别指定界面字体和正文字体。桌面标题可选用思源宋体或 Noto Serif SC，代码可选用 JetBrains Mono。
- 默认链接和主按钮使用海青色，可随外观设置里的强调色变化。提示框用颜色和图标区分用途，包括灵感、目标和人物。标签使用圆角底色。
- 手机上，阅读视图里的宽表可以单独横向滑动，代码块遵循换行设置，嵌套提示框的长标题可以折行。在启用浮动导航的 iPhone 上，打开侧栏、进入设置、返回和关闭设置这几个按钮使用圆底细边框。滑开或收起左侧栏时，目录文字和图标保持清晰，主页面随手势移动。

## 文件导航与图谱

- 在 `0-Inbox`、`1-Projects`、`2-Areas`、`3-Resources` 和 `4-Archive` 等分类下，颜色按三档层级逐渐柔和。项目用帆船、领域用罗盘、归档用锚。浅色模式下，当前笔记有行首标记。
- 文件树根据现有名称和扩展名自动选择图标。例如「会议纪要 - 产品评审」有人物图标，PDF、图片、音视频等附件有各自的图标。普通笔记用纸页，其他附件用回形针。改名或移动后，图标随路径更新。
- 全局和局部关系图都支持浅色与深色，分别为普通笔记、当前笔记、标签、附件和未创建的笔记设置颜色。自定义分组可以使用自己的颜色。

## 许可

Pensea 采用 MIT 许可证。部分内嵌图标源自 Feather（MIT）和 Lucide（ISC），安装用的 `theme.css` 随附相应的版权与许可声明。[主题许可](LICENSE) · [Feather Icons](https://github.com/feathericons/feather) · [Lucide](https://github.com/lucide-icons/lucide)
