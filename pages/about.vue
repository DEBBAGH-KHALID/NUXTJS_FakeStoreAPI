<template>
  <div>
    <section class="card p-10">
      <h1 class="text-4xl font-bold mb-6">À propos</h1>
      <p class="text-gray-600 text-lg mb-4">
        Ce projet est réalisé dans le cadre du TP 1 de Nuxt 3 du module
        <span class="font-semibold">Specialized Platform Development - 2</span>
        (ENSAS - GIIA).
      </p>
      <p class="text-gray-600 text-lg mb-4">
        L'application utilise le routage par fichiers de Nuxt, deux layouts
        (<code>default</code> et <code>product</code>) ainsi que des composants
        réutilisables pour afficher les produits de
        <a href="https://fakestoreapi.com" target="_blank" rel="noopener" class="text-[#12b488] underline">
          Fake Store API
        </a>.
      </p>
      <ul class="list-disc list-inside text-gray-600 text-lg space-y-2">
        <li>Nuxt 3 (Vue 3 + Composition API)</li>
        <li>Tailwind CSS</li>
        <li>useFetch / useRoute / definePageMeta</li>
        <li>Déploiement sur Netlify</li>
      </ul>
    </section>
  </div>
</template>
