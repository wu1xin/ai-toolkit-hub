---
description: 'ElMessageBox.confirm、ElMessageBox.prompt 等弹窗方法的调用规范，确保参数换行、回调统一在 beforeClose 中实现'
applyTo: '**/*.vue, **/*.ts'
---

# ElMessageBox 调用规范

使用 `ElMessageBox.confirm`、`ElMessageBox.prompt`、`ElMessageBox.alert` 等方法时，必须遵循以下规范。

## 1. 参数格式：每个参数必须换行

函数调用的多个参数必须各占一行，不允许写在同一行：

```typescript
// ✅ 正确：每个参数换行
ElMessageBox.confirm(
  '确定要退出登录吗？',
  '退出确认',
  {
    // options...
  },
)

// ❌ 错误：参数写在同一行
ElMessageBox.confirm('确定要退出登录吗？', '退出确认', {
  // options...
})
```

## 2. 回调逻辑：必须在 beforeClose 中实现

所有确认/取消后的业务逻辑**必须**放在 `beforeClose(action, instance, done)` 回调中，**禁止**使用 `.then()` / `.catch()` 链式回调处理业务逻辑。

```typescript
// ✅ 正确：使用 beforeClose 处理业务逻辑
ElMessageBox.confirm(
  '确定要删除吗？',
  '删除确认',
  {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning',
    beforeClose(action, instance, done) {
      if (action === 'confirm') {
        // 在这里执行业务逻辑
        doSomething()
      }
      done()
    },
  },
).catch(() => {})

// ❌ 错误：在 .then() 中处理业务逻辑
ElMessageBox.confirm('确定要删除吗？', '删除确认', {
  confirmButtonText: '确定',
  cancelButtonText: '取消',
  type: 'warning',
}).then(() => {
  doSomething()
}).catch(() => {})
```

## 3. 异步操作：使用 confirmButtonLoading 控制加载状态

当 `beforeClose` 中包含异步操作（如 API 请求）时：

- 在异步操作**开始前**设置 `instance.confirmButtonLoading = true`
- 在异步操作**完成后**设置 `instance.confirmButtonLoading = false`
- 在调用 `done()` 关闭弹窗前，检查 `instance.confirmButtonLoading === false`

```typescript
// ✅ 正确：异步操作时设置 loading 状态
ElMessageBox.confirm(
  '确定要删除该记录吗？',
  '删除确认',
  {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning',
    beforeClose(action, instance, done) {
      if (action === 'confirm') {
        instance.confirmButtonLoading = true
        deleteRecord(id).then(() => {
          instance.confirmButtonLoading = false
          done()
        }).catch(() => {
          instance.confirmButtonLoading = false
        })
      }
      else {
        done()
      }
    },
  },
).catch(() => {})
```

**禁止**使用 `async/await` 写法，统一使用 `.then()` / `.catch()` 处理 `beforeClose` 内的异步操作。

## 4. 末尾必须添加 `.catch(() => {})`

用户点击取消或关闭弹窗时，`ElMessageBox` 会 reject Promise。为避免未捕获的 Promise 异常，末尾必须加上 `.catch(() => {})`。

## 5. prompt 方法同样适用

`ElMessageBox.prompt` 同样遵循以上所有规范：

```typescript
// ✅ 正确
ElMessageBox.prompt(
  '请输入新名称',
  '重命名',
  {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    inputPattern: /\S+/,
    inputErrorMessage: '名称不能为空',
    beforeClose(action, instance, done) {
      if (action === 'confirm') {
        instance.confirmButtonLoading = true
        rename(instance.inputValue).then(() => {
          instance.confirmButtonLoading = false
          done()
        }).catch(() => {
          instance.confirmButtonLoading = false
        })
      }
      else {
        done()
      }
    },
  },
).catch(() => {})
```

## 规则总结

| 规则         | 要求                                      |
| ------------ | ----------------------------------------- |
| 参数格式     | 每个参数独占一行                          |
| 业务逻辑位置 | 只在 `beforeClose` 中实现                 |
| 异步操作     | 设置 `instance.confirmButtonLoading` 状态 |
| 弹窗关闭     | 异步完成后才调用 `done()`                 |
| Promise 异常 | 末尾必须 `.catch(() => {})`               |
