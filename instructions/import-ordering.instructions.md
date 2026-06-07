---
description: 'import 导入排序规范：副作用→默认导入→具名导入，同组按行长度短→长，type 内联合并放末尾'
applyTo: '**/*.vue, **/*.ts, **/*.tsx'
---

# import 导入排序规范

## 分组排序

所有 import 语句**紧凑排列，不留空行**，按以下分组顺序排列：

| 顺序 | 分组 | 特征 | 示例 |
|------|------|------|------|
| ① | 副作用导入 | 无绑定 | `import 'normalize.css'` |
| ② | 默认导入 | 无 `{}` | `import request from '@/utils/request'` |
| ③ | 具名导入 | 有 `{}` | `import { ref } from 'vue'` |

**不区分** `@/` 项目内导入和第三方库导入，统一按有无 `{}` 分组。

同组内按**整行字符长度**排序：**短→长**。

## type 内联合并

禁止使用独立的 `import type` 语句。将 `type` 关键字内联到对应模块的 `import { }` 中，**type 成员放在最后面**：

```typescript
// ❌ 错误：独立 import type
import type { FormInstance, FormRules } from 'element-plus'
import type { Ref } from 'vue'
import { computed, ref } from 'vue'
import { ElMessage } from 'element-plus'

// ✅ 正确：type 内联合并，放在末尾
import { computed, ref, type Ref } from 'vue'
import { ElMessage, type FormInstance, type FormRules } from 'element-plus'
```

## 完整示例

```typescript
// ❌ 错误
import type { FormInstance, FormRules } from 'element-plus'
import type { Ref } from 'vue'
import type { ThemeMode } from '@/composables/useDarkMode'
import AppLogoIcon from '@/components/icons/AppLogoIcon.vue'
import FeishuLogoIcon from '@/components/icons/FeishuLogoIcon.vue'
import { ElButton, ElForm, ElFormItem, ElInput, ElMessage, ElTooltip } from 'element-plus'
import { computed, inject, onMounted, reactive, ref } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useAuthStore } from '@/stores/auth'
import request from '@/utils/request'

// ✅ 正确
import request from '@/utils/request'
import AppLogoIcon from '@/components/icons/AppLogoIcon.vue'
import FeishuLogoIcon from '@/components/icons/FeishuLogoIcon.vue'
import { useAuthStore } from '@/stores/auth'
import { useRoute, useRouter } from 'vue-router'
import { type ThemeMode } from '@/composables/useDarkMode'
import { computed, inject, onMounted, reactive, ref, type Ref } from 'vue'
import { ElButton, ElForm, ElFormItem, ElInput, ElMessage, ElTooltip, type FormInstance, type FormRules } from 'element-plus'
```
