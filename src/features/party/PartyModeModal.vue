<script setup lang="ts">
import ModalShell from '../../components/ui/ModalShell.vue';
import IconTile from '../../components/ui/IconTile.vue';
import type { IconName } from '../../lib/icons';
import type { PartyMode } from './partyDefaults';

defineProps<{ open: boolean }>();
const emit = defineEmits<{
  (e: 'close'): void;
  (e: 'pick', mode: PartyMode): void;
}>();

const options: {
  mode: PartyMode;
  icon: IconName;
  title: string;
  text: string;
}[] = [
  {
    mode: 'drinks',
    icon: 'glass',
    title: 'Just the drinks',
    text: 'What to buy and how much: menu and shopping list. No tickets.',
  },
  {
    mode: 'tickets',
    icon: 'ticket',
    title: 'Tickets & guests',
    text: 'Guest list, invites and tickets. The venue runs the bar, so no drink menu.',
  },
  {
    mode: 'everything',
    icon: 'sparkle',
    title: 'Everything',
    text: 'Drinks, tickets and guests together.',
  },
];
</script>

<template>
  <ModalShell
    :open="open"
    variant="center"
    size="sm"
    title="What do you need the app for?"
    @close="emit('close')"
  >
    <div class="mode-list">
      <button
        v-for="o in options"
        :key="o.mode"
        type="button"
        class="mode-option"
        @click="emit('pick', o.mode)"
      >
        <IconTile :icon="o.icon" :size="38" :icon-size="18" />
        <span class="mode-option__text">
          <strong>{{ o.title }}</strong>
          <span>{{ o.text }}</span>
        </span>
      </button>
    </div>
    <p class="mode-note">You can change this later on the Plan tab.</p>
  </ModalShell>
</template>

<style scoped>
.mode-list {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

.mode-option {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px;
  text-align: left;
  color: inherit;
  font: inherit;
  background: var(--surface);
  border: 1px solid var(--border);
  border-radius: var(--r);
  cursor: pointer;
}

.mode-option:hover,
.mode-option:focus-visible {
  border-color: var(--accent);
}

.mode-option__text {
  display: flex;
  flex-direction: column;
  gap: 2px;
  min-width: 0;
}

.mode-option__text span {
  color: var(--dim);
  font-size: 13px;
}

.mode-note {
  margin: 14px 0 0;
  color: var(--dim);
  font-size: 12px;
}
</style>
