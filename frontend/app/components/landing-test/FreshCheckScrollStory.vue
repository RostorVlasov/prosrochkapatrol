<script setup lang="ts">
const poster = '/landing-test/monitoring-poster.webp'
const clipBase = '/landing-test/monitoring-scroll'

const chapters = [
  {
    title: 'Смотрели на товар и этикетку',
    text: 'Заходили в магазин как покупатели. Смотрели на срок годности, состояние упаковки и условия хранения.',
    icon: 'i-ph-magnifying-glass',
  },
  {
    title: 'Фиксировали, что заметили',
    text: 'Делали фото этикетки и товара, чтобы было понятно, о чём речь. Показывали находки сотрудникам магазина.',
    icon: 'i-ph-camera',
  },
  {
    title: 'Публиковали результаты',
    text: 'В обзорах рассказывали, что увидели и как отреагировали сотрудники. Архив остался доступен на сайте.',
    icon: 'i-ph-notebook',
  },
]

const story = ref<HTMLElement>()
const film = ref<HTMLVideoElement>()
const source = ref<string>()
const videoVisible = ref(false)
const active = ref(-1)
const chapterElements = new Map<number, HTMLElement>()

function bindChapter(index: number, element: unknown) {
  if (element instanceof HTMLElement) chapterElements.set(index, element)
  else chapterElements.delete(index)
}

onMounted(() => {
  if (!story.value || !film.value) return

  const region = story.value
  const video = film.value
  const motion = window.matchMedia('(prefers-reduced-motion: reduce)')
  let frame = 0
  let targetTime = 0
  let visible = false
  let download: AbortController | undefined

  function seek() {
    if (motion.matches || video.readyState < 2 || !Number.isFinite(video.duration) || video.seeking) return
    if (Math.abs(video.currentTime - targetTime) >= 1 / 30) video.currentTime = targetTime
    else videoVisible.value = true
  }

  function update() {
    frame = 0
    if (!visible || motion.matches) return
    const first = chapterElements.get(0)?.getBoundingClientRect()
    const last = chapterElements.get(chapters.length - 1)?.getBoundingClientRect()
    if (!first || !last) return

    const anchor = window.innerHeight * 0.64
    const span = Math.max(1, last.top + last.height * 0.65 - first.top)
    const progress = Math.min(1, Math.max(0, (anchor - first.top) / span))
    active.value = Math.min(chapters.length - 1, Math.floor(progress * chapters.length))
    region.style.setProperty('--story-progress', String(progress))
    if (Number.isFinite(video.duration)) targetTime = progress * Math.max(0, video.duration - 1 / 15)
    seek()
  }

  function schedule() {
    if (!frame && visible && !motion.matches) frame = window.requestAnimationFrame(update)
  }

  async function loadClip() {
    if (source.value || download) return
    const format = video.canPlayType('video/mp4; codecs="avc1.64001f"') ? 'mp4' : 'webm'
    const controller = new AbortController()
    download = controller
    try {
      // A local media URL also supports seeking when the server sends the file without byte ranges.
      const response = await fetch(`${clipBase}.${format}`, { signal: controller.signal })
      if (!response.ok) return
      const blob = await response.blob()
      if (!controller.signal.aborted) source.value = URL.createObjectURL(blob)
    } catch {
      // Keep the poster if the clip is unavailable.
    } finally {
      if (download === controller) download = undefined
    }
  }

  function clearClip() {
    download?.abort()
    download = undefined
    if (source.value) URL.revokeObjectURL(source.value)
    source.value = undefined
  }

  function syncMotion() {
    if (motion.matches) {
      videoVisible.value = false
      active.value = -1
      clearClip()
    } else if (visible) {
      void loadClip()
      schedule()
    }
  }

  const observer = new IntersectionObserver(([entry]) => {
    visible = Boolean(entry?.isIntersecting)
    if (visible) syncMotion()
  }, { rootMargin: '350px 0px' })
  observer.observe(region)
  window.addEventListener('scroll', schedule, { passive: true })
  window.addEventListener('resize', schedule)
  motion.addEventListener('change', syncMotion)
  video.addEventListener('loadeddata', schedule)
  video.addEventListener('seeked', seek)

  onBeforeUnmount(() => {
    observer.disconnect()
    clearClip()
    window.cancelAnimationFrame(frame)
    window.removeEventListener('scroll', schedule)
    window.removeEventListener('resize', schedule)
    motion.removeEventListener('change', syncMotion)
    video.removeEventListener('loadeddata', schedule)
    video.removeEventListener('seeked', seek)
  })
})
</script>

