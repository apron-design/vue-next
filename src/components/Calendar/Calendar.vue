<template>
  <div :class="rootClasses">
    <div class="apron-calendar__header">
      <button type="button" class="apron-calendar__nav" aria-label="上个月" @click="changeMonth(-1)">
        <svg viewBox="0 0 20 20" aria-hidden="true"><path d="m12.5 4.5-5.5 5.5 5.5 5.5" /></svg>
      </button>
      <div class="apron-calendar__month" aria-live="polite">{{ visibleYear }}年 {{ visibleMonthIndex + 1 }}月</div>
      <button type="button" class="apron-calendar__nav" aria-label="下个月" @click="changeMonth(1)">
        <svg viewBox="0 0 20 20" aria-hidden="true"><path d="m7.5 4.5 5.5 5.5-5.5 5.5" /></svg>
      </button>
    </div>
    <div class="apron-calendar__grid" role="grid" :aria-label="`${visibleYear}年${visibleMonthIndex + 1}月`">
      <div v-for="weekday in weekdays" :key="weekday" class="apron-calendar__weekday" role="columnheader">{{ weekday }}</div>
      <button
        v-for="date in days"
        :key="date.getTime()"
        type="button"
        role="gridcell"
        :data-calendar-date="dateKey(date)"
        :class="dayClasses(date)"
        :disabled="isDisabled(date)"
        :aria-disabled="selectionMode === 'none' || isDisabled(date)"
        :aria-pressed="isSelected(date)"
        :aria-label="dateLabel(date)"
        :title="disabledReason(date)"
        @click="selectDate(date)"
      >
        <span class="apron-calendar__day-label">{{ date.getDate() }}</span>
        <span v-if="disabledRange(date)?.reason" class="apron-calendar__day-reason">{{ disabledRange(date)?.reason }}</span>
      </button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed, ref, watch } from 'vue'

export interface CalendarDateRange {
  start: Date
  end: Date
  reason?: string
  active?: boolean
}
export type CalendarDateConstraint = Date | CalendarDateRange
export interface CalendarValueRange { start: Date; end: Date }
export type CalendarValue = Date | CalendarValueRange | null
export type CalendarSelectionMode = 'none' | 'single' | 'range'
export interface CalendarProps {
  month?: Date
  selectionMode?: CalendarSelectionMode
  value?: CalendarValue
  defaultValue?: CalendarValue
  availableDates?: CalendarDateConstraint[]
  disabledDates?: CalendarDateConstraint[]
  showToday?: boolean
  fullWidth?: boolean
  class?: string
}

const props = withDefaults(defineProps<CalendarProps>(), {
  selectionMode: 'none', defaultValue: null, disabledDates: () => [], showToday: false, fullWidth: false,
})
const emit = defineEmits<{
  change: [value: CalendarValue]
  monthChange: [month: Date]
}>()
const weekdays = ['日', '一', '二', '三', '四', '五', '六']
const startOfDay = (date: Date) => new Date(date.getFullYear(), date.getMonth(), date.getDate())
const startOfMonth = (date: Date) => new Date(date.getFullYear(), date.getMonth(), 1)
const sameDay = (a: Date, b: Date) => startOfDay(a).getTime() === startOfDay(b).getTime()
const internalMonth = ref(startOfMonth(props.month ?? new Date()))
const internalValue = ref<CalendarValue>(props.defaultValue)
const rangeStart = ref<Date | null>(null)
watch(() => props.month, (month) => { if (month) internalMonth.value = startOfMonth(month) })
watch(() => props.defaultValue, (value) => { if (props.value === undefined) internalValue.value = value })

