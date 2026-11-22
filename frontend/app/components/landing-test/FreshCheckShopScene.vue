<script setup lang="ts">
const props = defineProps<{ progress: number, stage: number }>()
const id = useId()
const offset = computed(() => {
  const timing = [0, .3, .64, .87, 1]
  const points = [[151, 286], [406, 289], [641, 285], [778, 316], [778, 389]]
  const segment = Math.min(3, timing.findLastIndex(at => at <= props.progress))
  const t = (props.progress - timing[segment]!) / (timing[segment + 1]! - timing[segment]!)
  const [fromX, fromY] = points[segment]!
  const [toX, toY] = points[segment + 1]!
  return `translate(${fromX! + (toX! - fromX!) * t} ${fromY! + (toY! - fromY!) * t - Math.sin(Math.PI * t) * 24})`
})
</script>

<template>
  <svg viewBox="0 0 880 480" role="img" aria-label="Товар переходил от покупателя к участнику проекта, затем к сотруднику магазина в красном жилете" xmlns="http://www.w3.org/2000/svg">
    <defs>
      <linearGradient :id="`${id}-wall`" x1="0" x2="1" y1="0" y2="1"><stop stop-color="#f4e4cb"/><stop offset="1" stop-color="#d8bea2"/></linearGradient>
      <linearGradient :id="`${id}-floor`" x1="0" x2="0" y1="0" y2="1"><stop stop-color="#ba9e83"/><stop offset="1" stop-color="#e5cdb0"/></linearGradient>
      <pattern :id="`${id}-grid`" width="36" height="36" patternUnits="userSpaceOnUse"><path d="M0 36V0h36" fill="none" stroke="#765742" stroke-opacity=".095"/></pattern>
      <pattern :id="`${id}-stock`" width="45" height="60" patternUnits="userSpaceOnUse"><rect x="2" y="10" width="36" height="47" rx="7" fill="#cf9d73"/><path d="M16 14h9v39h-9z" fill="#f0d4a4"/><path d="M2 39h36v8H2z" fill="#b97a58" opacity=".55"/></pattern>
      <g :id="`${id}-legs`"><path d="M-55 2v92M-11 2v92" stroke="currentColor" stroke-width="33" stroke-linecap="round"/><path d="M-63 99h24m16 0H1" stroke="#312c2c" stroke-width="18" stroke-linecap="round"/></g>
      <g :id="`${id}-head`"><ellipse cy="0" rx="36" ry="40" fill="currentColor"/><path d="M-37 3c-8-38 25-55 55-43 14 6 21 21 19 32C22-24 2-22-7-31c-10 16-21 14-30 34Z" fill="#49322a"/><path d="M-10 3h.2M12 3h.2" stroke="#392b2b" stroke-width="5" stroke-linecap="round"/></g>
      <g :id="`${id}-bubble`" fill="#fff6e7"><rect x="-47" y="-35" width="94" height="68" rx="33"/><path d="M-19 23-30 44l32-19Z"/></g>
    </defs>
    <path :fill="`url(#${id}-wall)`" d="M0 0h880v480H0z"/>
    <path :fill="`url(#${id}-grid)`" d="M0 0h880v370H0z"/>
    <path :fill="`url(#${id}-floor)`" d="M0 360h880v120H0z"/>
    <path d="M0 360h880M0 428h880M92 480l136-120m138 120 55-120m192 120-45-120m292 120-154-120" stroke="#95785f" opacity=".28" fill="none"/>
    <rect x="39" y="90" width="302" height="223" rx="15" fill="#a88363" />
    <rect x="49" y="99" width="282" height="201" rx="11" fill="#b99271" />
    <path :fill="`url(#${id}-stock)`" d="M60 119h256v180H60z" />
    <path d="M43 178h294M43 238h294M43 298h294" stroke="#eac5a1" stroke-width="10" />
    <path d="M517 123h314v229H517z" fill="#f2d8b8" opacity=".53" />
    <rect x="525" y="105" width="299" height="58" rx="16" fill="#425e50" />
    <text x="674" y="142" text-anchor="middle" fill="#fff6e7" font-size="22" font-weight="800" letter-spacing="3">FRESHCHECK</text>
    <rect x="676" y="316" width="161" height="104" rx="14" fill="#586d60"/>
    <path d="M684 319h144" stroke="#8ea699" stroke-width="13" stroke-linecap="round"/>
    <rect x="731" y="279" width="55" height="28" rx="6" fill="#333e37"/>
    <rect x="738" y="282" width="40" height="19" rx="3" fill="#aac0ad"/>
    <g transform="translate(130 187)">
      <ellipse cx="28" cy="238" rx="84" ry="12" fill="#6a4c3738"/>
      <use :href="`#${id}-legs`" x="66" y="130" color="#3c4851" />
      <rect x="-16" y="44" width="100" height="120" rx="30" fill="#f6e6ce"/>
      <path d="M32 52v100" stroke="#b89b80" stroke-width="4"/>
      <use :href="`#${id}-head`" x="32" y="9" color="#c38c67" />
      <path class="arm arm-left" d="m70 71 22 29 39 9" stroke="#f6e6ce" stroke-width="22" fill="none" stroke-linecap="round" stroke-linejoin="round" />
      <circle class="hand hand-left" cx="134" cy="111" r="11" fill="#c38c67" />
    </g>
    <g transform="translate(351 187)">
      <ellipse cx="29" cy="238" rx="84" ry="12" fill="#6a4c3738"/>
      <use :href="`#${id}-legs`" x="66" y="130" color="#535258" />
      <rect x="-15" y="44" width="100" height="120" rx="30" fill="#456658"/>
      <path d="M27 57v24m15-24v24" stroke="#c8d3b9" stroke-width="4" stroke-linecap="round"/>
      <use :href="`#${id}-head`" x="33" y="9" color="#dea780" />
      <path class="arm arm-middle" d="M0 71-28 101-66 105m134-34 23 30 37 5" stroke="#456658" stroke-width="22" fill="none" stroke-linecap="round" stroke-linejoin="round" />
      <circle cx="-66" cy="105" r="10" fill="#dea780"/><circle cx="130" cy="106" r="10" fill="#dea780" />
    </g>
    <g transform="translate(571 187)">
      <ellipse cx="29" cy="238" rx="84" ry="12" fill="#6a4c3738"/>
      <use :href="`#${id}-legs`" x="66" y="130" color="#434550" />
      <rect x="-15" y="44" width="100" height="120" rx="30" fill="#364650"/>
      <path d="M2 53h65l9 23v82H-7V78Z" fill="#a92f34"/><path d="M34 57v98" stroke="#76292e" stroke-width="5"/><path d="M44 74h18v10H44z" fill="#ffebe1"/>
      <use :href="`#${id}-head`" x="33" y="9" color="#9d634a" />
      <path class="arm arm-right" d="M0 75-25 101-55 104m122-30 30 20 35 10" stroke="#364650" stroke-width="22" fill="none" stroke-linecap="round" stroke-linejoin="round" />
      <circle cx="-57" cy="104" r="10" fill="#9d634a"/><circle cx="133" cy="105" r="10" fill="#9d634a"/>
    </g>
    <g transform="translate(778 359)">
      <path d="M-40 2h80l-6 68h-68Z" fill="#3c584a"/><path d="M-41 2h82" stroke="#283e33" stroke-width="10" stroke-linecap="round"/>
      <path d="M-8 28h16v20h-16zM-12 25h24m-15-4h6" stroke="#a4bcaa" stroke-width="2" fill="none" stroke-linejoin="round" stroke-linecap="round"/>
    </g>
    <g :transform="offset" :opacity="progress > .94 ? Math.max(0, 1 - (progress - .94) / .05) : 1">
      <rect x="-24" y="-27" width="48" height="54" rx="6" fill="#a96b3f" stroke="#8a5434" stroke-width="2" />
      <rect x="-17" y="-20" width="34" height="38" rx="3" fill="#f6e4c1" />
      <path d="M-10-9h20m-20 6h20m-20 9h12" stroke="#7a5136" stroke-width="2" stroke-linecap="round"/>
    </g>
    <g v-if="progress > .91 && progress < .995" transform="translate(778 344)" :opacity="Math.sin((progress - .91) / .085 * Math.PI)">
      <path d="M-12-4l-11-16M0-10v-22m12 27 12-16" stroke="#fff0ca" stroke-width="4" stroke-linecap="round" />
    </g>
    <g v-for="(emotion, index) in ['surprise', 'question', 'smile']" :key="emotion" :transform="`translate(${[162,384,604][index]} 115)`" class="mood" :class="{ shown: stage === [0,1,3][index] }">
      <use :href="`#${id}-bubble`" />
      <circle cy="-1" r="23" :fill="index === 2 ? '#cee0b8' : '#f2bf73'" />
      <path d="M-7-5h.1m14 0h.1" stroke="#3c352d" stroke-linecap="round" stroke-width="3.5" />
      <circle v-if="index === 0" cy="6" r="4" fill="#3c352d"/>
      <path v-else :d="index === 2 ? 'M-7 5q7 10 14 0' : 'M-6 9q6-7 12 0'" stroke="#3c352d" stroke-linecap="round" stroke-width="2.5" fill="none"/>
    </g>
  </svg>
</template>

<style scoped>
.mood { opacity: 0; transition: opacity .22s ease-out; }
.mood.shown { opacity: 1; }
@media (prefers-reduced-motion: reduce) { .mood { transition: none; } }
</style>
