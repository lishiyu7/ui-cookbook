# 可访问性

## 优先原生元素

能点就用 `<button>`，能选就用 `<select>`，能输就用 `<input>`。用 `<div onclick>` 硬造按钮，会丢掉键盘可操作、焦点、屏幕阅读器语义，得不偿失。

```html
<!-- 好 -->
<button type="button">保存</button>
<!-- 差：点不动、Tab 不到、读屏不认 -->
<div class="btn" onclick="save()">保存</div>
```

## 表单要有关联

- 每个输入控件配 `<label for="...">`；只靠 placeholder 当标签，输入后标签就消失了。
- 错误信息要能被读屏关联到对应控件（`aria-describedby`）。

## 键盘与焦点

- 全程只用键盘 Tab / Enter / 方向键能走完主流程。
- 对话框打开后焦点移进去、关闭后焦点回到触发它的元素。
- 焦点环要一直可见（别 `outline: none` 又不给替代方案）。

## 动效与缩放

- 尊重 `prefers-reduced-motion`，晕动症用户能关掉过渡动画。
- 页面在 200% 缩放、大字下别崩。
- 装饰图给空 `alt=""`，信息图写清楚 `alt` 内容。
