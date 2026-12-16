<script setup>
/**
 * AppTooltip
 * Wraps a trigger element and shows a tooltip on hover/focus.
 * Built on Reka UI's TooltipRoot for proper ARIA, keyboard handling,
 * hover delay, and viewport-aware positioning.
 *
 * @prop content   Tooltip text
 * @prop variant   'light' (default) | 'dark'
 * @prop position  'top' (default) | 'bottom' | 'left' | 'right'
 * @prop delay     Hover delay in ms (default 400)
 * @prop offset    Distance from trigger in px (default 6)
 *
 * Slot: the trigger element (the thing the tooltip appears on)
 */
import {
  TooltipProvider,
  TooltipRoot,
  TooltipTrigger,
  TooltipContent,
} from 'reka-ui'

defineProps({
  content:  { type: String, required: true },
  variant:  { type: String, default: 'light', validator: (v) => ['light', 'dark'].includes(v) },
  position: { type: String, default: 'top',   validator: (v) => ['top', 'bottom', 'left', 'right'].includes(v) },
  delay:    { type: Number, default: 400 },
  offset:   { type: Number, default: 6 },
})
</script>

<template>
  <TooltipProvider :delay-duration="delay">
    <TooltipRoot>
      <TooltipTrigger as-child>
        <slot />
      </TooltipTrigger>
      <TooltipContent
        :side="position"
        :side-offset="offset"
        :class="['gs-tt', `gs-tt--${variant}`]"
      >
        {{ content }}
      </TooltipContent>
    </TooltipRoot>
  </TooltipProvider>
</template>

<!-- Not scoped: TooltipContent is teleported to <body> by Reka UI -->
<style>
.gs-tt {
  padding: 5px 10px;
  border-radius: 6px;
  font-size: 12px;
  font-weight: 400;
  font-family: 'Inter', sans-serif;
  line-height: 1.4;
  white-space: nowrap;
  pointer-events: none;
  z-index: 200;

  /* Fade in */
  animation: gs-tt-in 120ms ease;
}

.gs-tt--dark  { background: var(--grey-100); color: #fff; }
.gs-tt--light { background: var(--grey-00);  color: var(--grey-90); box-shadow: inset 0 0 0 1px var(--grey-20); }

@keyframes gs-tt-in {
  from { opacity: 0; transform: scale(0.96); }
  to   { opacity: 1; transform: scale(1); }
}
</style>
