<script setup>
/**
 * AppTimeFilter — GSFleet Design System
 * Date / date-time / time range picker panel.
 *
 * Calendar grid uses Reka UI's RangeCalendarRoot primitives (the same
 * primitives shadcn-vue calendar uses internally), giving proper keyboard
 * navigation, ARIA grid roles, and built-in range-selection state.
 * Quick selections, date/time inputs, and footer buttons are custom.
 *
 * @prop {Object}  modelValue         - { from: Date|null, to: Date|null } (v-model)
 * @prop {string}  mode               - 'date' | 'datetime' | 'time'
 * @prop {boolean} showQuickSelections
 * @prop {Array}   quickSelections    - string[] or { label, value }[]
 *
 * Emits: update:modelValue · cancel
 */
import { ref, computed } from 'vue'
import { CalendarDate, today, getLocalTimeZone } from '@internationalized/date'
import {
  RangeCalendarRoot,
  RangeCalendarCell,
  RangeCalendarCellTrigger,
  RangeCalendarGrid,
  RangeCalendarGridBody,
  RangeCalendarGridHead,
  RangeCalendarGridRow,
  RangeCalendarHeadCell,
  RangeCalendarHeader,
  RangeCalendarHeading,
  RangeCalendarNext,
  RangeCalendarPrev,
} from 'reka-ui'
import AppButton from './AppButton.vue'
import AppInput  from './AppInput.vue'

const props = defineProps({
  modelValue:         { type: Object,  default: () => ({ from: null, to: null }) },
  mode:               { type: String,  default: 'date', validator: v => ['date','datetime','time'].includes(v) },
  showQuickSelections:{ type: Boolean, default: true },
  quickSelections:    { type: Array,   default: () => ['today','this-week','this-month'] },
})

const emit = defineEmits(['update:modelValue', 'cancel'])

// ── Quick presets ──────────────────────────────────────────────────
const QUICK_LABELS = {
  'today':       'Today',
  'this-week':   'This week',
  'this-month':  'This month',
  'last-2-days': 'Last 2 days',
}

const normalizedQuick = computed(() =>
  props.quickSelections.map(q =>
    typeof q === 'string' ? { label: QUICK_LABELS[q] ?? q, value: q } : q
  )
)

// ── Pending state (plain JS Date objects) ──────────────────────────
const pendingFrom = ref(props.modelValue?.from ? new Date(props.modelValue.from) : null)
const pendingTo   = ref(props.modelValue?.to   ? new Date(props.modelValue.to)   : null)
const fromTime    = ref('00:00')
const toTime      = ref('24:00')
const activeQuick = ref(null)

// ── Calendar date bridge (JS Date ↔ Reka CalendarDate) ────────────
function toCalDate(date) {
  if (!date) return undefined
  return new CalendarDate(date.getFullYear(), date.getMonth() + 1, date.getDate())
}
function fromCalDate(cv) {
  if (!cv) return null
  return new Date(cv.year, cv.month - 1, cv.day)
}

// Which month the calendar shows — updated by Prev/Next and quick presets
const viewPlaceholder = ref(toCalDate(pendingFrom.value) ?? today(getLocalTimeZone()))

// Reka's v-model: { start: CalendarDate|undefined, end: CalendarDate|undefined }
const rekaRange = computed({
  get: () => ({ start: toCalDate(pendingFrom.value), end: toCalDate(pendingTo.value) }),
  set: (val) => {
    activeQuick.value = null
    pendingFrom.value = fromCalDate(val?.start)
    pendingTo.value   = fromCalDate(val?.end)
  },
})

// ── ISO week number from a Reka CalendarDate ───────────────────────
function weekNr(date) {
  const d = new Date(Date.UTC(date.year, date.month - 1, date.day))
  const day = d.getUTCDay() || 7
  d.setUTCDate(d.getUTCDate() + 4 - day)
  const yearStart = new Date(Date.UTC(d.getUTCFullYear(), 0, 1))
  return Math.ceil((((d - yearStart) / 86400000) + 1) / 7)
}

