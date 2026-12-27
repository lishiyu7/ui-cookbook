# ui-cookbook

> 个人 UI 速查手册 —— 一个 [Claude Code Skill](https://docs.anthropic.com/claude-code/skills)，收集前端/界面开发与 UI/UX 设计原则的实用 tips，随用随加。

## 这是什么

`ui-cookbook` 是长期维护的个人 UI 速查手册，以 Claude Code Skill 形式组织。它**框架无关为主**，示例默认用原生 CSS/JS/HTML，覆盖两个方向：

- **前端 / 界面开发**：CSS / JS / HTML、动效、交互状态等；
- **UI / UX 设计原则**：排版、配色、间距、交互规范等。

## 特性

- 框架无关，通用方法论优先；
- 按主题分文件存放，随用随追加；
- 三个主要调用场景：**写/改 UI**、**给 AI 提 UI 需求**、**评审/优化已有 UI**。

## 安装

把本仓库放到 Claude Code 的用户级 skills 目录：

```bash
git clone https://github.com/lishiyu7/ui-cookbook.git ~/.claude/skills/ui-cookbook
```

或手动复制 / 软链：

```bash
# 复制
cp -r . ~/.claude/skills/ui-cookbook
# 或软链（Windows 用 mklink /D）
ln -s "$PWD" ~/.claude/skills/ui-cookbook
```

安装后重启 Claude Code 或开新会话即可。

## 使用

在 Claude Code 中直接说，例如：

- 「用 /ui-cookbook 帮我把这个表单的交互状态补全」
- 「参考 tips/components.md 给这个下拉选组件选对类型，并指定参考图看哪部分」
- 「按 tips/verification.md 自查这个页面」

也可以手动打开对应分类文件逐条对照。

## 目录结构

```text
ui-cookbook/
├── SKILL.md                   # 用法 + 分类索引 + 追加流程
├── tips/                      # 按主题分类的 tip 文件
│   ├── principles.md          # 产品原则（布局自己说话、设计呼应产品、AI 协作与复盘）
│   ├── components.md          # 组件用法（7 种「往下展开」组件 + 给 AI 提需求四要素 + 可视化选择）
│   ├── glossary.md            # 术语速查（137 个前端术语双语词汇表）
│   ├── layout-spacing.md      # 排版 / 层级 / 间距 / 响应式（布局表达关系、卡片与间距节奏）
│   ├── color.md               # 配色（纯色优先、阴影克制）
│   ├── interaction-states.md  # 交互状态
│   ├── motion.md              # 动效（空间连续性）
│   ├── accessibility.md       # 可访问性
│   ├── typography.md          # 排版 / 字体配对
│   ├── copy.md                # 文案
│   ├── anti-slop.md           # 「AI 味」自检
│   └── verification.md        # 验证自查
└── docs/
    └── requirements/          # 需求与设计文档
```

## 分类索引

| 分类                  | 文件                         | 内容                                                         |
| --------------------- | ---------------------------- | ------------------------------------------------------------ |
| 产品原则              | `tips/principles.md`         | 布局自己说话、设计呼应产品、功能可用只是基本、AI 协作与复盘   |
| 组件用法              | `tips/components.md`         | 「往下展开」7 种组件区分 + 给 AI 提需求四要素 + 可视化选择    |
| 术语速查              | `tips/glossary.md`           | 137 个前端术语（表单/内容/弹窗/导航/区块/布局等）双语词汇表   |
| 排版/层级/间距/响应式 | `tips/layout-spacing.md`     | 布局表达关系、每屏一个重点、卡片与间距节奏、响应式布局       |
| 配色                  | `tips/color.md`              | 色彩系统、语义色、对比度、纯色优先、阴影克制                   |
| 交互状态              | `tips/interaction-states.md` | hover / focus / loading / empty / error / disabled / success、交互原则 |
| 动效                  | `tips/motion.md`             | 进出场空间连续性、origin、克制                               |
| 可访问性              | `tips/accessibility.md`      | 语义化 HTML、标签、焦点、ARIA、减少动效                      |
| 验证自查              | `tips/verification.md`       | 自动化检查顺序 + 浏览器检查 + 降级顺序                       |
| 排版/字体             | `tips/typography.md`         | 2+1 字体配对、禁用默认字体、标题字号、tabular-nums           |
| 文案                  | `tips/copy.md`               | 说人话、写出用户处境、删多余说明、不编造数字、错误三段式     |
| 「AI 味」自检         | `tips/anti-slop.md`          | 两条核心 + 版式 / 文字 / 动效的套版信号清单                   |

## 追加新 tip

两种方式，任选其一：

1. **对话投喂**：告诉 Claude「把这个 tip 加到 `tips/xxx.md`」；
2. **手动编辑**：直接编辑 `tips/` 下的分类文件；

## 许可

本项目采用 [MIT](https://opensource.org/license/mit) 许可，详见 [LICENSE](LICENSE)。
