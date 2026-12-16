<script setup>
import { computed } from 'vue'
import {
  DialogRoot,
  DialogPortal,
  DialogOverlay,
  DialogContent,
  DialogTitle,
  DialogDescription,
} from 'reka-ui'
import AppButton from './AppButton.vue'

const props = defineProps({
  modelValue:      { type: Boolean, default: false },
  type: {
    type: String,
    default: 'confirm',
    validator: v => ['confirm', 'change', 'danger'].includes(v),
  },
  state: {
    type: String,
    default: 'plain',
    validator: v => ['plain', 'warning', 'moderate', 'informational'].includes(v),
  },
  title:           { type: String, required: true },
  description:     { type: String, default: null },
  confirmLabel:    { type: String, default: null },
  cancelLabel:     { type: String, default: 'Cancel' },
  confirmQuestion: { type: String, default: null },
})

const emit = defineEmits(['update:modelValue', 'confirm', 'cancel'])

const DEFAULT_LABELS = {
  confirm: 'Confirm',
  change:  'Save changes',
  danger:  'Yes, permanently delete',
}

const computedConfirmLabel = computed(
  () => props.confirmLabel ?? DEFAULT_LABELS[props.type]
)

const confirmVariant = computed(() => props.type === 'danger' ? 'danger' : 'primary')
const hasInfoPanel   = computed(() => props.state !== 'plain')

function handleConfirm() {
  emit('confirm')
  emit('update:modelValue', false)
}

function handleCancel() {
  emit('cancel')
  emit('update:modelValue', false)
}

// Called by Reka for Escape key and outside-click — both are cancel actions
function onOpenChange(open) {
  if (!open) {
    emit('cancel')
    emit('update:modelValue', false)
  }
}
</script>

<template>
  <DialogRoot :open="modelValue" @update:open="onOpenChange">
    <DialogPortal>
      <DialogOverlay class="gs-dlg-backdrop" />
      <DialogContent class="gs-dlg">

        <!-- Head -->
        <div class="gs-dlg__head">
          <DialogTitle class="gs-dlg__title">{{ title }}</DialogTitle>
          <DialogDescription v-if="description" class="gs-dlg__desc">
            {{ description }}
          </DialogDescription>
          <p v-if="confirmQuestion" class="gs-dlg__confirm-question">
            {{ confirmQuestion }}
          </p>
        </div>

        <!-- Body (form rows, contextual data) -->
        <div v-if="$slots.default" class="gs-dlg__body">
          <slot />
        </div>

        <!-- Info panel -->
        <div
          v-if="hasInfoPanel && $slots.info"
          :class="['gs-dlg__info', `gs-dlg__info--${state}`]"
        >
          <slot name="info" />
        </div>

        <!-- Actions -->
        <div class="gs-dlg__actions">
          <AppButton variant="secondary" size="md" @click="handleCancel">
            {{ cancelLabel }}
          </AppButton>
          <AppButton :variant="confirmVariant" size="md" @click="handleConfirm">
            {{ computedConfirmLabel }}
          </AppButton>
        </div>

      </DialogContent>
    </DialogPortal>
  </DialogRoot>
</template>

<!-- Not scoped: DialogContent/DialogOverlay are teleported to <body> by Reka UI -->
<style>
.gs-dlg-backdrop {
  position: fixed;
  inset: 0;
  background: var(--dlg-backdrop);
  z-index: 1000;
}

.gs-dlg {
  position: fixed;
  left: 50%;
  top: 50%;
  transform: translate(-50%, -50%);
  background: var(--dlg-bg);
  border-radius: var(--dlg-radius);
  box-shadow: var(--dlg-shadow);
  width: var(--dlg-width);
  max-width: calc(100vw - 32px);
  font-family: 'Inter', sans-serif;
  z-index: 1001;
  outline: none;
}

.gs-dlg__head {
  padding: 20px 24px 16px;
}

.gs-dlg__title {
  font-size: 16px;
  font-weight: 600;
  color: var(--dlg-title-color);
  margin: 0 0 6px;
  line-height: 1.3;
}

.gs-dlg__desc {
  font-size: 14px;
  font-weight: 400;
  color: var(--dlg-desc-color);
  margin: 0;
  line-height: 1.5;
}

.gs-dlg__confirm-question {
  font-size: 14px;
  font-weight: 700;
  color: var(--dlg-title-color);
  margin: 10px 0 0;
  line-height: 1.5;
}

.gs-dlg__body {
  padding: 0 24px 8px;
}

.gs-dlg__info {
  margin: 0 24px 8px;
  border-radius: 4px;
  padding: 12px 16px;
  font-size: 14px;
  line-height: 1.5;
  color: var(--dlg-title-color);
}

.gs-dlg__info--warning      { background: var(--dlg-info-warning-bg);  box-shadow: inset 0 0 0 1px var(--dlg-info-warning-border); }
.gs-dlg__info--moderate     { background: var(--dlg-info-moderate-bg); box-shadow: inset 0 0 0 1px var(--dlg-info-moderate-border); }
.gs-dlg__info--informational{ background: var(--dlg-info-info-bg);     box-shadow: inset 0 0 0 1px var(--dlg-info-info-border); }

.gs-dlg__actions {
  padding: 16px 24px 24px;
  display: flex;
  justify-content: flex-end;
  gap: 8px;
}

/* Enter animations via Reka's data-state attribute */
@keyframes gs-dlg-backdrop-in {
  from { opacity: 0; }
  to   { opacity: 1; }
}
@keyframes gs-dlg-panel-in {
  from { opacity: 0; transform: translate(-50%, -48%) scale(0.96); }
  to   { opacity: 1; transform: translate(-50%, -50%) scale(1); }
}

.gs-dlg-backdrop[data-state="open"] { animation: gs-dlg-backdrop-in 150ms ease; }
.gs-dlg[data-state="open"]          { animation: gs-dlg-panel-in 150ms ease; }
</style>
