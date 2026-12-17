# Zettlr Green

A light color theme for VS Code inspired by the green accents of Zettlr's Berlin editor. Dark text sits on an off-white page. A deeper green marks the current indentation level, while gray-green lines separate files, tabs and the terminal.

![Palette comparison showing darker guides in Zettlr Green and lighter guides in Soft](assets/preview.png)

## Choose your contrast

| Theme | Best for | Indent guide | Active guide |
| --- | --- | --- | --- |
| Zettlr Green | Nested code, split editors and terminal work | `#819A8C` | `#126643` |
| Zettlr Green Soft | Writing with quieter margins | `#B4C6BC` | `#39775D` |

Both variants use the same syntax colors. Markdown headings are dark green, links are underlined, and inline code uses a warm brown. Functions are blue, types are teal and control flow is purple.

## Getting started

1. Install **Zettlr Green** in Extensions or use **Extensions: Install from VSIX...** with the release package.
2. Open **Preferences: Color Theme** with `Ctrl+K Ctrl+T` on Windows or Linux, or `Cmd+K Cmd+T` on macOS.
3. Choose **Zettlr Green** or **Zettlr Green Soft**.

If guides are hidden, merge these optional settings into your user settings.

```json
{
  "editor.guides.indentation": true,
  "editor.guides.highlightActiveIndentation": true,
  "workbench.tree.renderIndentGuides": "always"
}
```

## 中文说明

这是一款受 Zettlr 的 Berlin 配色启发的独立浅色主题。默认款加深了缩进线、标签页和分屏边界。Soft 版减淡辅助线，正文和语法配色保持一致。

安装后按 `Ctrl+K` 再按 `Ctrl+T`，输入 `Zettlr Green` 即可预览两款主题。若线条没有变化，请检查个人设置中的 `workbench.colorCustomizations` 是否覆盖了主题颜色。上方可选设置可以恢复隐藏的缩进线和目录树线条。

The extension contributes static theme files only. It does not change fonts, keybindings or user settings. It styles Markdown source in the editor. Rendered preview pages use their own styles.

Independent community project, unaffiliated with [Zettlr](https://www.zettlr.com/). Released under the MIT license.