// ── Quick selection handler ────────────────────────────────────────
function applyQuick(value) {
  activeQuick.value = value
  const d = new Date(); d.setHours(0, 0, 0, 0)

  if (value === 'today') {
    pendingFrom.value = new Date(d)
    pendingTo.value   = new Date(d)
  } else if (value === 'this-week') {
    const dow = d.getDay() === 0 ? 6 : d.getDay() - 1
    const mon = new Date(d); mon.setDate(d.getDate() - dow)
    const sun = new Date(mon); sun.setDate(mon.getDate() + 6)
    pendingFrom.value = mon
    pendingTo.value   = sun
  } else if (value === 'this-month') {
    pendingFrom.value = new Date(d.getFullYear(), d.getMonth(), 1)
    pendingTo.value   = new Date(d.getFullYear(), d.getMonth() + 1, 0)
  } else if (value === 'last-2-days') {
    const ago = new Date(d); ago.setDate(d.getDate() - 2)
    pendingFrom.value = ago
    pendingTo.value   = new Date(d)
  }

  // Jump calendar view to the from-date month
  if (pendingFrom.value) viewPlaceholder.value = toCalDate(pendingFrom.value)
}

// ── Date text inputs (ISO string ↔ Date) ──────────────────────────
function toISODate(date) {
  if (!date) return ''
  const y = date.getFullYear()
  const m = String(date.getMonth() + 1).padStart(2, '0')
  const d = String(date.getDate()).padStart(2, '0')
  return `${y}-${m}-${d}`
}

const fromDateModel = computed({
  get: () => toISODate(pendingFrom.value),
  set: v => { pendingFrom.value = v ? new Date(v + 'T00:00:00') : null },
})
const toDateModel = computed({
  get: () => toISODate(pendingTo.value),
  set: v => { pendingTo.value = v ? new Date(v + 'T00:00:00') : null },
})

function apply()  { emit('update:modelValue', { from: pendingFrom.value, to: pendingTo.value }) }
function cancel() { emit('cancel') }
</script>

<template>
  <div :class="['tf', mode === 'datetime' && 'tf--datetime']">

    <!-- ── Quick presets ──────────────────────────── -->
    <div v-if="showQuickSelections" class="tf__quick">
      <button
        v-for="q in normalizedQuick"
        :key="q.value"
        :class="['tf__chip', activeQuick === q.value && 'tf__chip--active']"
        @click="applyQuick(q.value)"
      >{{ q.label }}</button>
    </div>

    <!-- ── Date inputs (date mode) ───────────────── -->
    <div v-if="mode === 'date'" class="tf__inputs">
      <AppInput label="From" type="date" size="sm" v-model="fromDateModel" style="flex:1" />
      <AppInput label="To"   type="date" size="sm" v-model="toDateModel"   style="flex:1" />
    </div>

    <!-- ── Date + time band ───────────────────────── -->
    <div v-if="mode === 'datetime'" class="tf__band">
      <div class="tf__inputs tf__inputs--band-date">
        <AppInput label="From" type="date" size="sm" v-model="fromDateModel" style="flex:1" />
        <AppInput label="To"   type="date" size="sm" v-model="toDateModel"   style="flex:1" />
      </div>
      <div class="tf__inputs tf__inputs--band-time">
        <AppInput label="" type="time" size="sm" v-model="fromTime" style="flex:1" />
        <AppInput label="" type="time" size="sm" v-model="toTime"   style="flex:1" />
      </div>
    </div>

    <!-- ── Calendar (Reka UI RangeCalendar) ──────── -->
    <div class="tf__cals">
      <RangeCalendarRoot
        v-model="rekaRange"
        :placeholder="viewPlaceholder"
        locale="en-GB"
        weekday-format="narrow"
        class="tf__rcal"
        @update:placeholder="viewPlaceholder = $event"
        v-slot="{ weekDays, grid }"
      >
        <!-- Month navigation header -->
        <RangeCalendarHeader class="tf__cal-nav-row">
          <RangeCalendarHeading class="tf__month-label" />
          <div class="tf__arrows">
            <RangeCalendarPrev class="tf__arrow" aria-label="Previous month">
              <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
                <path d="M10 12L6 8l4-4" stroke="currentColor" stroke-width="1.25" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </RangeCalendarPrev>
            <RangeCalendarNext class="tf__arrow" aria-label="Next month">
              <svg width="16" height="16" viewBox="0 0 16 16" fill="none">
                <path d="M6 12l4-4-4-4" stroke="currentColor" stroke-width="1.25" stroke-linecap="round" stroke-linejoin="round"/>
              </svg>
            </RangeCalendarNext>
          </div>
        </RangeCalendarHeader>

        <!-- One table per month (always 1 for us) -->
        <div
          v-for="month in grid"
          :key="month.value.toString()"
        >
          <RangeCalendarGrid class="tf__cal-grid">
            <!-- Weekday header row: week-nr placeholder + M T W T F S S -->
            <RangeCalendarGridHead>
              <RangeCalendarGridRow>
                <th class="tf__wk-hdr" role="presentation" />
                <RangeCalendarHeadCell
                  v-for="day in weekDays"
                  :key="day"
                  class="tf__dh"
                >{{ day }}</RangeCalendarHeadCell>
              </RangeCalendarGridRow>
            </RangeCalendarGridHead>

            <!-- Data rows: ISO week number + 7 day cells -->
            <RangeCalendarGridBody>
              <RangeCalendarGridRow
                v-for="(week, i) in month.rows"
                :key="week[0].toString()"
              >
                <td class="tf__wk" role="presentation">{{ weekNr(week[0]) }}</td>
                <RangeCalendarCell
                  v-for="date in week"
                  :key="date.toString()"
                  :date="date"
                  class="tf__cell"
                >
                  <RangeCalendarCellTrigger
                    :day="date"
                    :month="month.value"
                    class="tf__day"
                  >
                    <span class="tf__day-bg" />
                    <span class="tf__day-num">{{ date.day }}</span>
                  </RangeCalendarCellTrigger>
                </RangeCalendarCell>
              </RangeCalendarGridRow>
            </RangeCalendarGridBody>
          </RangeCalendarGrid>
        </div>
      </RangeCalendarRoot>
    </div>

    <!-- ── Time-only inputs ───────────────────────── -->
    <div v-if="mode === 'time'" class="tf__inputs tf__inputs--time">
      <AppInput label="From" type="time" size="sm" v-model="fromTime" style="flex:1" />
      <AppInput label="To"   type="time" size="sm" v-model="toTime"   style="flex:1" />
    </div>

    <!-- ── Footer ─────────────────────────────────── -->
    <div class="tf__footer">
      <AppButton variant="secondary" size="md" style="width:108px" @click="cancel">Cancel</AppButton>
      <AppButton variant="primary"   size="md" style="flex:1"      @click="apply">Apply changes</AppButton>
    </div>

  </div>
