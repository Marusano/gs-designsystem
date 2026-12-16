<script setup>
/**
 * AppFilterMenu — GSFleet Design System
 * Self-contained filter control: trigger button + multi-select dropdown + apply action.
 * Built on Reka UI's PopoverRoot for outside-click detection, Escape handling,
 * and viewport-aware positioning.
 *
 * @prop {string}   label      - Button label
 * @prop {Array}    options    - string[] or { value, label }[] — list of selectable options
 * @prop {Array}    modelValue - Currently applied selections (v-model)
 * @prop {boolean}  forceOpen  - Keep panel open (docs / demo only)
 *
 * Emits: update:modelValue (Array) — when user clicks "Apply changes"
 *
 * Keyboard: Up/Down arrows move between checkboxes; Escape closes.
 */
import { ref, computed, watch, nextTick } from 'vue'
import {
  PopoverRoot,
  PopoverTrigger,
  PopoverPortal,
  PopoverContent,
} from 'reka-ui'
import AppButton   from './AppButton.vue'
import AppCheckbox from './AppCheckbox.vue'
import AppIcon     from './AppIcon.vue'

const props = defineProps({
  label:      { type: String,  required: true },
  options:    { type: Array,   required: true },
  modelValue: { type: Array,   default: () => [] },
  forceOpen:  { type: Boolean, default: false },
})
const emit = defineEmits(['update:modelValue'])

const normalised = computed(() =>
  props.options.map(o => typeof o === 'string' ? { value: o, label: o } : o)
)

const panelRef = ref(null)
const open     = ref(false)
const pending  = ref(props.forceOpen ? [...props.modelValue] : [])

const isOpen   = computed(() => props.forceOpen || open.value)
const isActive = computed(() => props.modelValue.length > 0 || isOpen.value)
const chevron  = computed(() => isOpen.value ? 'chevron-up' : 'chevron-down')

// Called by Reka for trigger click (toggle), Escape, and outside clicks
function onOpenChange(val) {
  if (props.forceOpen) return  // docs mode — panel stays open regardless
  if (val) {
    pending.value = [...props.modelValue]  // snapshot applied state on open
    open.value = true
  } else {
    open.value = false
  }
}

function toggleOpt(value) {
  const i = pending.value.indexOf(value)
  if (i === -1) pending.value.push(value)
  else          pending.value.splice(i, 1)
}

function apply() {
  emit('update:modelValue', [...pending.value])
  if (!props.forceOpen) open.value = false
}

function panelEl() {
  // PopoverContent is a component; its DOM root is at $el
  return panelRef.value?.$el ?? panelRef.value
}

// Arrow keys through checkboxes (Escape is handled by Reka)
function onPanelKeydown(e) {
  if (e.key !== 'ArrowDown' && e.key !== 'ArrowUp') return
  const checkboxes = [
    ...(panelEl()?.querySelectorAll('input[type="checkbox"]:not([disabled])') ?? []),
  ]
  if (!checkboxes.length) return
  e.preventDefault()
  const cur = checkboxes.indexOf(document.activeElement)
  if (e.key === 'ArrowDown') checkboxes[(cur + 1) % checkboxes.length].focus()
  else                       checkboxes[(cur - 1 + checkboxes.length) % checkboxes.length].focus()
}

// Focus first checkbox when panel opens
watch(open, (val) => {
  if (val) nextTick(() => panelEl()?.querySelector('input[type="checkbox"]')?.focus())
})

// Keep pending in sync when modelValue changes while in docs forceOpen mode
watch(() => props.modelValue, (val) => {
  if (props.forceOpen) pending.value = [...val]
})
</script>

<template>
  <PopoverRoot :open="isOpen" @update:open="onOpenChange">

    <PopoverTrigger as-child>
      <AppButton
        variant="tertiary"
        size="sm"
        :selected="isActive"
        :aria-expanded="isOpen"
        aria-haspopup="dialog"
      >
        {{ label }}
        <template #icon-right>
          <AppIcon :name="chevron" :size="12" />
        </template>
      </AppButton>
    </PopoverTrigger>

    <PopoverPortal>
      <PopoverContent
        ref="panelRef"
        side="bottom"
        align="end"
        :side-offset="4"
        :trap-focus="false"
        class="gs-fmenu__panel"
        @keydown="onPanelKeydown"
      >
        <ul class="gs-fmenu__list">
          <li v-for="opt in normalised" :key="opt.value" class="gs-fmenu__item">
            <AppCheckbox
              :model-value="pending.includes(opt.value)"
              @update:model-value="toggleOpt(opt.value)"
            >{{ opt.label }}</AppCheckbox>
          </li>
        </ul>
        <div class="gs-fmenu__footer">
          <AppButton variant="primary" size="sm" style="width:100%" @click="apply">
            Apply changes
          </AppButton>
        </div>
      </PopoverContent>
    </PopoverPortal>

  </PopoverRoot>
</template>

<!-- Not scoped: PopoverContent is teleported to <body> by Reka UI -->
<style>
.gs-fmenu__panel {
  min-width: 200px;
  background: var(--color-surface-default);
  box-shadow:
    inset 0 0 0 1px var(--grey-30),
    0 4px 16px rgba(0, 0, 0, 0.10);
  border-radius: 8px;
  overflow: hidden;
  outline: none;
  z-index: 50;
}

/* Enter animation */
@keyframes gs-fmenu-in {
  from { opacity: 0; transform: scale(0.97); }
  to   { opacity: 1; transform: scale(1); }
}
.gs-fmenu__panel[data-state="open"] { animation: gs-fmenu-in 100ms ease; }

.gs-fmenu__list {
  list-style: none;
  padding: 4px 0;
  margin: 0;
}

.gs-fmenu__item {
  display: flex;
  align-items: center;
  padding: 0 14px;
  cursor: pointer;
  transition: background 80ms;
}
.gs-fmenu__item:hover { background: var(--grey-05); }

/* Style the AppCheckbox wrapper inside the panel items */
.gs-fmenu__item .cb-wrapper {
  width: 100%;
  padding: 8px 0;
}

.gs-fmenu__footer {
  border-top: 1px solid var(--grey-10);
  padding: 8px 12px;
}
</style>
