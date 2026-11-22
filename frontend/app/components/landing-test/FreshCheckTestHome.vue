<script setup lang="ts">
import { TELEGRAM_FOUNDER } from '~/data/social'

const resources = [
  {
    title: 'Обзоры магазинов',
    description: 'Результаты прошлых визитов с фотографиями и пояснениями.',
    link: '/product-review',
    icon: 'i-ph-storefront',
  },
  {
    title: 'Документы проекта',
    description: 'Как устроен FreshCheck и по каким правилам мы работаем.',
    link: '/docs',
    icon: 'i-ph-file-text',
  },
  {
    title: 'Публикации',
    description: 'Новости проекта и материалы о правах покупателей.',
    link: '/news',
    icon: 'i-ph-newspaper',
  },
]
</script>

<template>
  <div class="test-home mx-auto max-w-[90rem] bg-beige-50/90 px-4 dark:bg-gray-900/90 pb-16 pt-5 sm:px-8 sm:pt-8 lg:px-10 xl:px-14">
    <section class="hero rounded-[1.75rem] border border-beige-200 bg-beige-50 dark:border-gray-600 dark:bg-gray-800" aria-labelledby="test-title">
      <div class="hero-copy">
        <div class="flex items-center gap-2 text-sm font-semibold text-beige-700 dark:text-beige-200">
          <UIcon name="i-ph-map-pin" class="size-4" aria-hidden="true" />
          Гражданская инициатива · Астрахань
        </div>
        <h1 id="test-title" class="hero-title mt-5 text-slate dark:text-white">
          Что такое<br> <span class="italic text-beige-600 dark:text-beige-300">FreshCheck?</span>
        </h1>
        <p class="mt-5 max-w-[31rem] text-base leading-relaxed text-beige-800 dark:text-beige-100 sm:text-lg">
          Мы жители Астрахани. Проводили общественный мониторинг магазинов, а сейчас помогаем покупателям
          разобраться, куда обратиться, если с покупкой что-то пошло не так.
        </p>
        <div class="mt-7 flex flex-wrap gap-3">
          <UButton :to="TELEGRAM_FOUNDER" target="_blank" rel="noopener noreferrer" label="Помощь с обращением" icon="i-ph-chat-circle-dots" color="neutral" size="lg" class="rounded-xl px-4 py-3" />
          <a href="#how-it-worked" class="inline-flex items-center gap-2 rounded-xl border border-beige-300 bg-beige-50 px-4 py-3 text-sm font-semibold text-beige-800 transition-colors hover:bg-beige-100 dark:border-gray-500 dark:bg-gray-800 dark:text-beige-100 dark:hover:bg-gray-700">
            <UIcon name="i-ph-list-magnifying-glass" class="size-5" aria-hidden="true" />
            Как это работало
          </a>
        </div>
      </div>
      <figure class="hero-figure relative isolate overflow-hidden rounded-[1.35rem] bg-[#a28a78]">
        <img src="/landing-test/monitoring-poster.webp" width="640" height="512" alt="Демонстрационная упаковка товара с датой годности на этикетке" fetchpriority="high" class="h-full w-full object-cover">
        <figcaption class="absolute bottom-3 left-3 rounded-full bg-[#282019]/85 px-3 py-1.5 text-xs font-semibold text-beige-50 sm:bottom-4 sm:left-4">
          Пример упаковки
        </figcaption>
      </figure>
    </section>

    <section class="mt-5 grid gap-x-8 gap-y-2 rounded-2xl border border-beige-200 bg-beige-100/80 px-5 py-5 dark:border-gray-600 dark:bg-gray-800 sm:px-7 md:grid-cols-[minmax(0,1fr)_minmax(0,2fr)] md:items-center" aria-labelledby="test-status">
      <h2 id="test-status" class="flex items-start gap-2.5 text-base font-bold text-beige-900 dark:text-beige-100">
        <UIcon name="i-ph-chat-circle-text" class="mt-0.5 size-5 shrink-0 text-beige-600 dark:text-beige-300" aria-hidden="true" />
        Чем помогаем сейчас
      </h2>
      <p class="text-sm leading-relaxed text-beige-800 dark:text-beige-100">
        В Telegram подскажем, куда написать по поводу просроченного товара и какие фотографии добавить к обращению.
      </p>
    </section>

    <FreshCheckScrollStory />

    <section class="section-space grid gap-8 border-t border-beige-200 pt-10 dark:border-gray-600 lg:grid-cols-[1fr_1fr] lg:items-center lg:gap-12" aria-labelledby="test-team">
      <div>
        <p class="section-label">Люди проекта</p>
        <h2 id="test-team" class="section-title mt-3">Кто стоит за <span>FreshCheck</span></h2>
        <p class="mt-4 max-w-xl leading-relaxed text-beige-800 dark:text-beige-100">
          FreshCheck запустили жители Астрахани. Участники проекта работают добровольно. Мы можем поделиться замечаниями с магазином и помочь составить обращение, а официальные проверки проводят надзорные органы.
        </p>
      </div>
      <div class="rounded-2xl border border-beige-200 bg-beige-50 p-5 dark:border-gray-600 dark:bg-gray-800 sm:p-6">
        <div class="badge-pair mx-auto mb-5 flex w-full max-w-[15.5rem] flex-col gap-1">
          <img src="/landing-test/badge-participant.webp" alt="Бейдж участника FreshCheck с номером P07-AST" width="640" height="230" loading="lazy" decoding="async" class="badge-image self-start">
          <img src="/landing-test/badge-founder.webp" alt="Бейдж основателя FreshCheck с номером P01-ASTR" width="640" height="230" loading="lazy" decoding="async" class="badge-image self-end">
        </div>
        <h3 class="text-lg font-bold text-slate dark:text-white">Бейджи участников</h3>
        <p class="mt-2 text-sm leading-relaxed text-beige-800 dark:text-beige-100">По номеру на бейдже можно проверить, действительно ли человек участвует в проекте.</p>
        <NuxtLink to="/badges" class="small-link mt-3 inline-block">Проверить номер бейджа</NuxtLink>
      </div>
    </section>

    <section class="section-space border-t border-beige-200 pt-10 dark:border-gray-600" aria-labelledby="test-resources">
      <p class="section-label">Материалы FreshCheck</p>
      <h2 id="test-resources" class="section-title mt-3">Что можно <span>посмотреть</span></h2>
      <div class="mt-6 grid gap-3 sm:grid-cols-3">
        <NuxtLink v-for="resource in resources" :key="resource.link" :to="resource.link" class="resource-card rounded-2xl border border-beige-200 bg-beige-50 p-5 transition-colors hover:border-beige-400 hover:bg-beige-100 dark:border-gray-600 dark:bg-gray-800 dark:hover:border-beige-400 dark:hover:bg-gray-700">
          <UIcon :name="resource.icon" class="mb-4 size-6 text-beige-600 dark:text-beige-300" aria-hidden="true" />
          <h3 class="text-base font-bold text-slate dark:text-white">{{ resource.title }}</h3>
          <p class="mt-2 text-sm leading-relaxed text-beige-800 dark:text-beige-100">{{ resource.description }}</p>
        </NuxtLink>
      </div>
    </section>

    <section class="section-space flex flex-wrap items-center justify-between gap-6 rounded-[1.5rem] bg-surface-base px-5 py-7 text-beige-50 sm:px-8 lg:px-10 lg:py-10" aria-labelledby="test-contact">
      <div class="max-w-xl">
        <h2 id="test-contact" class="text-2xl font-black tracking-tight sm:text-3xl">Нужна помощь с обращением?</h2>
        <p class="mt-2 leading-relaxed text-beige-100">Расскажи, что произошло. Подскажем, куда обратиться и что указать в обращении.</p>
      </div>
      <UButton :to="TELEGRAM_FOUNDER" target="_blank" rel="noopener noreferrer" icon="i-ph-telegram-logo" label="Написать в Telegram" color="neutral" variant="outline" size="lg" class="rounded-xl px-4 py-3 text-white ring-beige-300/60 hover:bg-white/10" />
    </section>
  </div>
