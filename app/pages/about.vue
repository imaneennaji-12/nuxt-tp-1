<template>
  <div class="mx-auto max-w-3xl px-4 py-16 sm:px-6">
    <h1 class="text-3xl font-extrabold text-slate-900">À propos</h1>
    <p class="mt-4 leading-relaxed text-slate-600">
      Cette application a été réalisée dans le cadre du TP 1 de Specialized
      Platform Development 2 à l'ENSAS. Elle utilise Nuxt 3, Tailwind CSS et
      l'API publique FakeStoreAPI.
    </p>
    <div class="mt-8 flex flex-wrap gap-2">
      <span
        v-for="t in ['Nuxt 3', 'Vue 3', 'Tailwind CSS', 'Netlify']"
        :key="t"
        class="rounded-full bg-indigo-50 px-3 py-1 text-sm font-medium text-indigo-700"
      >
        {{ t }}
      </span>
    </div>
  </div>
</template>