<template>
  <section id="how-it-worked" class="story" aria-labelledby="monitoring-title">
    <header class="mb-7 max-w-3xl sm:mb-10">
      <p class="text-sm font-semibold text-beige-700 dark:text-beige-200">Как проходил мониторинг</p>
      <h2 id="monitoring-title" class="story-title mt-3 text-slate dark:text-white">От полки <span class="italic text-beige-600 dark:text-beige-300">до обзора</span></h2>
      <p class="mt-4 leading-relaxed text-beige-800 dark:text-beige-100">Что делали участники FreshCheck во время выездов в магазины до приостановки мониторинга.</p>
    </header>

    <div ref="story" class="story-grid">
      <figure class="story-stage overflow-hidden rounded-[1.4rem] border border-beige-200 bg-[#a28a78] dark:border-gray-600" aria-label="Иллюстрация проверки маркировки товара">
        <img :src="poster" width="640" height="512" alt="" loading="lazy" decoding="async">
        <video ref="film" :src="source" :poster="poster" :class="{ 'is-ready': videoVisible }" muted playsinline preload="auto" disablepictureinpicture aria-hidden="true" />
        <figcaption class="stage-caption text-xs font-semibold text-beige-50">Демонстрационная сцена</figcaption>
        <div class="stage-progress" aria-hidden="true"><span /></div>
      </figure>
      <ol class="story-chapters">
        <li v-for="(chapter, index) in chapters" :key="chapter.title" :ref="(element) => bindChapter(index, element)" class="story-chapter">
          <div class="chapter-copy rounded-2xl border border-beige-200 bg-beige-50 p-5 dark:border-gray-600 dark:bg-gray-800 sm:p-7" :class="{ 'chapter-active': active === index }">
            <UIcon :name="chapter.icon" class="mb-3 size-6 text-beige-600 dark:text-beige-300" aria-hidden="true" />
            <h3 class="text-xl font-black leading-tight tracking-tight text-slate dark:text-white sm:text-2xl">{{ chapter.title }}</h3>
            <p class="mt-3 leading-relaxed text-beige-800 dark:text-beige-100">{{ chapter.text }}</p>
            <NuxtLink v-if="index === chapters.length - 1" to="/product-review" class="mt-4 inline-block text-sm font-bold text-beige-700 underline underline-offset-4 dark:text-beige-200">Открыть обзоры</NuxtLink>
          </div>
        </li>
      </ol>
    </div>
  </section>
</template>

<style scoped>
.story { margin-top: clamp(3.75rem, 8vw, 7rem); scroll-margin-top: 1rem; }
.story-title { font-size: clamp(2.4rem, 5.4vw, 5rem); letter-spacing: -.073em; line-height: .98; }
.story-grid { display: grid; grid-template-columns: minmax(0, 1fr) minmax(0, 1.15fr); gap: clamp(1rem, 3vw, 3.5rem); }
.story-stage { grid-column: 2; grid-row: 1; position: sticky; top: clamp(.75rem, 8vh, 5rem); align-self: start; isolation: isolate; aspect-ratio: 5 / 4; }
.story-stage img, .story-stage video { position: absolute; inset: 0; width: 100%; height: 100%; object-fit: cover; }
.story-stage video { opacity: 0; }
.story-stage video.is-ready { opacity: 1; }
.stage-caption { position: absolute; bottom: .85rem; left: .9rem; padding: .4rem .65rem; border-radius: 999px; background: #282019df; }
.stage-progress { position: absolute; inset: auto 0 0; height: 3px; background: #251b1544; }
.stage-progress span { display: block; width: 100%; height: 100%; transform: scaleX(var(--story-progress, 0)); transform-origin: left; background: #f5e4d0; }
.story-chapters { grid-column: 1; grid-row: 1; display: grid; gap: 1rem; }
.story-chapter { min-height: clamp(14rem, 33vh, 22rem); display: flex; align-items: center; }
.chapter-copy { width: 100%; transition: border-color .25s, box-shadow .25s; }
.chapter-copy.chapter-active { border-color: var(--color-beige-500); box-shadow: inset 3px 0 var(--color-beige-500); }
@media (max-width: 760px) {
  .story-grid { display: block; }
  .story-stage { top: .5rem; z-index: 2; margin-bottom: 1rem; aspect-ratio: 1.55; max-height: 42svh; }
  .story-chapter { min-height: 0; }
}
@media (prefers-reduced-motion: reduce) {
  .story-stage { position: relative; top: 0; }
  .stage-progress, .story-stage video { display: none; }
  .chapter-copy { transition: none; }
}
</style>
