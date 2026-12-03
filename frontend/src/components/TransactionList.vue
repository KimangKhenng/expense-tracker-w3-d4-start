<script setup>
import TransactionItem from "./TransactionItem.vue";

defineProps({
  transactions: { type: Array, required: true },
});
</script>

<template>
  <section>
    <h2 class="mb-2 text-xl font-bold">Recent transactions</h2>
    <ul>
      <TransactionItem v-for="tx in transactions" :key="tx.id" :transaction="tx" />
    </ul>
  </section>
</template>
