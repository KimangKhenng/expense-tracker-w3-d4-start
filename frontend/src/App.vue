<script setup>
import { computed, reactive } from "vue";
import SummaryCards from "./components/SummaryCards.vue";
import TransactionList from "./components/TransactionList.vue";
import AddExpenseForm from "./components/AddExpenseForm.vue";
import { summarize } from "./utils/transactions.js";

const transactions = reactive([
  { id: 1, note: "Salary", category: "Income", type: "income", amountCents: 30000 },
  { id: 2, note: "Lunch", category: "Food", type: "expense", amountCents: 450 },
  { id: 3, note: "Bus", category: "Transport", type: "expense", amountCents: 150 },
  { id: 4, note: "Notebook", category: "Study", type: "expense", amountCents: 300 },
]);

const addTranscation = (data) => {
  transactions.push({
    id: transactions[transactions.length - 1].id + 1,
    ...data
  })
}

const summary = computed(() => summarize(transactions));
</script>

<template>
  <header class="bg-neutral-900 p-5 text-white">
    <h1 class="mb-1 text-2xl font-bold">Expense Tracker</h1>
    <p>Track where your money goes</p>
  </header>

  <main class="mx-auto max-w-3xl p-5">
    <SummaryCards :summary="summary" />
    <TransactionList :transactions="transactions" />
    <AddExpenseForm @add="(data) => addTranscation(data)" />
  </main>
</template>
