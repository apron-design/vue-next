---
title: Calendar 日历
group: 数据展示
order: 1
---

# Calendar 日历

日历支持只读展示、单日选择、日期范围选择、可用日期白名单及禁用日期说明。

## 基础用法

:::demo
```vue
<template>
  <ad-calendar :month="new Date(2024, 1, 1)" selection-mode="single" show-today />
</template>

<script setup lang="ts">
import { Calendar } from '@apron-design/vue-next'
</script>
```
:::

## 选择日期

通过 `selection-mode` 设置 `single` 或 `range`。选择结果通过 `@change` 返回；使用 `value` 可控制选中值。

```vue
<ad-calendar
  selection-mode="range"
  :disabled-dates="[{ start: new Date(2024, 1, 12), end: new Date(2024, 1, 14), reason: '已约满' }]"
  @change="onChange"
/>
```

## API

| 属性 | 说明 | 类型 | 默认值 |
| --- | --- | --- | --- |
| month | 当前显示月份；可受控 | `Date` | 当前月份 |
| selection-mode | `none` 只读、`single` 单选、`range` 区间 | `'none' \| 'single' \| 'range'` | `none` |
| value | 受控选择值：`Date`、`{ start, end }` 或 `null` | `CalendarValue` | - |
| default-value | 非受控初始值 | `CalendarValue` | `null` |
| available-dates | 可选日期或日期范围白名单 | `CalendarDateConstraint[]` | - |
| disabled-dates | 禁用日期/范围，可提供 `reason` 与 `active` | `CalendarDateConstraint[]` | `[]` |
| show-today | 标记今天 | `boolean` | `false` |
| full-width | 撑满父容器宽度 | `boolean` | `false` |
| class | 自定义类名 | `string` | - |

| 事件 | 说明 | 参数 |
| --- | --- | --- |
| change | 选择值变化 | `CalendarValue` |
| month-change | 显示月份变化 | `Date` |
