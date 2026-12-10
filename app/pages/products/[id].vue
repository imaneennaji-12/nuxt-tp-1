<script setup lang="ts">
definePageMeta({ layout: "product" });
const route = useRoute();
const { data: product, error } = await useFetch<any>(
  `https://fakestoreapi.com/products/${route.params.id}`,
);
</script>

<template>
  <div>
    <nav class="mb-6 text-sm text-slate-500">
      <NuxtLink to="/" class="hover:text-indigo-600">Accueil</NuxtLink> /
      <NuxtLink to="/products" class="hover:text-indigo-600">Produits</NuxtLink>
      /
      <span class="text-slate-900">Détails</span>
    </nav>

    <NuxtLink
      to="/products"
      class="mb-6 inline-flex items-center rounded-lg border border-slate-300 bg-white px-4 py-2 text-sm font-medium text-slate-700 transition hover:bg-slate-100"
    >
      ← Back
    </NuxtLink>

    <p v-if="error || !product" class="rounded-lg bg-red-50 p-4 text-red-700">
      Produit introuvable.
    </p>
    <ProductDetails v-else :product="product" />
  </div>
</template>
