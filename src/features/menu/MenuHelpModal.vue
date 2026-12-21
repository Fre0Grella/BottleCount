<script setup lang="ts">
import ModalShell from '../../components/ui/ModalShell.vue';

defineProps<{ open: boolean }>();
defineEmits<{ (e: 'close'): void }>();
</script>

<template>
  <ModalShell
    :open="open"
    variant="sheet"
    size="md"
    title="How this works"
    icon="info"
    @close="$emit('close')"
  >
    <ul class="menu-help">
      <li>
        <strong>The total comes from the Plan tab.</strong> Guests and "How hard
        does it go" decide how much alcohol the party needs.
      </li>
      <li>
        <strong>The % bars split it.</strong> Each category (beer, spirits...)
        gets a share of the total. Open one to split its share between its
        bottles.
      </li>
      <li>
        <strong>Cocktails come from the bottles.</strong> Open a spirit to pick
        what it is served as, and how much goes to each drink.
      </li>
      <li>
        <strong>Pins keep a share fixed.</strong> Move one bar and the unpinned
        ones rebalance around it.
      </li>
      <li>
        <strong>Snacks are optional.</strong> Switch them off to leave the
        nibbles out of the list and the costs.
      </li>
    </ul>
    <p class="menu-help__tip">
      Just want the list? Keep the defaults and open Shopping.
    </p>
  </ModalShell>
</template>

<style scoped>
.menu-help {
  margin: 0;
  padding-left: 18px;
  display: flex;
  flex-direction: column;
  gap: 10px;
  font-size: 13.5px;
  line-height: 1.45;
  color: var(--dim);
}
.menu-help strong {
  color: var(--text);
}
.menu-help__tip {
  margin: 16px 0 0;
  padding: 10px 12px;
  border-radius: var(--rs, 10px);
  border: 1px solid var(--border);
  background: var(--surface2);
  font-size: 13px;
  font-weight: 600;
}
</style>
