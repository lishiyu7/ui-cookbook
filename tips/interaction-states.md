# 交互状态

组件做成「能点」只是开始，把这些状态都想一遍才算做完：

## 必查状态

- **hover**：鼠标悬停（触屏没有 hover，别把关键信息只放 hover 里）。
- **focus**：键盘 Tab 过来时要有可见焦点（`:focus-visible`）。
- **active / 按下**：点下去有反馈。
- **disabled**：禁用态明确（降透明度 + 禁指针），但别让「为什么禁用」无从得知。
- **loading**：请求中给进度或占位，别让界面像卡死。
- **empty**：没数据时给空状态，别留一片白。
- **error**：失败要能看懂原因、能恢复。
- **success**：提交成功给确认。

## 一个按钮的最小实现

```css
.btn { /* 正常态 */ }
.btn:hover { /* 悬停加深 */ }
.btn:active { /* 按下再深一点 */ }
.btn:focus-visible { outline: 2px solid var(--color-primary); outline-offset: 2px; }
.btn[disabled] { opacity: .5; cursor: not-allowed; }
```

## 两条硬规则

1. **加载、空、错误、成功是「必查项」**，别只做正常态就交付。
2. **状态传达不靠颜色一种信号**：色弱用户分不清红绿，要配图标或文字（如错误加 `⚠` 加提示文案）。

## 输入框：不跳变、不闪断

- **边框宽度所有状态恒定 1px**。focus / hover / error / disabled 的边框宽度都别变，变了就是布局跳动，一看就没调过。状态变化走 `background-color` / `outline` / `box-shadow`：
  ```css
  .input { border: 1px solid var(--color-border); outline: 2px solid transparent; outline-offset: 1px; }
  .input:focus-visible { outline-color: var(--color-focus); }
  ```
- **输入框高度 = 相邻按钮高度**（44px 底线）。38px 输入框 + 44px 按钮是最常见的「没调过」。
- helper / 错误文案占位高度恒定：容器 `min-height: 1lh`，错误出现不把页面顶下去。
- disabled 三通道：`opacity` + `cursor: not-allowed` + `aria-disabled` / 原生属性。
- 焦点环即时出现、绝不淡入（键盘用户要立即看到）；`outline: none` 必须给替代。

## 成功与失败：静默优先

- **静默成功**：结果用户看得见的操作不弹 toast（删了一行，行不见了就是反馈）。toast 只给失败和看不见效果的动作（后台任务、出错重试）。
- **可撤销操作乐观更新 + 5–10s Undo toast**，别弹确认框；只有不可逆破坏（删账号、清库）才确认，且让用户输入名字而非点「确定」。
- 加载：spinner 延迟 150ms 才显示 / 至少可见 300ms，避免闪一下；内容形状已知用 skeleton 不用 spinner。

## 交互设计原则

- **复杂度留在底层**：把判断、合并、兜底、重试都做在系统里，用户界面尽可能简单。
- **操作后立即反馈**：点下去、提交后马上有回应（状态变化、结果出现、按钮反馈），别让用户猜有没有生效。
- **二级功能按需展开**：高级设置、低频选项默认收起，用到时再展开，别一次性全摊在界面上。
- **日常克制，关键时刻有仪式感**：高频操作安静、快、少打扰；关键节点（首次成功、重要提交、完成里程碑）才值得给一点仪式感。

## 工具提示

悬停延迟 800–1000ms（防扫过闪出），focus 延迟 0ms（键盘用户是刻意到达，别让人等）。

## 动效纪律

- 只动 `transform` + `opacity`（GPU 合成，不触发布局）；`width` / `height` / `top` / `left` / `margin` / `padding` 别动。
- 缓动只用三个命名 token：`--ease-out`（进入）、`--ease-in`（离开）、`--ease-in-out`（切换）；禁浏览器默认 `ease` 和过冲弹跳。
- 时长分三档：micro 100–150ms、short 200–300ms、long 300–500ms；出场约 75% 的入场。
- 尊重 `prefers-reduced-motion`：空间动效坍缩为 ≤150ms 透明度淡入。
- 入场只编排一次（按 DOM 序号 `--i` 交错，总时长 ≤500ms），之后不再有滚动动画。
- 进出场的空间连续性见 `motion.md`。
