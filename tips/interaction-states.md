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
