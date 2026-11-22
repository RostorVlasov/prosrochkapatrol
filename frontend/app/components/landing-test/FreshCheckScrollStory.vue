<script setup lang="ts">
const chapters = [
  {
    title: 'Покупатель замечает товар',
    text: 'Дата на этикетке уже прошла. Покупатель показывает товар участнику FreshCheck.',
    icon: 'i-ph-magnifying-glass',
  },
  {
    title: 'Участник фиксирует находку',
    text: 'Фотографирует товар и этикетку, чтобы сотрудник магазина мог увидеть, о какой упаковке речь.',
    icon: 'i-ph-camera',
  },
  {
    title: 'Товар передают сотруднику',
    text: 'Участник объясняет, что заметил, и передаёт упаковку сотруднику магазина.',
    icon: 'i-ph-handshake',
  },
  {
    title: 'Товар убирают с продажи',
    text: 'Магазин решает вопрос со списанием и утилизацией. Участники FreshCheck указывают на находку и могут описать результат в обзоре.',
    icon: 'i-ph-package',
  },
]

const region = ref<HTMLElement>()
const progress = ref(0)
const reducedMotion = ref(false)
const stage = computed(() => {
  if (progress.value < .18) return 0
  if (progress.value < .49) return 1
  if (progress.value < .81) return 2
  return 3
})

let cleanup: (() => void) | undefined
onMounted(() => {
  const element = region.value
  if (!element) return
  const first = element.querySelector('li')
  const last = element.querySelector('li:last-child')
  if (!first || !last) return
  const media = window.matchMedia('(prefers-reduced-motion: reduce)')
  let frame = 0
  let visible = false

  function update() {
    frame = 0
    if (media.matches || !visible || !first || !last) return
    const start = first.getBoundingClientRect()
    const end = last.getBoundingClientRect()
    const span = Math.max(1, end.top + end.height * .7 - start.top)
    progress.value = Math.max(0, Math.min(1, (innerHeight * .64 - start.top) / span))
  }

  function schedule() {
    if (visible && !frame && !media.matches) frame = window.requestAnimationFrame(update)
  }

  function syncMotion() {
    reducedMotion.value = media.matches
    if (media.matches) progress.value = 0
    else schedule()
  }

  const observer = new IntersectionObserver(([entry]) => {
    visible = Boolean(entry?.isIntersecting)
    schedule()
  })
  observer.observe(element)
  syncMotion()
  media.addEventListener('change', syncMotion)
  window.addEventListener('scroll', schedule, { passive: true })
  window.addEventListener('resize', schedule)
  cleanup = () => {
    observer.disconnect()
    media.removeEventListener('change', syncMotion)
    window.removeEventListener('scroll', schedule)
    window.removeEventListener('resize', schedule)
    window.cancelAnimationFrame(frame)
  }
})
onBeforeUnmount(() => cleanup?.())
</script>

<template>
  <section id="store-story" class="mx-auto mb-12 max-w-7xl scroll-mt-6" aria-labelledby="store-story-title">
    <header class="mb-7 max-w-3xl sm:mb-10">
      <p class="text-sm font-semibold text-beige-700 dark:text-beige-200">На примере одной упаковки</p>
      <h2 id="store-story-title" class="mt-3 text-[clamp(2.25rem,5vw,4.5rem)] leading-none tracking-[-.065em] text-slate dark:text-white">От полки <span class="text-beige-600 italic dark:text-beige-300">до списания</span></h2>
    </header>
    <div ref="region" class="story-grid">
      <figure class="story-stage overflow-hidden rounded-[1.5rem] border border-beige-200 bg-[#d8bea2] dark:border-gray-600">
        <FreshCheckShopScene :progress="progress" :stage="stage" class="block h-auto w-full" />
        <div class="story-track h-1 bg-[#c7a98b]" aria-hidden="true">
          <div class="h-full origin-left bg-[#425e50]" :style="{ transform: `scaleX(${progress})` }" />
        </div>
      </figure>
      <ol class="story-chapters" aria-label="Что происходит с товаром">
        <li v-for="(chapter, index) in chapters" :key="chapter.title" class="story-chapter">
          <div class="chapter-copy w-full rounded-2xl border border-beige-200 bg-beige-50 p-5 dark:border-gray-600 dark:bg-gray-800 sm:p-6" :class="{ active: !reducedMotion && stage === index }">
            <UIcon :name="chapter.icon" class="mb-3 size-6 text-beige-600 dark:text-beige-300" aria-hidden="true" />
            <h3 class="text-xl leading-tight tracking-tight text-slate dark:text-white sm:text-2xl">{{ chapter.title }}</h3>
            <p class="mt-3 leading-relaxed text-beige-800 dark:text-beige-100">{{ chapter.text }}</p>
          </div>
        </li>
      </ol>
    </div>
  </section>
</template>

<style scoped>
.story-grid { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1.65fr); gap: clamp(1rem, 3vw, 3rem); }
.story-stage { grid-column: 2; grid-row: 1; align-self: start; position: sticky; top: clamp(.75rem, 14vh, 7rem); z-index: 2; }
.story-chapters { grid-column: 1; grid-row: 1; display: grid; gap: 1rem; }
.story-chapter { min-height: clamp(12rem, 30vh, 18rem); display: flex; align-items: center; }
.chapter-copy { transition: box-shadow .2s ease; }
.chapter-copy.active { box-shadow: inset 3px 0 var(--color-beige-500); }
@media (max-width: 780px) {
  .story-grid { display: block; }
  .story-stage { top: .5rem; margin-bottom: 1rem; }
  .story-chapter { min-height: clamp(10.5rem, 26svh, 16rem); }
}
@media (prefers-reduced-motion: reduce) {
  .story-stage { position: relative; top: 0; }
  .story-track { display: none; }
  .story-chapter { min-height: 0; }
  .chapter-copy { transition: none; }
}
</style>
