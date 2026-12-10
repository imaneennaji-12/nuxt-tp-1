<script setup lang="ts">
definePageMeta({ layout: "product" });

const { data: products, error } = await useFetch<any[]>(
  "https://fakestoreapi.com/products",
);

const search = ref("");
const category = ref("all");

const categories = computed(() => [
  "all",
  ...new Set((products.value ?? []).map((p) => p.category)),
]);

const filtered = computed(() =>
  (products.value ?? []).filter(
    (p) =>
      (category.value === "all" || p.category === category.value) &&
      p.title.toLowerCase().includes(search.value.toLowerCase()),
  ),
);
</script>

<template>
  <div>
    <div class="mb-8">
      <h1 class="text-3xl font-extrabold text-slate-900">Nos produits</h1>
      <p class="mt-1 text-slate-500">
        {{ filtered.length }} article(s) disponible(s)
      </p>
    </div>

    <div
      class="mb-8 flex flex-col gap-4 md:flex-row md:items-center md:justify-between"
    >
      <input
        v-model="search"
        type="text"
        placeholder="Rechercher un produit..."
        class="w-full rounded-lg border border-slate-300 bg-white px-4 py-2 text-sm shadow-sm focus:border-indigo-500 focus:outline-none focus:ring-2 focus:ring-indigo-200 md:w-80"
      />
      <div class="flex flex-wrap gap-2">
        <button
          v-for="c in categories"
          :key="c"
          @click="category = c"
          class="rounded-full px-4 py-1.5 text-sm font-medium capitalize transition"
          :class="
            category === c
              ? 'bg-indigo-600 text-white'
              : 'border border-slate-300 bg-white text-slate-600 hover:bg-slate-100'
          "
        >
          {{ c === "all" ? "Tous" : c }}
        </button>
      </div>
    </div>

    <p v-if="error" class="rounded-lg bg-red-50 p-4 text-red-700">
      Impossible de charger les produits.
    </p>

    <div v-else class="grid grid-cols-1 gap-6 sm:grid-cols-2 lg:grid-cols-4">
      <ProductCard v-for="p in filtered" :key="p.id" :product="p" />
    </div>

    <p
      v-if="!error && filtered.length === 0"
      class="py-20 text-center text-slate-500"
    >
      Aucun produit trouvé.
    </p>
  </div>
</template>
