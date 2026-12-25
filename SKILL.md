---
name: ui-cookbook
description: 个人 UI 速查手册——前端/界面开发（CSS/JS/HTML）与 UI/UX 设计原则（排版/配色/间距/交互规范）的 tips 集合。写/改 UI、给 AI 提 UI 需求、评审/优化已有 UI 时调用。
---

# ui-cookbook

个人 UI 速查手册。框架无关为主，示例默认用原生 CSS/JS/HTML。

## 什么时候用

- **写/改 UI**：动手前先查对应分类，别凭感觉写。
- **给 AI 提 UI 需求**：参考 `tips/components.md` 的「给 AI 提需求三要素」，把需求说清楚。
- **评审/优化已有 UI**：按分类逐条对照，挑出可改进点；先用 `tips/anti-slop.md` 扫一遍「AI 味」套版信号。

## 分类索引

| 分类                  | 文件                         | 内容                                                         |
| --------------------- | ---------------------------- | ------------------------------------------------------------ |
| 产品原则              | `tips/principles.md`         | 功能可用只是基本、真实交互 Demo、统一设计语言、人主导判断    |
| 组件用法              | `tips/components.md`         | 「往下展开」7 种组件区分 + 给 AI 提需求三要素                |
| 术语速查              | `tips/glossary.md`           | 137 个前端术语（表单/内容/弹窗/导航/区块/布局等）双语词汇表   |
| 排版/层级/间距/响应式 | `tips/layout-spacing.md`     | 视觉方向、层级、间距节奏、响应式布局                         |
| 配色                  | `tips/color.md`              | 色彩系统、语义色、对比度、不只靠颜色                         |
| 交互状态              | `tips/interaction-states.md` | hover / focus / loading / empty / error / disabled / success、交互原则 |
| 动效                  | `tips/motion.md`             | 进出场空间连续性、origin、克制                               |
| 可访问性              | `tips/accessibility.md`      | 语义化 HTML、标签、焦点、ARIA、减少动效                      |
| 验证自查              | `tips/verification.md`       | 自动化检查顺序 + 浏览器检查 + 降级顺序                       |
| 排版/字体             | `tips/typography.md`         | 2+1 字体配对、禁用默认字体、标题字号、tabular-nums           |
| 文案                  | `tips/copy.md`               | 说人话、不编造数据、按钮动词、错误三段式、空状态三件套       |
| 「AI 味」自检         | `tips/anti-slop.md`          | 版式 / 文字 / 动效的套版信号清单                             |

## 追加新 tip

两种方式，任选其一：

1. **对话投喂**：直接告诉 Claude「把这个 tip 加到 `tips/xxx.md`」，AI 会写进对应分类文件。
2. **手动编辑**：直接编辑 `tips/` 下的分类文件，往对应分类里追加。
