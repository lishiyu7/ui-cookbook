# 排版

## 字体配对：2+1 规则

一页最多**三个**字体家族：display + body + 最多一个 outlier（wordmark / hero 数字 / 引言等单一高光）。同家族不同字重算一种；四个家族 = AI 味。

```css
:root {
  --font-display: "Fraunces", Georgia, serif;   /* 标题 */
  --font-body: "Geist", system-ui, sans-serif;  /* 正文 */
  --font-outlier: "Geist Mono", monospace;      /* 只给 wordmark + hero 数字 */
}
```

- outlier 全页 ≤ 2 处，且只承担一种角色（品牌 / 数字 / 引言）。
- 单字体页面只允许在「单字体本身就是设计」时（如全 mono 的终端风）。

## 别默认用这些字体

Inter / Roboto / Open Sans / Lato / Poppins / system-ui 独占——没理由就用，页面就像模板。想换：Fraunces（编辑感衬线）、Geist / Bricolage Grotesque / Cabinet Grotesk（几何无衬线）、JetBrains Mono / Geist Mono（等宽）。

## 标题

- 标题一律正体，别用斜体（见 `anti-slop.md`）。
- 字号跟文案长度挂钩：自写标题就**≤7 词 ≤50 字符**；50–90 字符降一档字号；>90 字符必须删短。
- 紧凑字距：display 用 `letter-spacing: -0.02em ~ -0.04em`；小标签 / 大写用宽松 `0.08em+`。
- 全大写标题的行高 **≥ 1.0**（推荐 1.02–1.08），否则折行时 cap 顶与上一行撞车。

## 数字与正文

- 数据列加 `font-variant-numeric: tabular-nums;`，数字竖向才对得齐。
- 正文行宽 45–75 字符，默认 `max-width: 65ch`。
- 正文最小 **16px**，14px 以下可访问性不合格；行高 1.5–1.65。
- 排版标点：弯引号 `"` `"`、em-dash `—`（U+2014）、省略号 `…`（U+2026）；别 `--`、`...`、直引号。

## 重量

- 标题字重跟正文拉开：正文 400，标题 700 或 200；400 vs 500/600 看着像没调过。
- 别依赖合成加粗——加载需要的真实字重。
