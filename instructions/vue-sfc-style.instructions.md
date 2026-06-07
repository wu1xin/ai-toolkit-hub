---
description: 'Vue SFC 文件风格规范：1. 块顺序为 template → script → style；2. SVG d 属性值超过 100 字符或含多个路径指令时必须换行'
applyTo: '**/*.vue'
---

# Vue SFC 文件风格规范

## 规范一：块顺序

所有 `.vue` 文件块顺序必须为：`<template>` → `<script>` → `<style>`，缺失的块直接省略。

```vue
<!-- ✅ 正确 -->
<template>
  <div>...</div>
</template>

<script setup lang="ts">
const msg = 'hello'
</script>

<!-- ❌ 错误：script 在 template 前面 -->
<script setup lang="ts">
const msg = 'hello'
</script>

<template>
  <div>...</div>
</template>
```

## 规范二：SVG `d` 属性值换行

**触发条件**（满足任意一点）：
1. `d` 属性值超过 **100 字符**
2. 包含**多个大写路径指令**（`M`、`L`、`C`、`Q`、`A`、`Z` 等）

**换行格式**：
- `d="` 后换行，内容缩进 8 空格
- 按大写指令分组换行
- 结尾 `"` 独占一行与 `d=` 对齐

```html
<!-- ❌ 错误：超长 d 值写在一行 -->
<path
  d="M9.097 21.299a13.258 13.258 0 0 0 11.82-7.247 5.576 5.576 0 0 1-.731 1.076..."
  fill="#3370FF"
/>

<!-- ✅ 正确 -->
<path
  d="
    M9.097 21.299a13.258 13.258 0 0 0 11.82-7.247 5.576 5.576 0 0 1-.731 1.076
    5.315 5.315 0 0 1-.745.7 5.117 5.117 0 0 1-.615.404
  "
  fill="#3370FF"
/>

<!-- 不触发：短路径保持单行 -->
<path d="M12 14h16M12 20h12" stroke="white" />
```
