# ENSAS Store – TP 1 Nuxt

Mini-boutique en ligne réalisée dans le cadre du **TP 1 – Specialized Platform Development 2** (ENSAS – GIIA).
L'application affiche des produits récupérés depuis l'API publique [FakeStoreAPI](https://fakestoreapi.com) et permet de consulter la fiche détaillée de chacun.

🔗 **Démo en ligne** : https://VOTRE-SITE.netlify.app](https://nuxt-tp-1-wzv7.netlify.app/)
📦 **Code source** : https://github.com/imaneennaji-12/nuxt-tp-1

---

## Objectifs pédagogiques

- Créer un projet **Nuxt** et comprendre sa structure
- Utiliser le **routage automatique** par fichiers (`pages/`) et les **routes dynamiques** (`[id].vue`)
- Factoriser l'interface avec les **layouts** et les **composants**
- Récupérer des données distantes avec **`useFetch`**
- Styliser avec **Tailwind CSS**
- Versionner avec **Git/GitHub** et déployer sur **Netlify**

## Fonctionnalités

- Page d'accueil avec section hero et points forts
- Page « À propos »
- Liste des produits avec **recherche** par titre et **filtre par catégorie**
- Fiche produit : image, titre, prix, catégorie, note et description
- Fil d'Ariane et bouton de retour
- Gestion des erreurs de chargement (API indisponible, produit introuvable)
- Design responsive (mobile, tablette, ordinateur)

## Technologies

| Outil | Rôle |
|---|---|
| [Nuxt](https://nuxt.com) | Framework Vue full-stack (routage, SSR, auto-imports) |
| [Vue 3](https://vuejs.org) | Interface (Composition API, `<script setup>`) |
| [TypeScript](https://www.typescriptlang.org) | Typage du code |
| [Tailwind CSS](https://tailwindcss.nuxtjs.org) | Styles via le module `@nuxtjs/tailwindcss` |
| [FakeStoreAPI](https://fakestoreapi.com) | Source des données produits |
| [Netlify](https://www.netlify.com) | Hébergement et déploiement continu |

## Structure du projet

```
nuxt-tp-1/
├── app/
│   ├── assets/
│   │   └── css/
│   │       └── tailwind.css        # Styles globaux Tailwind
│   ├── components/
│   │   ├── AppHeader.vue           # Barre de navigation
│   │   ├── AppFooter.vue           # Pied de page
│   │   ├── ProductCard.vue         # Carte produit (liste)
│   │   └── ProductDetails.vue      # Fiche détaillée d'un produit
│   ├── layouts/
│   │   ├── default.vue             # Layout de / et /about
│   │   └── Product.vue             # Layout des pages /products/*
│   └── pages/
│       ├── index.vue               # /
│       ├── about.vue               # /about
│       └── products/
│           ├── index.vue           # /products
│           └── [id].vue            # /products/:id
├── public/
├── nuxt.config.ts                  # Configuration Nuxt (module Tailwind, police)
└── package.json
```

> Les dossiers sont dans `app/` car le projet utilise la structure par défaut des versions récentes de Nuxt. Le rôle de chaque dossier est identique à celui décrit dans le TP.

## Fonctionnement

### Routage automatique

Chaque fichier de `pages/` devient une route :

| Fichier | URL |
|---|---|
| `pages/index.vue` | `/` |
| `pages/about.vue` | `/about` |
| `pages/products/index.vue` | `/products` |
| `pages/products/[id].vue` | `/products/3` (route dynamique) |

### Layouts

- **`default`** : appliqué à l'accueil et à « À propos ».
- **`Product`** : appliqué aux pages produits via `definePageMeta({ layout: 'product' })`.

Les deux contiennent `AppHeader`, `AppFooter` et un `<slot />` où s'affiche la page.

### Flux de données

```
/products
  └─ useFetch('https://fakestoreapi.com/products')
       └─ <ProductCard> pour chaque produit
            └─ clic sur « View details »
                 ▼
/products/3
  └─ useRoute().params.id  →  useFetch('https://fakestoreapi.com/products/3')
       └─ <ProductDetails> affiche le produit
```

## Installation et lancement

Prérequis : **Node.js 20+** (Node 22 recommandé) et **npm**.

```bash
# Cloner le dépôt
git clone https://github.com/imaneennaji-12/nuxt-tp-1.git
cd nuxt-tp-1

# Installer les dépendances
npm install

# Lancer le serveur de développement
npm run dev
```

L'application est disponible sur `http://localhost:3000`.

## Scripts disponibles

| Commande | Description |
|---|---|
| `npm run dev` | Serveur de développement avec rechargement à chaud |
| `npm run build` | Build de production |
| `npm run preview` | Prévisualiser le build de production en local |
| `npx nuxt prepare` | Régénérer les types TypeScript (`.nuxt/`) |

## Déploiement sur Netlify

1. Pousser le code sur GitHub.
2. Sur [Netlify](https://app.netlify.com) : **Add new site → Import from Git → GitHub**, puis choisir le dépôt.
3. Paramètres de build :
   - **Build command** : `npm run build`
   - **Publish directory** : `dist`
   - Variable d'environnement (si besoin) : `NODE_VERSION=22`
4. Cliquer sur **Deploy**. Chaque `git push` sur `main` redéclenche un déploiement automatique.

## Auteure

**Imane Ennaji** – ENSAS, filière GIIA
Module : Specialized Platform Development 2

## Licence

Projet réalisé à des fins pédagogiques.
