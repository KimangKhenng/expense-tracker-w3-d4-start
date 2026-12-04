<template>
  <section>
    <div class="mb-4 flex items-center justify-between gap-3">
      <h2 class="text-2xl font-bold">All transactions</h2>
      <RouterLink to="/transactions/new" class="bg-neutral-900 px-3 py-2 text-sm font-semibold text-white">
        + Add transaction
      </RouterLink>
    </div>

    <div class="mb-4 flex flex-col gap-3 sm:flex-row">
      <div class="flex flex-1 flex-col gap-1">
        <label for="search" class="font-semibold">Search</label>
        <input id="search" type="search" placeholder="Search by note"
          class="border-2 border-black bg-white p-2" />
      </div>

      <div class="flex flex-col gap-1">
        <label for="type" class="font-semibold">Type</label>
        <select id="type" class="border-2 border-black bg-white p-2">
          <option>All</option>
          <option>Income</option>
          <option>Expense</option>
        </select>
      </div>

      <div class="flex flex-col gap-1">
        <label for="category" class="font-semibold">Category</label>
        <select id="category" class="border-2 border-black bg-white p-2">
          <option>All</option>
          <option>Food</option>
          <option>Transport</option>
          <option>Study</option>
          <option>Other</option>
        </select>
      </div>
    </div>

    <ul>
      <li class="mb-2 flex items-center justify-between gap-3 border-2 border-black bg-white px-4 py-3">
        <span class="flex-1 font-semibold">Salary</span>
        <span class="text-sm text-neutral-600">Income</span>
        <span class="font-bold text-green-700">+$300.00</span>
        <button class="border-2 border-black px-2 py-1 text-sm hover:bg-neutral-100" type="button">Delete</button>
      </li>
      <li class="mb-2 flex items-center justify-between gap-3 border-2 border-black bg-white px-4 py-3">
        <span class="flex-1 font-semibold">Lunch</span>
        <span class="text-sm text-neutral-600">Food</span>
        <span class="font-bold text-red-600">-$4.50</span>
        <button class="border-2 border-black px-2 py-1 text-sm hover:bg-neutral-100" type="button">Delete</button>
      </li>
      <li class="mb-2 flex items-center justify-between gap-3 border-2 border-black bg-white px-4 py-3">
        <span class="flex-1 font-semibold">Bus</span>
        <span class="text-sm text-neutral-600">Transport</span>
        <span class="font-bold text-red-600">-$1.50</span>
        <button class="border-2 border-black px-2 py-1 text-sm hover:bg-neutral-100" type="button">Delete</button>
      </li>
    </ul>

    <p class="hidden border-2 border-dashed border-black p-6 text-center text-neutral-600">
      No transactions found.
    </p>
  </section>
</template>
