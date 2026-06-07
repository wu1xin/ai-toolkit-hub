---
description: 'HTML/模板标签 attribute 展开规范：标签有 2 个及以上 attribute 时必须展开，每个 attribute 单独占一行，闭合符号独占最后一行'
applyTo: '**/*.vue, **/*.html,**/*.tsx'
---

# HTML/模板标签 Attribute 展开规范

## 触发条件

标签有 **2 个及以上 attribute** 时，**必须**展开。
只有 **1 个 attribute** 时，保持单行。

## 展开格式

- 标签名与 `<` 在同一行
- 每个 attribute 缩进 2 空格，各占一行
- 自闭合标签：`/>` 独占最后一行，与标签名对齐
- 非自闭合标签：`>` 独占最后一行，与标签名对齐

```html
<!-- ✅ 正确：自闭合标签 -->
<rect width="40" height="40" rx="10" fill="white" fill-opacity="0.2" />

<!-- ✅ 正确：非自闭合标签 -->
<svg :width="size" :height="size" viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg">...</svg>

<!-- ❌ 错误：多个 attribute 未展开 -->
<svg :width="size" :height="size" viewBox="0 0 40 40" fill="none" xmlns="http://www.w3.org/2000/svg">
  <rect width="40" height="40" rx="10" fill="white" fill-opacity="0.2" />
</svg>

<!-- ✅ 不触发：只有 1 个 attribute，保持单行 -->
<rect width="40" />
<div class="container">...</div>

```

## 嵌套规则

子标签独立判断是否触发，与父标签无关。