const visibleYear = computed(() => internalMonth.value.getFullYear())
const visibleMonthIndex = computed(() => internalMonth.value.getMonth())
const weekCount = computed(() => Math.ceil((new Date(visibleYear.value, visibleMonthIndex.value, 1).getDay() + new Date(visibleYear.value, visibleMonthIndex.value + 1, 0).getDate()) / 7))
const days = computed(() => {
  const first = new Date(visibleYear.value, visibleMonthIndex.value, 1)
  const gridStart = new Date(first.getFullYear(), first.getMonth(), 1 - first.getDay())
  return Array.from({ length: weekCount.value * 7 }, (_, i) => new Date(gridStart.getFullYear(), gridStart.getMonth(), gridStart.getDate() + i))
})
const selectedValue = computed(() => props.value === undefined ? internalValue.value : props.value)
const rootClasses = computed(() => ['apron-calendar', props.fullWidth && 'apron-calendar--full-width', props.class].filter(Boolean))

function changeMonth(offset: number) {
  const next = new Date(visibleYear.value, visibleMonthIndex.value + offset, 1)
  internalMonth.value = next
  emit('monthChange', next)
}
function rangeOf(rule: CalendarDateConstraint): [Date, Date] {
  return rule instanceof Date ? [startOfDay(rule), startOfDay(rule)] : [startOfDay(rule.start), startOfDay(rule.end)]
}
function within(date: Date, rule: CalendarDateConstraint) {
  const [start, end] = rangeOf(rule)
  return startOfDay(date) >= start && startOfDay(date) <= end
}
function disabledRange(date: Date) { return props.disabledDates.find(rule => within(date, rule)) }
function disabledReason(date: Date) {
  const rule = disabledRange(date)
  if (rule) return rule instanceof Date ? '此日期不可选' : rule.reason || '此日期不可选'
  if (props.availableDates && !props.availableDates.some(item => within(date, item))) return '此日期不在可选范围内'
  return undefined
}
function isDisabled(date: Date) { return Boolean(disabledReason(date)) }
function isRange(value: CalendarValue): value is CalendarValueRange { return Boolean(value && !(value instanceof Date)) }
function isInsideRange(date: Date) {
  const value = selectedValue.value
  if (!isRange(value)) return false
  const day = startOfDay(date).getTime()
  return day > startOfDay(value.start).getTime() && day < startOfDay(value.end).getTime()
}
function isSelected(date: Date) {
  const value = selectedValue.value
  return Boolean(value && (value instanceof Date ? sameDay(value, date) : sameDay(value.start, date) || sameDay(value.end, date) || isInsideRange(date)))
}
function dayClasses(date: Date) {
  const current = date.getMonth() === visibleMonthIndex.value
  const rule = disabledRange(date)
  const selected = isSelected(date)
  const value = selectedValue.value
  const range = isRange(value) && startOfDay(date) >= startOfDay(value.start) && startOfDay(date) <= startOfDay(value.end) && !sameDay(value.start, value.end)
  return [
    'apron-calendar__day', !current && 'apron-calendar__day--outside',
    props.showToday && sameDay(date, new Date()) && 'apron-calendar__day--today',
    selected && 'apron-calendar__day--selected', isInsideRange(date) && 'apron-calendar__day--in-range',
    range && 'apron-calendar__day--range-segment', range && isRange(value) && sameDay(date, value.start) && 'apron-calendar__day--range-start',
    range && isRange(value) && sameDay(date, value.end) && 'apron-calendar__day--range-end',
    isDisabled(date) && 'apron-calendar__day--disabled', rule && 'apron-calendar__day--unavailable',
    rule && !(rule instanceof Date) && rule.active && 'apron-calendar__day--unavailable-active',
    props.selectionMode === 'none' && current && 'apron-calendar__day--display-current',
    props.selectionMode === 'none' && !current && 'apron-calendar__day--display-outside',
  ].filter(Boolean)
}
function dateKey(date: Date) { return `${date.getFullYear()}-${String(date.getMonth() + 1).padStart(2, '0')}-${String(date.getDate()).padStart(2, '0')}` }
function dateLabel(date: Date) { const reason = disabledReason(date); return `${date.getFullYear()}年${date.getMonth() + 1}月${date.getDate()}日${reason ? `，${reason}` : ''}` }
function updateValue(next: CalendarValue) {
  if (props.value === undefined) internalValue.value = next
  emit('change', next)
}
function selectDate(date: Date) {
  if (props.selectionMode === 'none' || isDisabled(date)) return
  if (props.selectionMode === 'single') { updateValue(date); return }
  if (!rangeStart.value) { rangeStart.value = date; updateValue({ start: date, end: date }); return }
  const start = date < rangeStart.value ? date : rangeStart.value
  const end = date < rangeStart.value ? rangeStart.value : date
  for (let day = startOfDay(start); day <= end; day = new Date(day.getFullYear(), day.getMonth(), day.getDate() + 1)) if (isDisabled(day)) return
  updateValue({ start, end })
  rangeStart.value = null
}
</script>

