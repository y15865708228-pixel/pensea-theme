# Pensea Theme

> 思海 · 为中文阅读与写作设计的 Obsidian 主题

为 [Pensea 插件](https://github.com/y15865708228-pixel/yang) 设计的配套 Obsidian 主题。也可独立使用。

![Pensea 浅色与深色主题预览](pensea.png)

## 设计理念

Pensea（思海）的名字取自法语 **penser**（思考）和英语 **sea**（海）。

- **阅读**　浅色用柔白纸面衬墨色汉字，侧栏只带一点冷灰，深色用深海蓝灰衬浅灰字。衬线标题和宽松行高保留书页感。
- **导航**　帆船标记项目，罗盘标记领域，锚标记归档。浅色模式下，收件箱用青绿，项目用海蓝，领域用紫色，资源用铜棕。分类下面按缩进分三档，同一色系从目录到笔记逐层变柔。更深的层级沿用第三档，浅色模式下当前笔记的行首有一条强调色标记。
- **提示**　默认链接和主按钮用海青色。琥珀色标出灵感和提醒，暗珊瑚色标出错误。

## 安装

### 手动安装

1. 下载 `theme.css` 和 `manifest.json`
2. 在 Vault 中创建 `.obsidian/themes/Pensea/` 目录
3. 将两个文件放入该目录
4. Obsidian → 设置 → 外观 → 主题 → 选择 **Pensea**

### BRAT 安装

1. 安装 [BRAT](https://github.com/TfTHacker/obsidian42-brat) 插件
2. BRAT 设置 → Add Beta Theme → 输入 `https://github.com/y15865708228-pixel/pensea-theme`
3. 启用主题

## 特性

- 浅色/深色双模式
- 衬线体标题（Noto Serif SC / Georgia）
- 中文文件树默认优先使用适合界面的黑体，文件夹和文件名保持同样大小。可在「设置 → 外观 → 界面字体」指定自己的字体。
- 在「设置 → 外观 → 强调色」选色后，笔记链接和主按钮随之变色，并分别调整明暗以便阅读。
- 柔和 Callout 样式
- 药丸形标签
- 精致的双链/外链样式
- 全局与局部图谱随浅深色模式切换。普通笔记用蓝灰色，当前笔记用海蓝色，标签用琥珀色，附件用灰紫色，尚未创建的笔记用中性灰色。
- 手机阅读时可以横向滑动宽表。代码块遵循换行设置，嵌套提示框的长标题会折行。
- 与 Pensea 插件完美配合

## 推荐字体

为获得最佳体验，建议安装：

- **笔记标题**：[Noto Serif SC](https://fonts.google.com/noto/specimen/Noto+Serif+SC)（免费）。正文默认使用系统字体，在 Obsidian 外观设置中指定正文字体可以覆盖笔记字体。
- **代码**：[JetBrains Mono](https://www.jetbrains.com/lp/mono/)（免费）

不安装也能用，会回退到系统字体。

## License

MIT
