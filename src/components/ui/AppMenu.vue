<script setup>
/**
 * AppMenu
 * A dropdown menu positioned relative to a trigger.
 * Built on Reka UI's DropdownMenu for proper keyboard nav, outside-click,
 * typeahead, focus management, and viewport-aware positioning.
 *
 * @prop items   Array<{ label, icon?: string (AppIcon name), danger?, divider?, disabled? }>
 * @prop open    v-model:open for open state
 * @prop align   'left' (default) | 'right'
 * @prop wide    Wider min-width (220px)
 *
 * Slot "trigger": the element that opens the menu (single root element required)
 * Emits: 'update:open', 'select' (item)
 */
import {
  DropdownMenuRoot,
  DropdownMenuTrigger,
  DropdownMenuPortal,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuSeparator,
} from 'reka-ui'
import AppIcon from './AppIcon.vue'

const props = defineProps({
  items: { type: Array, required: true },
  open:  { type: Boolean, default: false },
  align: { type: String, default: 'left', validator: (v) => ['left', 'right'].includes(v) },
  wide:  { type: Boolean, default: false },
})

const emit = defineEmits(['update:open', 'select'])

// Map external 'left'/'right' to Reka's 'start'/'end' alignment
const rekaAlign = { left: 'start', right: 'end' }
</script>

<template>
  <DropdownMenuRoot
    :open="open"
    @update:open="emit('update:open', $event)"
  >
    <DropdownMenuTrigger as-child>
      <slot name="trigger" />
    </DropdownMenuTrigger>

    <DropdownMenuPortal>
      <DropdownMenuContent
        :align="rekaAlign[align]"
        :side-offset="4"
        :class="['gs-menu', wide ? 'gs-menu--wide' : '']"
      >
        <template v-for="(item, i) in items" :key="i">
          <DropdownMenuSeparator v-if="item.divider" class="gs-menu-sep" />
          <DropdownMenuItem
            v-else
            :disabled="item.disabled"
            :class="['gs-menu-item',
              item.icon   ? 'gs-menu-item--icon'   : '',
              item.danger ? 'gs-menu-item--danger'  : '']"
            @select="emit('select', item)"
          >
            <span v-if="item.icon" class="gs-menu-item__icon" aria-hidden="true">
              <AppIcon :name="item.icon" :size="16" />
            </span>
            {{ item.label }}
          </DropdownMenuItem>
        </template>
      </DropdownMenuContent>
    </DropdownMenuPortal>
  </DropdownMenuRoot>
</template>

<!-- Not scoped: DropdownMenuContent is teleported to <body> by Reka UI -->
<style>
.gs-menu {
  display: inline-flex;
  flex-direction: column;
  background: var(--grey-00);
  border-radius: 4px;
  box-shadow:
    inset 0 0 0 1px var(--grey-20),
    0 4px 7.5px rgba(0, 0, 0, 0.24);
  padding: 4px;
  min-width: 180px;
  z-index: 100;
  outline: none;
}
.gs-menu--wide { min-width: 220px; }

/* Enter animation */
@keyframes gs-menu-in {
  from { opacity: 0; transform: scale(0.97); }
  to   { opacity: 1; transform: scale(1); }
}
.gs-menu[data-state="open"] { animation: gs-menu-in 100ms ease; }

.gs-menu-item {
  display: flex;
  align-items: center;
  gap: 0;
  height: 30px;
  padding: 8px;
  border-radius: 2px;
  font-size: 14px;
  color: var(--grey-90);
  font-family: 'Inter', sans-serif;
  cursor: pointer;
  user-select: none;
  outline: none;
}
/* Reka sets data-highlighted on the focused/hovered item */
.gs-menu-item[data-highlighted]              { background: var(--grey-10); }
.gs-menu-item[data-disabled]                 { color: var(--grey-40); cursor: not-allowed; }
.gs-menu-item--icon                          { gap: 12px; }
.gs-menu-item--danger                        { color: var(--red-80); }
.gs-menu-item--danger[data-highlighted]      { background: var(--red-10); }

.gs-menu-item__icon {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 16px;
  height: 16px;
  flex-shrink: 0;
  color: var(--grey-70);
}
.gs-menu-item--danger .gs-menu-item__icon { color: var(--red-80); }

.gs-menu-sep {
  height: 1px;
  background: var(--grey-10);
  margin: 4px 0;
}
</style>