</template>

<style scoped>
/* ── Panel ──────────────────────────────────────── */
.tf {
  display: inline-flex;
  flex-direction: column;
  gap: 8px;
  width: 336px;
  background: var(--grey-00);
  border-radius: 4px;
  box-shadow: 4px 4px 8px rgba(0, 0, 0, 0.25);
  font-family: 'Inter', sans-serif;
  overflow: hidden;
}
.tf--datetime { gap: 0; }

/* ── Quick presets ──────────────────────────────── */
.tf__quick {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  padding: 16px;
}
.tf__chip {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 36px;
  padding: 4px 16px;
  border-radius: 50px;
  box-shadow: inset 0 0 0 1px var(--grey-30);
  background: var(--grey-00);
  color: var(--grey-90);
  font-family: 'Inter', sans-serif;
  font-size: 14px;
  font-weight: 500;
  cursor: pointer;
  white-space: nowrap;
  border: none;
  transition: background 100ms, color 100ms, box-shadow 100ms;
}
.tf__chip:hover         { background: var(--grey-05); }
.tf__chip--active       { background: var(--indigo-100); color: var(--grey-00); box-shadow: none; }
.tf__chip--active:hover { background: var(--indigo-100); color: var(--grey-00); }

/* ── Date / time inputs ─────────────────────────── */
.tf__inputs {
  display: flex;
  gap: 8px;
  padding: 8px;
  background: var(--grey-05);
}
.tf__band                { background: var(--grey-05); display: flex; flex-direction: column; }
.tf__inputs--band-date   { padding: 8px 8px 0; }
.tf__inputs--band-time   { padding: 4px 8px 8px; }

/* ── Calendar container ─────────────────────────── */
.tf__cals { padding: 0 8px; }

/* RangeCalendarRoot element — just a layout wrapper */
.tf__rcal { display: block; outline: none; }