</template>

<style scoped>
.hero { display: grid; grid-template-columns: minmax(0, 1.15fr) minmax(0, 1fr); padding: 0.75rem; gap: 0.75rem; }
.hero-copy { align-self: center; padding: clamp(1.25rem, 3.5vw, 4rem); }
.hero-title { font-size: clamp(2.65rem, 5.5vw, 6rem); letter-spacing: -.078em; line-height: .98; }
.hero-figure { min-height: 25rem; }
.hero-figure img { position: absolute; inset: 0; }
.section-space { margin-top: clamp(3.75rem, 8vw, 7.5rem); }
.section-label { color: var(--color-beige-700); font-size: .875rem; font-weight: 600; }
.section-title { color: var(--color-slate); font-size: clamp(2rem, 4vw, 4rem); letter-spacing: -.06em; line-height: 1; }
.section-title span { color: var(--color-beige-600); font-style: italic; }
.small-link { color: var(--color-beige-700); text-decoration: underline; text-underline-offset: 3px; font-size: .875rem; font-weight: 700; }
:global(.dark) .section-label, :global(.dark) .small-link { color: var(--color-beige-200); }
:global(.dark) .section-title { color: white; }
:global(.dark) .section-title span { color: var(--color-beige-300); }
.badge-image { width: 85%; border-radius: .5rem; box-shadow: 0 3px 0 #383736, 0 7px 12px #29211a2b; }
.badge-image:first-child { transform: rotate(-5deg); }
.badge-image:last-child { transform: rotate(4deg); }
@media (max-width: 820px) {
  .hero { grid-template-columns: minmax(0, 1fr); }
  .hero-figure { min-height: 0; aspect-ratio: 1.3; }
}
@media (prefers-reduced-motion: reduce) {
  .test-home :deep(*) { scroll-behavior: auto; transition: none; }
}
</style>
