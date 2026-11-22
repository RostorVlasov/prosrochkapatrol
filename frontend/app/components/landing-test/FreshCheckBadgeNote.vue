<template>
  <aside class="mx-auto -mt-14 grid max-w-5xl items-center gap-4 rounded-2xl border border-beige-200 bg-beige-50 p-5 dark:border-gray-600 dark:bg-gray-800 sm:grid-cols-[1fr_auto] sm:gap-8 sm:p-6" aria-labelledby="badge-note-title">
    <div>
      <h3 id="badge-note-title" class="text-lg font-bold text-slate dark:text-white">Бейджи участников</h3>
      <p class="mt-2 max-w-lg text-sm leading-relaxed text-beige-800 dark:text-beige-100">По номеру на бейдже можно проверить, кому он выдан и действует ли он сейчас.</p>
      <NuxtLink to="/badges" class="mt-2 inline-block text-sm font-semibold text-beige-700 underline underline-offset-3 dark:text-beige-200">Проверить номер бейджа</NuxtLink>
    </div>
    <div class="grid w-full max-w-[14rem] grid-cols-2 items-center gap-2">
      <img src="/landing-test/badge-participant.webp" alt="Бейдж #P07-AST" width="640" height="230" loading="lazy" class="h-auto w-full -rotate-6 rounded shadow-md">
      <img src="/landing-test/badge-founder.webp" alt="Бейдж основателя #P01-ASTR" width="640" height="230" loading="lazy" class="h-auto w-full rotate-6 rounded shadow-md">
    </div>
  </aside>
</template>
