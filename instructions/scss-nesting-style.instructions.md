---
description: 'SCSS 嵌套空行规范：选择器内部嵌套块之间不留空行，顶层选择器之间保留一行空行'
applyTo: '**/*.vue, **/*.scss'
---

# SCSS 嵌套空行规范

## 规则一：选择器内部不留空行

一个选择器 `{}` 内部，所有内容紧凑排列——属性与嵌套块之间、嵌套块与嵌套块之间，均不留空行。适用于：

- `&` 伪类 / 修饰类（`&:hover`、`&.is-active`）
- `@include` mixin 调用
- `@media` 媒体查询
- 子选择器嵌套（`.child`、`:deep()`）
- 行注释 `//`

```scss
// ✅ 正确：内部紧凑
.parent {
  width: 100%;
  transition: background 0.2s;
  &:hover {
    background: red;
  }
  &.is-active {
    opacity: 1;
  }
  .child {
    font-size: 14px;
  }
  @include dark {
    background: #333;
  }
}

// ❌ 错误：嵌套块之间有空行
.parent {
  width: 100%;
  transition: background 0.2s;

  &:hover {
    background: red;
  }

  &.is-active {
    opacity: 1;
  }

  .child {
    font-size: 14px;
  }

  @include dark {
    background: #333;
  }
}
```

## 规则二：顶层选择器之间保留一行空行

同级的顶层选择器之间保留**一行空行**：

```scss
// ✅ 正确
.login-card {
  width: 100%;
  @include dark {
    background: #333;
  }
}

.login-card-body {
  padding: 2rem;
}

// ❌ 错误：顶层之间无空行
.login-card {
  width: 100%;
}
.login-card-body {
  padding: 2rem;
}
```
