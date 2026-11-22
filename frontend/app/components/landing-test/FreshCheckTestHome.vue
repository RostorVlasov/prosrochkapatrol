<script setup lang="ts">
import { TELEGRAM_FOUNDER } from '~/data/social'
</script>

<template>
  <header class="mx-auto max-w-7xl pt-5 sm:pt-10" aria-labelledby="freshcheck-intro">
    <div class="grid items-center gap-9 lg:grid-cols-[1.04fr_1fr] lg:gap-12">
      <div class="relative z-10">
        <p class="inline-flex items-center gap-2 rounded-full border border-beige-200 bg-beige-50 px-3 py-2 text-sm font-semibold text-beige-700 dark:border-gray-500 dark:bg-gray-800 dark:text-beige-200">
          <UIcon name="i-ph-map-pin" class="size-4" aria-hidden="true" />
          Гражданская инициатива · Астрахань
        </p>
        <h1 id="freshcheck-intro" class="mt-5 text-[clamp(2.3rem,5.25vw,5.4rem)] leading-[.99] tracking-[-.065em] text-slate dark:text-white">
          Покупки, в которых<br class="hidden xl:block"> хочется быть <span class="text-beige-600 italic dark:text-beige-300">уверенным</span>
        </h1>
        <p class="mt-5 max-w-xl text-base leading-relaxed text-beige-800 dark:text-beige-100 sm:text-lg">
          <strong class="font-bold text-slate dark:text-white">FreshCheck</strong> — независимая инициатива жителей Астрахани.
          Мы смотрели сроки годности и условия хранения на полках, обсуждали замечания с магазинами и публиковали обзоры.
          Сейчас мы помогаем покупателям подготовить обращения.
        </p>
        <div class="mt-7 flex flex-wrap gap-3">
          <UButton :to="TELEGRAM_FOUNDER" target="_blank" rel="noopener noreferrer" label="Помощь с обращением" icon="i-ph-chat-circle-dots" color="neutral" size="lg" class="rounded-xl px-4 py-3" />
          <a href="#what" class="inline-flex items-center gap-2 rounded-xl border border-beige-300 bg-beige-50 px-4 py-3 text-sm font-semibold text-beige-800 transition-colors hover:bg-beige-100 dark:border-gray-500 dark:bg-gray-800 dark:text-beige-100 dark:hover:bg-gray-700">
            <UIcon name="i-ph-list-magnifying-glass" class="size-5" aria-hidden="true" />
            Как мы работали
          </a>
        </div>
      </div>
      <div class="hero-art relative isolate overflow-hidden rounded-[1.75rem] bg-[#e7d2ba] px-6 sm:px-9" aria-hidden="true">
        <div class="hero-grid absolute inset-0" />
        <div class="hero-card relative mx-auto flex w-full max-w-[26rem] -rotate-4 flex-col gap-5 rounded-[1.4rem] border border-[#ddc5ad] bg-[#fff8ed] px-5 py-6 text-[#352b25] sm:gap-7 sm:p-8">
          <img src="/LogoFreshCheckOsnSVG.svg" alt="" width="1823" height="450" class="h-auto w-36 sm:w-44">
          <div class="flex items-center justify-between gap-2 border-t border-[#d9c8b8] pt-5">
            <div>
              <p class="text-xs font-semibold text-[#756152]">На что смотрели</p>
              <div class="mt-1 text-lg font-bold sm:text-2xl">Срок годности</div>
            </div>
            <span class="rounded-full bg-[#31574a] p-2.5 text-[#f4f7ec] sm:p-3"><UIcon name="i-ph-magnifying-glass" class="block size-5 sm:size-6" /></span>
          </div>
          <div class="grid grid-cols-2 gap-2 text-xs font-semibold text-[#5a4839] sm:text-sm">
            <span class="rounded-lg bg-[#f0e3d3] px-3 py-2">Хранение</span>
            <span class="rounded-lg bg-[#f0e3d3] px-3 py-2">Упаковка</span>
          </div>
        </div>
        <div class="hero-tag absolute bottom-[13%] right-[7%] flex rotate-6 items-center gap-2 rounded-full bg-[#31574a] px-4 py-2 text-sm font-semibold text-[#f4f7ec] shadow-lg">
          <UIcon name="i-ph-map-pin" class="size-4" /> Астрахань
        </div>
      </div>
    </div>
  </header>
</template>

<style scoped>
.hero-art { display: grid; align-items: center; min-height: clamp(19rem, 34vw, 32rem); background: radial-gradient(ellipse at 35% 25%, #fff3df 2%, #e7d2ba 63%, #b89b81 100%); }
.hero-grid { background-image: radial-gradient(#70574733 1px, transparent 1px); background-size: 18px 18px; mask-image: radial-gradient(ellipse at center, transparent 20%, #000 90%); }
.hero-card { box-shadow: 0 15px 0 -7px #9a765b75, 0 32px 40px -19px #4831228a; }
@media (prefers-reduced-motion: no-preference) {
  .hero-card { animation: enter-card .75s cubic-bezier(.2,.75,.2,1) both; }
  .hero-tag { animation: enter-tag .75s .18s cubic-bezier(.2,.75,.2,1) both; }
  @keyframes enter-card { from { opacity: 0; transform: translateY(1.1rem) rotate(-8deg); } to { opacity: 1; transform: translateY(0) rotate(0); } }
  @keyframes enter-tag { from { opacity: 0; transform: translateY(.8rem); } to { opacity: 1; transform: translateY(0); } }
}
</style>
