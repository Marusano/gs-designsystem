<script setup>
/**
 * AppSelect — GSFleet Design System
 * Custom-styled select built on Reka UI's SelectRoot primitives for
 * fully-branded option panels, keyboard navigation, and viewport-aware positioning.
 *
 * @prop {string}        label       - field label
 * @prop {boolean}       optional    - appends "(Optional)" to label
 * @prop {string}        placeholder - shown when no value is selected
 * @prop {string|number} modelValue  - v-model value
 * @prop {Array}         options     - [{ value, label, disabled? }]
 * @prop {string}        error       - error message
 * @prop {string}        hint        - helper text (hidden when error is shown)
 * @prop {boolean}       disabled
 * @prop {string}        id          - override auto-generated id
 * @prop {string}        forcedState - docs only: 'hover' | 'focus'
 */
import { computed, getCurrentInstance } from 'vue'
import {
  SelectRoot,
  SelectTrigger,
  SelectValue,
  SelectIcon,
  SelectPortal,
  SelectContent,
  SelectScrollUpButton,
  SelectViewport,
  SelectItem,
  SelectItemText,
  SelectItemIndicator,
  SelectScrollDownButton,
} from 'reka-ui'

defineOptions({ inheritAttrs: false })

const props = defineProps({
  label:       String,
  optional:    Boolean,
  placeholder: { type: String, default: 'Please select' },
  modelValue:  { type: [String, Number], default: '' },
  options:     { type: Array, default: () => [] },
  error:       String,
  hint:        String,
  disabled:    Boolean,
  id:          String,
  forcedState: {
    type: String,
    default: null,
    validator: (v) => [null, 'hover', 'focus'].includes(v),
  },
})

const emit = defineEmits(['update:modelValue'])

const uid        = getCurrentInstance()?.uid ?? Math.random().toString(36).slice(2)
const selectId   = computed(() => props.id || `gs-select-${uid}`)
const hasError   = computed(() => !!props.error)
const hasValue   = computed(() =>
  props.modelValue !== '' && props.modelValue !== null && props.modelValue !== undefined
)

const ariaDescribedBy = computed(() => {
  if (hasError.value && props.error) return `${selectId.value}-err`
  if (props.hint) return `${selectId.value}-hint`
  return undefined
})

// Reka uses string item values; preserve original type on emit
const selectedValue = computed(() => hasValue.value ? String(props.modelValue) : undefined)

function onValueChange(val) {
  const opt = props.options.find(o => String(o.value) === val)
  emit('update:modelValue', opt ? opt.value : (val ?? ''))
}

const wrapperClasses = computed(() => ({
  'field':           true,
  'field--select':   true,
  'field--error':    hasError.value,
  'field--disabled': props.disabled,
}))

const triggerClasses = computed(() => ({
  'gs-sel__trigger':     true,
  'gs-sel__trigger--ph': !hasValue.value,
  'gs-sel__trigger--er': hasError.value,
  'is-hover':            props.forcedState === 'hover',
  'is-focus':            props.forcedState === 'focus',
}))
</script>

<template>
  <div :class="wrapperClasses">
    <!-- Label (for= links to button id — valid HTML) -->
    <label v-if="label" :for="selectId" class="field__label">
      {{ label }}<span v-if="optional" class="field__opt"> (Optional)</span>
    </label>

    <SelectRoot
      :model-value="selectedValue"
      :disabled="disabled"
      @update:model-value="onValueChange"
    >
      <SelectTrigger
        :id="selectId"
        :class="triggerClasses"
        :aria-invalid="hasError ? 'true' : undefined"
        :aria-describedby="ariaDescribedBy"
        v-bind="$attrs"
      >
        <SelectValue :placeholder="placeholder" />
        <SelectIcon class="gs-sel__icon" aria-hidden="true">
          <svg width="10" height="6" viewBox="0 0 10 6" fill="none">
            <path d="M1 1l4 4 4-4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
          </svg>
        </SelectIcon>
      </SelectTrigger>

      <SelectPortal>
        <SelectContent class="gs-sel__panel" position="popper" :side-offset="4">
          <SelectScrollUpButton class="gs-sel__scroll">
            <svg width="10" height="6" viewBox="0 0 10 6" fill="none">
              <path d="M9 5L5 1 1 5" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </SelectScrollUpButton>
          <SelectViewport class="gs-sel__viewport">
            <SelectItem
              v-for="opt in options"
              :key="opt.value"
              :value="String(opt.value)"
              :disabled="opt.disabled"
              class="gs-sel__item"
            >
              <SelectItemText>{{ opt.label }}</SelectItemText>
              <SelectItemIndicator class="gs-sel__check">
                <svg width="12" height="9" viewBox="0 0 12 9" fill="none">
                  <path d="M1 4L4.5 7.5L11 1" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
                </svg>
              </SelectItemIndicator>
            </SelectItem>
          </SelectViewport>
          <SelectScrollDownButton class="gs-sel__scroll">
            <svg width="10" height="6" viewBox="0 0 10 6" fill="none">
              <path d="M1 1l4 4 4-4" stroke="currentColor" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round"/>
            </svg>
          </SelectScrollDownButton>
        </SelectContent>
      </SelectPortal>
    </SelectRoot>

    <!-- Helper text -->
    <p v-if="hint && !hasError" :id="`${selectId}-hint`" class="field__hint">{{ hint }}</p>
    <!-- Error message -->
    <p v-if="hasError" :id="`${selectId}-err`" class="field__msg" role="alert">{{ error }}</p>
  </div>
