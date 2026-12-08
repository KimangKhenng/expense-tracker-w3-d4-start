<script setup>
import { ref } from "vue";

const showPassword = ref(false);
</script>

<template>
  <section class="mx-auto max-w-sm">
    <h2 class="mb-4 text-2xl font-extrabold">Log in</h2>

    <form class="flex max-w-sm flex-col gap-2 border-2 border-black bg-white p-5 shadow-[4px_4px_0_#000]">
      <label for="email" class="font-semibold">Email</label>
      <input id="email" type="email" placeholder="you@example.com" autocomplete="email"
        class="border-2 border-black bg-white p-2" />

      <label for="password" class="font-semibold">Password</label>
      <div class="relative">
        <input id="password" :type="showPassword ? 'text' : 'password'" placeholder="••••••••"
          autocomplete="current-password" class="w-full border-2 border-black bg-white p-2 pr-11" />

        <button type="button" :aria-label="showPassword ? 'Hide password' : 'Show password'" aria-controls="password"
          class="absolute inset-y-0 right-0 flex w-11 cursor-pointer items-center justify-center"
          @click="showPassword = !showPassword">
          <svg class="size-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"
            stroke-linecap="round" stroke-linejoin="round" aria-hidden="true">
            <path d="M2 12s3.5-7 10-7 10 7 10 7-3.5 7-10 7-10-7-10-7Z" />
            <circle cx="12" cy="12" r="3" />
            <!-- Slash over the eye while the password is visible -->
            <path v-if="showPassword" d="M3 3l18 18" />
          </svg>
        </button>
      </div>

      <button type="submit" class="mt-2 bg-neutral-900 p-2 font-semibold text-white">Log in</button>
      <p class="min-h-5 text-red-700"></p>
    </form>
  </section>
</template>
