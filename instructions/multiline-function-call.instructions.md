---
description: '多参数函数调用展开规范：当函数有 2 个及以上参数且至少一个参数内部换行时，必须将调用展开；对象/类型块的单行与多行由属性数量决定'
applyTo: '**/*.vue, **/*.ts,**/*.tsx'
---

# 多参数函数调用展开规范

## 触发条件

同时满足以下两点时，**必须**将函数调用展开：

1. 函数调用有 **2 个及以上参数**
2. 其中**至少一个参数**内部有换行（对象字面量 `{...}`、泛型类型块 `<{...}>`、数组 `[...]` 等）

## 展开格式

触发后，必须遵循以下格式：

- 函数名与左括号在同一行
- 每个参数缩进 2 空格，各占独立行
- 末尾参数保留尾随逗号
- 右括号独占最后一行

```typescript
// ✅ 正确
withDefaults(
  defineProps<{
    size?: number | string
    strokeColor?: string
  }>(),
  {
    size: 40,
    strokeColor: 'white',
  },
)

// ❌ 错误：有多行参数却未展开函数调用
withDefaults(defineProps<{
  size?: number | string
  strokeColor?: string
}>(), {
  size: 40,
  strokeColor: 'white',
})
```

## 对象 / 类型块：单行 vs 展开

| 属性数量       | 格式                                       |
| -------------- | ------------------------------------------ |
| **1 个属性**   | 单行 `{ key: value }` 或 `<{ key: type }>` |
| **2 个及以上** | 展开多行                                   |

```typescript
// ✅ 1个属性 → 单行
withDefaults(
  defineProps<{ size?: number }>(),
  { size: 40 },
)

// ✅ 2个属性 → 展开
withDefaults(
  defineProps<{
    size?: number | string
    strokeColor?: string
  }>(),
  {
    size: 40,
    strokeColor: 'white',
  },
)

// ❌ 错误：只有1个属性却展开成多行
withDefaults(
  defineProps<{
    size?: number
  }>(),
  {
    size: 40,
  },
)
```

## 嵌套调用

内层函数调用同样遵守以上规则，不因处于参数位置而豁免。

## 不触发的情况

```typescript
// 不触发——所有参数都是单行
foo('a', 'b', 42)

// 不触发——只有 1 个参数（即使该参数本身多行）
defineProps<{
  size?: number
}>()
```
