<template>
  <div>
    <section
      class="bg-gradient-to-br from-indigo-600 via-indigo-700 to-slate-900 text-white"
    >
      <div class="mx-auto max-w-7xl px-4 py-24 text-center sm:px-6">
        <span
          class="rounded-full bg-white/10 px-4 py-1 text-xs font-medium tracking-wide"
        >
          Nouvelle collection
        </span>
        <h1 class="mt-6 text-4xl font-extrabold tracking-tight sm:text-6xl">
          Tout ce qu'il vous faut,<br />au même endroit
        </h1>
        <p class="mx-auto mt-6 max-w-2xl text-lg text-indigo-100">
          Vêtements, bijoux, électronique : découvrez notre sélection de
          produits au meilleur prix.
        </p>
        <NuxtLink
          to="/products"
          class="mt-10 inline-block rounded-lg bg-white px-6 py-3 font-semibold text-indigo-700 shadow-lg transition hover:bg-indigo-50"
        >
          Voir les produits
        </NuxtLink>
      </div>
    </section>

    <section
      class="mx-auto grid max-w-7xl gap-6 px-4 py-16 sm:grid-cols-3 sm:px-6"
    >
      <div
        v-for="f in features"
        :key="f.title"
        class="rounded-xl border border-slate-200 bg-white p-6 shadow-sm"
      >
        <div class="text-2xl">{{ f.icon }}</div>
        <h3 class="mt-3 font-semibold text-slate-900">{{ f.title }}</h3>
        <p class="mt-1 text-sm text-slate-500">{{ f.text }}</p>
      </div>
    </section>
  </div>
</template>

<script setup lang="ts">
const features = [
  {
    icon: "🚚",
    title: "Livraison rapide",
    text: "Recevez vos commandes en 48h partout au Maroc.",
  },
  {
    icon: "🔒",
    title: "Paiement sécurisé",
    text: "Vos transactions sont protégées de bout en bout.",
  },
  {
    icon: "↩️",
    title: "Retours gratuits",
    text: "30 jours pour changer d'avis, sans frais.",
  },
];
</script>