</template>

<style scoped>
.field {
  display: flex;
  flex-direction: column;
  gap: var(--field-gap, 6px);
}

.field__label {
  display: inline-flex;
  align-items: center;
  font-size: var(--field-font-size, 14px);
  font-weight: var(--field-label-weight, 600);
  line-height: 16px;
  letter-spacing: 0.25px;
  color: var(--field-label-color);
  cursor: pointer;
  user-select: none;
}
.field--disabled .field__label { color: var(--field-disabled-label); }
.field__opt { font-weight: 400; color: var(--grey-60); margin-left: 2px; }

.field__msg  { font-size: 13px; line-height: 1.4; color: var(--field-error-text); }
.field__hint { font-size: 13px; line-height: 1.4; color: var(--grey-60); }
</style>

<!-- Not scoped: SelectContent is teleported to <body> by Reka UI -->
<style>
/* ── Trigger ───────────────────────────────────────────── */
.gs-sel__trigger {
  display: flex;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  height: var(--field-height, 40px);
  padding: var(--field-py, 8px) var(--field-px, 12px);
  font-family: 'Inter', sans-serif;
  font-size: var(--field-font-size, 14px);
  font-weight: 400;
  line-height: var(--field-line-height, 16px);
  color: var(--field-text);
  background: var(--field-bg);
  box-shadow: inset 0 0 0 1px var(--field-border);
  border-radius: var(--field-radius, 4px);
  border: none;
  outline: none;
  cursor: pointer;
  text-align: left;
  transition:
    background-color 120ms ease,
    box-shadow 120ms ease;
}

/* Placeholder colour */
.gs-sel__trigger--ph { color: var(--field-placeholder); }

/* Hover */
.gs-sel__trigger:not(:disabled):not(.gs-sel__trigger--er):hover,
.gs-sel__trigger.is-hover:not(:disabled):not(.gs-sel__trigger--er) {
  background: var(--field-hover-bg);
  box-shadow: inset 0 0 0 1px var(--field-hover-border);
}

/* Focus */
.gs-sel__trigger:not(:disabled):focus,
.gs-sel__trigger.is-focus:not(:disabled) {
  background: var(--field-focus-bg);
  box-shadow: inset 0 0 0 2px var(--field-focus-border);
}

/* Open state (Reka sets data-state="open" on the trigger) */
.gs-sel__trigger[data-state="open"] {
  background: var(--field-focus-bg);
  box-shadow: inset 0 0 0 2px var(--field-focus-border);
}

/* Error */
.gs-sel__trigger--er {
  background: var(--field-error-bg);
  box-shadow: inset 0 0 0 1px var(--field-error-border);
}
.gs-sel__trigger--er:focus,
.gs-sel__trigger--er[data-state="open"] {
  box-shadow: inset 0 0 0 2px var(--field-error-border);
}

/* Disabled */
.gs-sel__trigger:disabled {
  background: var(--field-disabled-bg);
  box-shadow: inset 0 0 0 1px var(--field-disabled-border);
  color: var(--field-disabled-text);
  cursor: not-allowed;
}

/* Chevron icon */
.gs-sel__icon {
  display: flex;
  align-items: center;
  flex-shrink: 0;
  margin-left: 8px;
  color: var(--grey-80);
  transition: transform 120ms ease, color 120ms ease;
  pointer-events: none;
}
.gs-sel__trigger[data-state="open"] .gs-sel__icon { transform: rotate(180deg); }
.gs-sel__trigger:disabled .gs-sel__icon { color: var(--grey-40); }

/* ── Dropdown panel ────────────────────────────────────── */
.gs-sel__panel {
  background: var(--color-surface-default);
  box-shadow:
    inset 0 0 0 1px var(--grey-20),
    0 4px 16px rgba(0, 0, 0, 0.10);
  border-radius: var(--field-radius, 4px);
  overflow: hidden;
  outline: none;
  /* width matches trigger in popper mode */
  width: var(--reka-select-trigger-width);
  min-width: 160px;
  max-height: var(--reka-select-content-available-height);
}

@keyframes gs-sel-in {
  from { opacity: 0; transform: translateY(-4px); }
  to   { opacity: 1; transform: translateY(0); }
}
.gs-sel__panel[data-state="open"] { animation: gs-sel-in 100ms ease; }

.gs-sel__viewport { padding: 4px 0; }

/* ── Option items ──────────────────────────────────────── */
.gs-sel__item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 8px 12px;
  font-family: 'Inter', sans-serif;
  font-size: var(--field-font-size, 14px);
  font-weight: 400;
  line-height: 16px;
  color: var(--color-text-primary);
  cursor: pointer;
  outline: none;
  user-select: none;
  transition: background 80ms;
}

.gs-sel__item[data-highlighted] {
  background: var(--grey-05);
  color: var(--color-text-primary);
}
.gs-sel__item[data-disabled] {
  color: var(--field-disabled-text);
  cursor: not-allowed;
  pointer-events: none;
}
.gs-sel__item[data-state="checked"] {
  font-weight: 500;
}

/* Checkmark for selected item */
.gs-sel__check {
  display: flex;
  align-items: center;
  margin-left: 8px;
  color: var(--color-accent-main);
  flex-shrink: 0;
}

/* Scroll buttons */
.gs-sel__scroll {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 24px;
  color: var(--grey-70);
  cursor: default;
}
</style>
