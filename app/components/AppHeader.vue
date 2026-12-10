<script setup lang="ts">
const route = useRoute();
const links = [
  { to: "/", label: "Accueil" },
  { to: "/products", label: "Produits" },
  { to: "/about", label: "À propos" },
];
const isActive = (to: string) =>
  to === "/" ? route.path === "/" : route.path.startsWith(to);
</script>

<template>
  <header
    class="sticky top-0 z-30 border-b border-slate-200 bg-white/80 backdrop-blur"
  >
    <div
      class="mx-auto flex h-16 max-w-7xl items-center justify-between px-4 sm:px-6"
    >
      <NuxtLink
        to="/"
        class="flex items-center gap-2 text-lg font-bold text-slate-900"
      >
        <span
          class="grid h-8 w-8 place-items-center rounded-lg bg-indigo-600 text-sm text-white"
          >S</span
        >
        ENSAS Store
      </NuxtLink>
      <nav class="flex items-center gap-1 text-sm font-medium">
        <NuxtLink
          v-for="l in links"
          :key="l.to"
          :to="l.to"
          class="rounded-md px-3 py-2 transition"
          :class="
            isActive(l.to)
              ? 'bg-indigo-50 text-indigo-700'
              : 'text-slate-600 hover:bg-slate-100 hover:text-slate-900'
          "
        >
          {{ l.label }}
        </NuxtLink>
      </nav>
    </div>
  </header>
</template>
