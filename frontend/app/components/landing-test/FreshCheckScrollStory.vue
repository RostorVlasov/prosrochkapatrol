<script setup lang="ts">
const mediaPath = '/landing-test/store-story'
const fps = 30
const lastFrame = 299

const chapters = [
  {
    frame: 41,
    title: 'Покупатель замечает просрочку',
    text: 'Смотрит на этикетку и замечает, что срок годности уже прошёл.',
    alt: 'Покупатель держит упаковку хлопьев и смотрит на дату годности.',
    icon: 'i-ph-magnifying-glass',
  },
  {
    frame: 75,
    title: 'Показывает товар участнику FreshCheck',
    text: 'Передаёт упаковку, чтобы участник мог сверить дату на этикетке.',
    alt: 'Покупатель передаёт упаковку участнику FreshCheck в зелёной кофте.',
    icon: 'i-ph-handshake',
  },
  {
    frame: 112,
    title: 'Участник фиксирует находку',
    text: 'Фотографирует этикетку и сам товар, чтобы было понятно, о какой упаковке речь.',
    alt: 'Участник FreshCheck фотографирует этикетку на телефоне.',
    icon: 'i-ph-camera',
  },
  {
    frame: 150,
    title: 'Товар передают сотруднику',
    text: 'Участник объясняет, что заметил, и передаёт упаковку сотруднику магазина.',
    alt: 'Участник передаёт упаковку сотруднику магазина в красном жилете.',
    icon: 'i-ph-handshake',
  },
  {
    frame: 245,
    title: 'Магазин снимает товар с продажи',
    text: 'Сотрудники магазина сами решают вопрос со списанием и утилизацией.',
    alt: 'Сотрудник магазина убирает упаковку в контейнер с надписью «Списание».',
    icon: 'i-ph-package',
  },
  {
    frame: 285,
    title: 'FreshCheck рассказывает о результате',
    text: 'В обзоре проекта можно узнать, какой товар нашли и как на замечание отреагировал магазин.',
    alt: 'После списания товара над сотрудником магазина появляется облачко с улыбкой.',
    icon: 'i-ph-article',
  },
] as const

const region = ref<HTMLElement>()
const video = ref<HTMLVideoElement>()
const source = ref<string>()
const active = ref(0)
const position = ref(0)
const decoded = ref(false)
const stills = ref(false)
const photo = (index: number) => `${mediaPath}/frame-${index + 1}.webp`

let dispose: (() => void) | undefined

onMounted(() => {
  const element = region.value
  const player = video.value
  if (!element || !player) return
  const items = Array.from(element.querySelectorAll('li'))
  const motion = window.matchMedia('(prefers-reduced-motion: reduce)')
  let request: AbortController | undefined
  let mediaUrl: string | undefined
  let failed = false
  let nearStory = false
  let animationFrame = 0

  function clearSource() {
    request?.abort()
    request = undefined
    decoded.value = false
    source.value = undefined
    if (mediaUrl) URL.revokeObjectURL(mediaUrl)
    mediaUrl = undefined
  }

  async function loadVideo() {
    if (request || mediaUrl || motion.matches || failed) return
    const extension = player?.canPlayType('video/mp4; codecs="avc1.640028"') ? 'mp4' : 'webm'
    const controller = new AbortController()
    request = controller
    try {
      // A local URL makes reverse seeking independent of HTTP range support.
      const response = await fetch(`${mediaPath}/scene.${extension}`, { signal: controller.signal })
      if (!response.ok) throw new Error('Scene unavailable')
      const data = await response.blob()
      if (controller.signal.aborted) return
      mediaUrl = URL.createObjectURL(data)
      source.value = mediaUrl
    } catch {
      if (!controller.signal.aborted) showStills()
    } finally {
      if (request === controller) request = undefined
    }
  }

  function showStills() {
    if (motion.matches || (!source.value && !request)) return
    failed = true
    stills.value = true
    clearSource()
  }

  function seek() {
    if (!player || !source.value || player.readyState < 2 || player.seeking || stills.value) return
    const target = (position.value + .2) / fps
    if (Math.abs(player.currentTime - target) > .5 / fps) player.currentTime = target
    else decoded.value = true
  }

  function update() {
    animationFrame = 0
    if (!nearStory || stills.value || items.length !== chapters.length) return
    const focus = innerHeight * .64
    const rows = items.map(item => item.getBoundingClientRect())
    const first = rows[0]!
    const last = rows[rows.length - 1]!
    const stops = [first.top - 48, ...rows.map(row => row.top + row.height / 2), last.bottom]
    const frames = [0, ...chapters.map(chapter => chapter.frame), lastFrame]
    const nextStop = stops.findIndex(stop => stop > focus)
    if (nextStop === 0) position.value = 0
    else if (nextStop === -1) position.value = lastFrame
    else {
      const part = (focus - stops[nextStop - 1]!) / (stops[nextStop]! - stops[nextStop - 1]!)
      const from = frames[nextStop - 1]!
      position.value = Math.round(from + part * (frames[nextStop]! - from))
    }
    let index = 0
    while (index < chapters.length - 1 && focus >= (stops[index + 1]! + stops[index + 2]!) / 2) index++
    active.value = index
    seek()
  }

  function schedule() {
    if (!animationFrame && nearStory && !stills.value) animationFrame = requestAnimationFrame(update)
  }

  function syncMotion() {
    stills.value = motion.matches || failed
    if (stills.value) clearSource()
    else if (nearStory) {
      schedule()
      void loadVideo()
    }
  }

  const observer = new IntersectionObserver(([entry]) => {
    nearStory = Boolean(entry?.isIntersecting)
    if (nearStory) syncMotion()
  }, { rootMargin: '450px 0px' })
  observer.observe(element)
  syncMotion()
  window.addEventListener('scroll', schedule, { passive: true })
  window.addEventListener('resize', schedule)
  motion.addEventListener('change', syncMotion)
  player.addEventListener('loadeddata', seek)
  player.addEventListener('seeked', seek)
  player.addEventListener('error', showStills)
  dispose = () => {
    observer.disconnect()
    cancelAnimationFrame(animationFrame)
    window.removeEventListener('scroll', schedule)
    window.removeEventListener('resize', schedule)
    motion.removeEventListener('change', syncMotion)
    player.removeEventListener('loadeddata', seek)
    player.removeEventListener('seeked', seek)
    player.removeEventListener('error', showStills)
    clearSource()
  }
})

