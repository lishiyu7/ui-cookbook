# 「AI 味」自检

> 生成 / 评审 UI 时对照。以下是最容易被一眼识破的 AI 套版信号，中一条要警惕，同屏中两条基本坐实。

## 版式

- **紫→蓝渐变 hero 背景**、**渐变标题字**（`background-clip: text`）——最强 AI 味。用单一锚色，hero 背景不上渐变。
- **纯黑 `#000` / 纯白 `#fff` 打底**。改为向主色微染的纸色 / 墨色（见 `color.md`）。
- **3 等分 feature 卡片**：图标在上、两行标题、三行正文，等宽三列。打破：列宽错落、混卡高、删一张换留白、图标内联。
- **卡片套卡片**：外层容器里再放卡片，视觉嵌套没有语义理由。只留一层。
- **卡片一侧 4–6px 粗色条**（左缘紫色/绿色）。用全周细线，或标题旁小色块。
- **100vh 居中 hero**：一句话 + 一个 CTA 全屏居中。让 hero 跟着内容走，偏左或偏右。
- **通用导航指纹**：wordmark 左 + 4~5 个链接居中 + CTA 右 + 1px 底边线；**通用页脚指纹**：Product/Company/Resources/Legal 四栏 + 社交图标 + 版权。不是不能用，是「每个站点都这样」= 套版。
- **每个区块都加 `01 · THE TOUR` 式编号**，或编号在左、标题在右的两栏区头。eyebrow 默认关；要用就把编号竖排在标题正上方、同一栏。

## 文字

- **斜体标题**：`Built to <em>think</em>`，或全斜体 display 字体。标题一律正体（`font-style: normal`），强调用字重、强调色或手绘下划线；斜体只留正文段落内的强调。
- **编造指标**："10× faster"、"trusted by 50,000+ teams"、"99.9% uptime"。没真实数据就放 `—` + 灰色块标注「待确认」，或换掉该区块结构。
- **图标库混用 + emoji 当图标**：Material + Heroicons + Lucide 混用，或 `✨🚀⚡` 当 feature 图标。一个项目一个图标库，或纯排版不带图标。
- **占位名 / 套话名**：Jane Doe、Acme、Nexus、Unleash、Seamless、Supercharge。用贴合受众的具体名字。

## 动效

- `transition-all`（每个属性都动，含该瞬时的 focus 环）。
- 全卡片 `hover:scale-105`，无阴影变化、无缓动、无理由。
- 弹跳 / 过冲缓动 `cubic-bezier(0.34, 1.56, ...)` 用在按钮、弹窗、tooltip。
- 每个区块滚动进场都淡入。入场只编排一次，之后内容「就在那里」。

> 对应修正见 `layout-spacing.md`、`interaction-states.md`、`typography.md`。
