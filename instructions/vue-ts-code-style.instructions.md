---
description: 'Vue/TS 代码生成规范：组件 PascalCase + 显式导入、模板无多余空行、onClick 前缀、JSDoc 注释、避免 async/await'
applyTo: '**/*.vue, **/*.ts'
---

# Vue/TS 代码生成规范

## 规范一：组件统一用 PascalCase + 显式 import

模板中所有组件（自定义组件和组件库组件）必须用 PascalCase，并在 `<script>` 中显式导入。

> import 排序规则见 `import-ordering.instructions.md`

```html
<!-- ✅ 正确 -->
<ElTooltip :content="tip" placement="bottom">
  <AppLogoIcon :size="28" />
</ElTooltip>

<!-- ❌ 错误：kebab-case -->
<el-tooltip :content="tip">
  <app-logo-icon :size="28" />
</el-tooltip>
```

## 规范二：模板内不允许多余空行

相邻元素/注释之间不允许有空行：

```html
<!-- ❌ 错误 -->
<span class="login-toggle-line" />

<span class="login-toggle-label">...</span>

<!-- ✅ 正确 -->
<span class="login-toggle-line" />
<span class="login-toggle-label">...</span>
```

## 规范三：事件处理函数命名

直接绑定在模板事件上的处理函数，命名必须以对应事件为前缀：

| 模板事件 | 函数前缀 | 示例 |
|---------|---------|------|
| `@click` | `onClick` | `onClickLogin` |
| `@change` | `onChange` | `onChangeStatus` |
| `@submit` | `onSubmit` | `onSubmitForm` |
| `@keyup` | `onKeyup` | `onKeyupEnter` |

```typescript
// ✅ 正确
/** 点击飞书登录按钮 */
function onClickFeishuLogin() { ... }

// ❌ 错误
async function handleFeishuLogin() { ... }
```

## 规范四：函数和变量统一加 JSDoc 注释

所有函数、变量（含 `ref`、`reactive`、`computed`）必须用 `/** */` 风格注释：

```typescript
// ✅ 正确
/** 当前主题模式 */
const mode = inject<Ref<ThemeMode>>('themeMode')!

/** 飞书是否已配置，null 表示加载中 */
const feishuConfigured = ref<boolean | null>(null)

/** 点击主题切换，循环切换 light/dark/system */
function onClickCycleMode() { ... }

// ❌ 错误：无注释或用 // 单行注释
const feishuConfigured = ref<boolean | null>(null)
// 飞书配置状态
const feishuConfigured = ref<boolean | null>(null)
```

## 规范五：避免 async/await，用 .then().catch()

**禁止**在以下场景使用 `async/await`：
- 事件处理函数（`onClick` 等）
- 单个 Promise 调用

**允许**在「封装多个有顺序依赖 Promise」的内部函数中使用 `async/await`，但调用方必须用 `.then().catch()`。

**格式要求**：
- `.then(` / `.catch(` 紧跟在上一个 `)` 后面，不换行
- 不使用 `.finally()`，`loading` 状态分别在 `.then()` 和 `.catch()` 中重置

```typescript
// ✅ 正确
/** 点击登录按钮，校验表单后提交 */
function onClickLogin() {
  formRef.value?.validate((valid) => {
    if (!valid) return
    loading.value = true
    authStore.login(form.name, form.password).then(() => {
      loading.value = false
      router.push((route.query.redirect as string) || '/')
    }).catch((error: any) => {
      loading.value = false
      ElMessage.error(error.response?.data?.message || '登录失败')
    })
  })
}

// ✅ 允许：封装函数内部有顺序依赖时可用 async/await
async function loginWithTokens(accessToken: string, refreshToken: string) {
  await authStore.setTokens(accessToken, refreshToken)
  await authStore.loadUserInfo()
}
// 调用方用 .then().catch()
loginWithTokens(token, refresh).then(() => {
  router.push(redirect || '/')
}).catch(() => {
  ElMessage.error('登录初始化失败')
})

// ❌ 错误：事件处理函数用 async/await
async function onClickLogin() {
  const valid = await formRef.value?.validate()
  ...
}

// ❌ 错误：使用 .finally()
someApi().then(() => {
  loading.value = false
}).catch(() => {
  loading.value = false
}).finally(() => {
  loading.value = false
})
```
