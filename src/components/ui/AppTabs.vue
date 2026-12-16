<script setup>
import { computed } from 'vue'
import { TabsRoot, TabsList, TabsTrigger } from 'reka-ui'

const props = defineProps({
  modelValue: { required: true },
  items: { type: Array, required: true },
  variant: { type: String, default: 'contained', validator: (v) => ['contained', 'borderless'].includes(v) },
})
const emit = defineEmits(['update:modelValue'])

const listClasses = computed(() => ['tabs', `tabs--${props.variant}`])

const stringValue = computed(() => String(props.modelValue))

function onUpdate(val) {
  const original = props.items.find(i => String(i.value) === val)
  emit('update:modelValue', original ? original.value : val)
}
</script>

<template>
  <TabsRoot :model-value="stringValue" activation-mode="manual" @update:model-value="onUpdate">
    <TabsList :class="listClasses">
      <TabsTrigger
        v-for="item in items"
        :key="item.value"
        :value="String(item.value)"
        :disabled="item.disabled"
        :class="['tab', { 'tab--selected': modelValue === item.value }]"
      >
        {{ item.label }}
      </TabsTrigger>
    </TabsList>
  </TabsRoot>
</template>

<style scoped>
.tabs {
  display: flex;
  align-items: center;
  gap: 2px;
  width: 100%;
}

.tabs--contained {
  background: #fff;
  border: 1px solid var(--grey-20);
  border-radius: 8px;
  padding: 4px;
}

.tabs--borderless {
  background: var(--grey-05);
  padding: 0;
  gap: 0;
}

.tab {
  height: 36px;
  padding: 0 16px;
  border: none;
  background: transparent;
  border-radius: 6px;
  font-size: 14px;
  font-weight: 400;
  color: var(--grey-70);
  cursor: pointer;
  transition: background 120ms, color 120ms;
  white-space: nowrap;
  font-family: 'Inter', sans-serif;
}

.tabs--borderless .tab {
  height: 40px;
  border-radius: 4px;
}

.tab:hover:not([data-disabled]) {
  background: var(--grey-10);
  color: var(--grey-90);
}

.tab:focus-visible {
  outline: none;
  background: var(--grey-10);
  box-shadow: inset 0 0 0 2px var(--color-focus-ring);
  color: var(--grey-90);
}

.tab--selected {
  background: var(--grey-10);
  color: var(--grey-100);
  font-weight: 600;
}

.tabs--borderless .tab--selected {
  background: var(--grey-20);
  color: var(--grey-90);
}

.tab[data-disabled] {
  color: var(--grey-30);
  cursor: not-allowed;
}
</style>
