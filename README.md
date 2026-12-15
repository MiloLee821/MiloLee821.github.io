# MiloLee821.github.io

个人主页源码，单文件 HTML，部署在 GitHub Pages。

## 结构

```
.
├── index.html    # 全部内容：结构、样式、交互都在这一个文件里
├── preview.png   # 页面预览图
└── README.md
```

## 技术选择

- **零依赖**：不引任何框架、CDN 或字体服务，只有一个 `index.html`，加载即用
- **单文件**：CSS 写在 `<style>`、JS 写在 `<script>`，改样式不用在多个文件间跳
- **明暗双主题**：CSS 变量统一管理配色，`localStorage` 记住选择，首次访问跟随系统偏好
- **内容可降级**：入场动画只在 JS 正常执行时隐藏元素，脚本失效时页面依然完整可读
- **响应式**：网格用 `auto-fit` + `minmax` 自适应，窄屏自动堆叠
- **无障碍**：`prefers-reduced-motion` 下关闭所有动画，导航按钮带 `aria-label`

## 本地预览

直接双击 `index.html` 用浏览器打开即可，不需要起服务器。

## 修改指引

| 想改什么 | 改哪里 |
| --- | --- |
| 配色 | `<style>` 开头的 `:root` 变量 |
| 姓名、简介 | `<header class="hero">` 里的文案 |
| 技能 | `#skills` 区块的 `.skill-card` |
| 项目 | `#projects` 区块的 `.proj-card`，改标题和链接即可 |
| 邮箱、社交链接 | `mailto:` 与 `href` 属性 |

## 部署

GitHub Pages，分支 `main`、目录 `/ (root)`。推送即自动发布，一分钟左右生效。

## License

MIT