/* ── Month navigation header ────────────────────── */
.tf__cal-nav-row {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0 4px;
  height: 40px;
}
.tf__month-label {
  font-size: 14px;
  font-weight: 600;
  color: var(--grey-90);
  font-family: 'Inter', sans-serif;
  padding: 8px 12px;
}
.tf__arrows { display: flex; align-items: center; }
.tf__arrow {
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  background: none;
  border: none;
  cursor: pointer;
  border-radius: 4px;
  color: var(--grey-60);
  transition: background 80ms, color 80ms;
}
.tf__arrow:hover { background: var(--grey-05); color: var(--grey-90); }
.tf__arrow[data-disabled] { opacity: 0.3; cursor: not-allowed; }

/* ── Calendar grid table ────────────────────────── */
.tf__cal-grid {
  border-collapse: collapse;
  table-layout: fixed;
  width: 320px; /* 8 × 40px */
}

/* Column headers and week-nr header */
.tf__wk-hdr, .tf__wk { width: 40px; height: 40px; }
.tf__dh, .tf__cell   { width: 40px; padding: 0; }

.tf__wk-hdr { }
.tf__wk {
  text-align: center;
  font-size: 14px;
  font-weight: 400;
  color: var(--grey-40);
  font-family: 'Inter', sans-serif;
}
.tf__dh {
  height: 40px;
  text-align: center;
  font-size: 14px;
  font-weight: 400;
  color: var(--grey-90);
  font-family: 'Inter', sans-serif;
}

/* ── Day cell trigger ───────────────────────────── */
.tf__cell { position: relative; }

.tf__day {
  position: relative;
  display: flex;
  align-items: center;
  justify-content: center;
  width: 40px;
  height: 40px;
  padding: 0;
  border: none;
  background: none;
  cursor: pointer;
  outline: none;
  font-family: inherit;
}
.tf__day[data-disabled]    { pointer-events: none; cursor: default; }
.tf__day[data-outside-view]{ visibility: hidden;   pointer-events: none; }

/* Background layer: range fill (half/full tint behind the circle) */
.tf__day-bg {
  position: absolute;
  inset: 0;
  pointer-events: none;
  transition: background 80ms;
}

/* Number label: the visible circle */
.tf__day-num {
  position: relative;
  z-index: 1;
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 14px;
  font-weight: 400;
  color: var(--grey-90);
  border-radius: 50%;
  font-family: 'Inter', sans-serif;
  transition: background 80ms, color 80ms, box-shadow 80ms;
}

/* Hover on plain (unselected, non-disabled) days */
.tf__day:not([data-disabled]):not([data-outside-view]):not([data-selected]):hover .tf__day-num,
.tf__day[data-focused]:not([data-selected]) .tf__day-num {
  background: var(--grey-10);
}

/* Today: outline ring on the number circle */
.tf__day[data-today]:not([data-selected]) .tf__day-num {
  box-shadow: inset 0 0 0 2px var(--grey-50);
}

/* ── Range states (Reka uses data-selection-start / data-selection-end) ── */

/* Range interior: light blue tint across full cell */
.tf__day[data-selected]:not([data-selection-start]):not([data-selection-end]) .tf__day-bg {
  background: var(--blue-azure-10);
}
.tf__day[data-selected]:not([data-selection-start]):not([data-selection-end]) .tf__day-num {
  color: var(--grey-90);
}

/* Range start: dark circle + right-half tint behind it */
.tf__day[data-selection-start] .tf__day-bg {
  background: linear-gradient(to right, transparent 50%, var(--blue-azure-10) 50%);
}
.tf__day[data-selection-start] .tf__day-num {
  background: var(--indigo-100);
  color: var(--grey-00);
}

/* Range end: dark circle + left-half tint behind it */
.tf__day[data-selection-end] .tf__day-bg {
  background: linear-gradient(to left, transparent 50%, var(--blue-azure-10) 50%);
}
.tf__day[data-selection-end] .tf__day-num {
  background: var(--indigo-100);
  color: var(--grey-00);
}

/* Single-day selection: start === end → no half-bg, full circle */
.tf__day[data-selection-start][data-selection-end] .tf__day-bg { background: none; }

/* Disabled day number */
.tf__day[data-disabled] .tf__day-num { color: var(--grey-30); }

/* ── Footer ─────────────────────────────────────── */
.tf__footer {
  display: flex;
  align-items: center;
  gap: 16px;
  padding: 8px 16px;
  box-shadow: inset 0 1px 0 var(--grey-20);
}
</style>
