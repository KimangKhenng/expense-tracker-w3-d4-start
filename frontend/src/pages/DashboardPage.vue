<script setup>
import { computed, reactive, onMounted, ref } from "vue";
import SummaryCards from "@/components/SummaryCards.vue";
import TransactionList from "@/components/TransactionList.vue";
import AddExpenseForm from "@/components/AddExpenseForm.vue";
import { summarize } from "@/utils/transactions.js";

const loadError = ref("")
const transactions = reactive([])

async function loadTransactions() {
    const res = await fetch("/transactions.json");
    console.log(res)
    console.log("Hello2")
    if (!res.ok) {
        throw new Error("Could not load transactions (status " + res.status + ")");
    }

    const json = await res.json();
    console.log(json)
    return json
}


onMounted(async () => {
    try {
        // transactions = await loadTransactions();
        Object.assign(transactions, await loadTransactions())
        console.log("Hello")
        console.log(transactions)
    } catch (error) {
        loadError.value = error.message;
    }
});

// const transactions = reactive([
//   { id: 1, note: "Salary", category: "Income", type: "income", amountCents: 30000 },
//   { id: 2, note: "Lunch", category: "Food", type: "expense", amountCents: 450 },
//   { id: 3, note: "Bus", category: "Transport", type: "expense", amountCents: 150 },
//   { id: 4, note: "Notebook", category: "Study", type: "expense", amountCents: 300 },
// ]);

const addTranscation = (data) => {
    transactions.push({
        id: transactions[transactions.length - 1].id + 1,
        ...data
    })
}

const handleDelete = (id) => {
    const itemIndex = transactions.findIndex((item) => item.id === id)
    transactions.splice(itemIndex, 1)
}

const summary = computed(() => summarize(transactions));

</script>
<template>
    <SummaryCards :summary="summary" />
    <TransactionList @delete="handleDelete" :transactions="transactions" />
    <AddExpenseForm @add="(data) => addTranscation(data)" />
</template>