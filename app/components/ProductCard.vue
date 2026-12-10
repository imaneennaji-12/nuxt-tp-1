<script setup lang="ts">
defineProps<{
  product: {
    id: number;
    title: string;
    image: string;
    price: number;
    category: string;
    rating?: { rate: number; count: number };
  };
}>();
</script>

<template>
  <article
    class="group flex flex-col overflow-hidden rounded-xl border border-slate-200 bg-white shadow-sm transition hover:-translate-y-1 hover:shadow-lg"
  >
    <div class="flex h-56 items-center justify-center bg-white p-6">
      <img
        :src="product.image"
        :alt="product.title"
        class="h-full object-contain transition duration-300 group-hover:scale-105"
      />
    </div>
    <div class="flex flex-1 flex-col border-t border-slate-100 p-4">
      <span
        class="text-xs font-medium uppercase tracking-wide text-indigo-600"
        >{{ product.category }}</span
      >
      <h3
        class="mt-1 line-clamp-2 min-h-[2.5rem] text-sm font-semibold text-slate-900"
      >
        {{ product.title }}
      </h3>
      <div class="mt-2 flex items-center justify-between">
        <span class="text-lg font-bold text-slate-900"
          >${{ product.price }}</span
        >
        <span v-if="product.rating" class="text-xs text-amber-500"
          >★ {{ product.rating.rate }}
          <span class="text-slate-400">({{ product.rating.count }})</span>
        </span>
      </div>
      <NuxtLink
        :to="`/products/${product.id}`"
        class="mt-4 rounded-lg bg-indigo-600 py-2 text-center text-sm font-semibold text-white transition hover:bg-indigo-700"
      >
        View details
      </NuxtLink>
    </div>
  </article>
</template>
