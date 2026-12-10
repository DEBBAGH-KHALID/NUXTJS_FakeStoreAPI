<template>
  <div>
    <section class="card text-center p-12">
      <h1 class="text-4xl font-bold mb-4">Bienvenue sur Nuxt Store</h1>
      <p class="text-gray-600 text-lg mb-8 max-w-2xl mx-auto">
        Une boutique de démonstration construite avec Nuxt 3, Tailwind CSS et
        l'API <span class="font-semibold">Fake Store API</span>.
      </p>
      <NuxtLink to="/products" class="btn">Découvrir les produits</NuxtLink>
    </section>

    <section class="grid grid-cols-1 md:grid-cols-3 gap-5 mt-6">
      <div class="card p-6">
        <h2 class="font-bold text-xl mb-2">Catalogue</h2>
        <p class="text-gray-600">
          Parcourez les produits récupérés depuis fakestoreapi.com et filtrez
          selon vos envies.
        </p>
      </div>
      <div class="card p-6">
        <h2 class="font-bold text-xl mb-2">Détails</h2>
        <p class="text-gray-600">
          Cliquez sur « View details » pour consulter la description, le prix
          et la catégorie d'un produit.
        </p>
      </div>
      <div class="card p-6">
        <h2 class="font-bold text-xl mb-2">Nuxt 3</h2>
        <p class="text-gray-600">
          Routage automatique, layouts et useFetch : les fonctionnalités
          essentielles de Nuxt sont mises en pratique.
        </p>
      </div>
    </section>
  </div>
</template>
