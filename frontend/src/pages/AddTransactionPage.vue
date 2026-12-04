<template>
  <section>
    <div class="mb-4 flex items-center justify-between gap-3">
      <h2 class="text-2xl font-bold">Add a transaction</h2>
      <RouterLink to="/transactions" class="border-2 border-black bg-white px-3 py-1 text-sm hover:bg-neutral-100">
        Back to list
      </RouterLink>
    </div>

    <form class="flex max-w-sm flex-col gap-2 border-2 border-black bg-white p-5 shadow-[4px_4px_0_#000]">
      <label for="note" class="font-semibold">Note</label>
      <input id="note" type="text" placeholder="Lunch" class="border-2 border-black bg-white p-2" />

      <label for="amount" class="font-semibold">Amount</label>
      <input id="amount" type="number" step="0.01" placeholder="4.50" class="border-2 border-black bg-white p-2" />

      <label for="type" class="font-semibold">Type</label>
      <select id="type" class="border-2 border-black bg-white p-2">
        <option>Expense</option>
        <option>Income</option>
      </select>

      <label for="category" class="font-semibold">Category</label>
      <select id="category" class="border-2 border-black bg-white p-2">
        <option>Food</option>
        <option>Transport</option>
        <option>Study</option>
        <option>Other</option>
      </select>

      <div class="mt-2 flex gap-2">
        <button type="submit" class="flex-1 bg-neutral-900 p-2 font-semibold text-white">Add</button>
        <RouterLink to="/transactions" class="border-2 border-black px-4 py-2 text-center font-semibold hover:bg-neutral-100">
          Cancel
        </RouterLink>
      </div>
      <p class="min-h-5 text-red-700"></p>
    </form>
  </section>
</template>