<style lang="less">
:root {
  --apron-calendar-bg: #ffffff;
  --apron-calendar-border: #e4e4e7;
  --apron-calendar-text: #18181b;
}
.dark, [data-prefers-color='dark'] {
  --apron-calendar-bg: #27272a;
  --apron-calendar-border: #3f3f46;
  --apron-calendar-text: #fafafa;
  --apron-calendar-unavailable-active-bg: #172554;
  --apron-calendar-unavailable-active-text: #bfdbfe;
}
.apron-calendar {
  --apron-calendar-unavailable-active-bg: #eff6ff;
  --apron-calendar-unavailable-active-text: #2563eb;
  width: 320px; padding: 16px; border: 1px solid var(--apron-calendar-border, #e4e4e7); border-radius: 8px;
  background: var(--apron-calendar-bg, #fff); color: var(--apron-calendar-text, #18181b); font: 14px/1.5 var(--apron-font-family, sans-serif); box-sizing: border-box;
  *, *::before, *::after { box-sizing: border-box; }
  &--full-width { width: 100%; .apron-calendar__day { width: 100%; } }
  &__header { display: flex; align-items: center; justify-content: space-between; margin-bottom: 12px; }
  &__month { font-weight: 600; }
  &__nav { display: inline-flex; align-items: center; justify-content: center; width: 32px; height: 32px; padding: 0; border: 0; border-radius: 6px; background: transparent; color: #71717a; cursor: pointer; &:hover { background: #f4f4f5; color: #18181b; } svg { width: 18px; height: 18px; fill: none; stroke: currentColor; stroke-width: 1.7; stroke-linecap: round; stroke-linejoin: round; } }
  &__grid { display: grid; grid-template-columns: repeat(7, minmax(0, 1fr)); gap: 2px 0; }
  &__weekday { display: flex; align-items: center; justify-content: center; height: 32px; color: #a1a1aa; font-size: 12px; }
  &__day { display: flex; align-items: center; justify-content: center; justify-self: center; position: relative; width: 36px; min-height: 36px; padding: 0; border: 0; border-radius: 6px; background: transparent; color: inherit; font: inherit; font-size: 13px; cursor: pointer; &:hover:not(:disabled):not(.apron-calendar__day--selected) { background: #f4f4f5; } &--outside, &--display-outside { color: #a1a1aa; opacity: .65; } &--display-current { color: inherit; } &--today:not(.apron-calendar__day--selected) { color: #e11d48; font-weight: 600; } &--selected { background: #18181b; color: #fff; font-weight: 600; } &--range-segment { width: 100%; border-radius: 0; background: #18181b; color: #fff; font-weight: 600; } &--range-start { border-radius: 6px 0 0 6px; } &--range-end { border-radius: 0 6px 6px 0; } &--disabled { color: #d4d4d8; cursor: not-allowed; opacity: .65; } &--unavailable { height: auto; min-height: 36px; flex-direction: column; gap: 1px; padding: 3px 1px; background: #f4f4f5; color: #71717a; opacity: 1; } &--unavailable-active { background: var(--apron-calendar-unavailable-active-bg); color: var(--apron-calendar-unavailable-active-text); } }
  &__day-reason { max-width: 100%; overflow: hidden; font-size: 9px; line-height: 1.1; text-overflow: ellipsis; white-space: nowrap; }
}
</style>
