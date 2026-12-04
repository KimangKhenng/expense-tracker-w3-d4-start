<script setup>
import TransactionItem from "./TransactionItem.vue";

defineProps({
  transactions: { type: Array, required: true },
});
const emit = defineEmits(["delete"])
</script>

<template>
  <section>
    <h2 class="mb-2 text-xl font-bold">Recent transactions</h2>
    <ul>
      <TransactionItem @delete="(id) => emit('delete', id)" v-for="tx in transactions" :key="tx.id" :transaction="tx" />
    </ul>
  </section>
</template>
