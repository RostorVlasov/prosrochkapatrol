<template>
  <section
    role="status"
    aria-label="Статус работы FreshCheck"
    class="border-b border-amber-200 bg-[#fff8ec] px-4 py-2 text-[#55432c] dark:border-amber-900/50 dark:bg-[#29251e] dark:text-amber-50 sm:px-5"
  >
    <div class="mx-auto flex max-w-7xl flex-col gap-1 lg:flex-row lg:items-center lg:gap-4">
      <div class="flex shrink-0 items-center gap-2">
        <AppIcon name="informationCircle" class="size-4 shrink-0 text-amber-700 dark:text-amber-300" />
        <p class="text-xs font-bold leading-snug sm:text-sm">
          Деятельность FreshCheck временно приостановлена
        </p>
      </div>
      <div class="flex min-w-0 flex-1 flex-wrap items-center gap-x-3 gap-y-1 pl-6 text-xs leading-snug lg:pl-0">
        <p class="text-[#735a3b] dark:text-amber-100/80">
          Сейчас не проводим мониторинг и не принимаем обращения через сайт.
          Продолжаем помогать с подготовкой обращений.
        </p>
        <a
          href="https://freshcheckastra.ru/docs/#contacts"
          class="shrink-0 whitespace-nowrap font-semibold text-amber-900 underline underline-offset-2 hover:no-underline dark:text-amber-200"
        >
          Связаться с нами
        </a>
      </div>
    </div>
  </section>
</template>