onBeforeUnmount(() => dispose?.())
</script>

<template>
  <section id="store-story" class="mx-auto mb-12 max-w-7xl scroll-mt-6" aria-labelledby="store-story-title">
    <header class="mb-7 max-w-3xl sm:mb-10">
      <h2 id="store-story-title" class="text-[clamp(2.25rem,5vw,4.5rem)] leading-none tracking-[-.065em] text-slate dark:text-white">От полки <span class="text-beige-600 italic dark:text-beige-300">до списания</span></h2>
    </header>
    <div ref="region" class="story-grid" :class="{ 'story-stills': stills }">
      <figure class="story-stage overflow-hidden rounded-[1.5rem] border border-beige-200 bg-[#e3d9cd] dark:border-gray-600" aria-hidden="true">
        <div class="story-media relative aspect-video">
          <img :src="photo(active)" alt="" width="1920" height="1080" loading="lazy" decoding="async" class="absolute inset-0 size-full">
          <video ref="video" :src="source" muted playsinline preload="auto" tabindex="-1" disablepictureinpicture class="pointer-events-none absolute inset-0 size-full" :class="decoded ? 'opacity-100' : 'opacity-0'" />
        </div>
        <div class="h-1 bg-[#d8c7b4]">
          <div class="h-full origin-left bg-[#425e50]" :style="{ transform: `scaleX(${position / lastFrame})` }" />
        </div>
      </figure>
      <ol class="story-chapters" aria-label="Что происходит с товаром">
        <li v-for="(chapter, index) in chapters" :key="chapter.frame" class="story-chapter" :aria-current="!stills && active === index ? 'step' : undefined">
          <div class="chapter-copy w-full rounded-2xl border border-beige-200 bg-beige-50 p-5 dark:border-gray-600 dark:bg-gray-800 sm:p-6">
            <UIcon :name="chapter.icon" class="mb-3 size-6 text-beige-600 dark:text-beige-300" aria-hidden="true" />
            <h3 class="text-xl leading-tight tracking-tight text-slate dark:text-white sm:text-2xl">{{ chapter.title }}</h3>
            <p class="mt-3 leading-relaxed text-beige-800 dark:text-beige-100">{{ chapter.text }}</p>
            <img v-if="stills" :src="photo(index)" :alt="chapter.alt" width="1920" height="1080" loading="lazy" decoding="async" class="mt-4 block h-auto w-full rounded-xl">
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
.story-chapter { min-height: clamp(11rem, 25vh, 16rem); display: flex; align-items: center; }
.chapter-copy { transition: box-shadow .2s ease; }
.story-chapter[aria-current="step"] .chapter-copy { box-shadow: inset 3px 0 var(--color-beige-500); }
.story-stills .story-stage { display: none; }
.story-stills { display: block; }
.story-stills .story-chapters { grid-template-columns: repeat(auto-fit, minmax(min(100%, 19rem), 1fr)); align-items: stretch; }
.story-stills .story-chapter { min-height: 0; align-items: stretch; }
@media (max-width: 780px) {
  .story-grid { display: block; }
  .story-stage { top: .5rem; margin-bottom: 1rem; }
  .story-chapter { min-height: clamp(10.5rem, 24svh, 15rem); }
}
@media (prefers-reduced-motion: reduce) {
  .story-stage { display: none; }
  .story-grid { display: block; }
  .story-chapter { min-height: 0; }
  .chapter-copy { transition: none; }
}
</style>
