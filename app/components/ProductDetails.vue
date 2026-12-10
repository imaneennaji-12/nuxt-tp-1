<script setup lang="ts">
defineProps<{
  product: {
    title: string;
    price: number;
    category: string;
    description: string;
    image: string;
    rating?: { rate: number; count: number };
  };
}>();
</script>

<template>
  <div
    class="grid gap-10 rounded-2xl border border-slate-200 bg-white p-6 shadow-sm md:grid-cols-2 md:p-10"
  >
    <div class="flex items-center justify-center rounded-xl bg-white p-4">
      <img
        :src="product.image"
        :alt="product.title"
        class="max-h-96 object-contain"
      />
    </div>
    <div>
      <span
        class="rounded-full bg-indigo-50 px-3 py-1 text-xs font-semibold uppercase tracking-wide text-indigo-700"
      >
        {{ product.category }}
      </span>
      <h1 class="mt-4 text-2xl font-bold text-slate-900 md:text-3xl">
        {{ product.title }}
      </h1>
      <p v-if="product.rating" class="mt-2 text-sm text-amber-500">
        ★ {{ product.rating.rate }}
        <span class="text-slate-400">· {{ product.rating.count }} avis</span>
      </p>
      <p class="mt-4 text-3xl font-extrabold text-slate-900">
        Price - ${{ product.price }}
      </p>
      <p class="mt-1 text-sm text-slate-500">
        Product category : {{ product.category }}
      </p>

      <h2
        class="mt-6 border-b border-slate-200 pb-2 text-sm font-bold text-slate-900"
      >
        Product description :
      </h2>
      <p class="mt-3 text-sm leading-relaxed text-slate-600">
        {{ product.description }}
      </p>

      <button
        class="mt-8 w-full rounded-lg bg-indigo-600 py-3 font-semibold text-white transition hover:bg-indigo-700 sm:w-auto sm:px-10"
      >
        Ajouter au panier
      </button>
    </div>
  </div>
</template>
