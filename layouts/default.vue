<template>
  <div>
    <header class="shadow-sm bg-white">
      <nav class="container mx-auto p-4 flex justify-between items-center">
        <NuxtLink to="/" class="font-bold btn">Nuxt Store</NuxtLink>
        <ul class="flex gap-6">
          <li><NuxtLink to="/">Accueil</NuxtLink></li>
          <li><NuxtLink to="/about">À propos</NuxtLink></li>
          <li><NuxtLink to="/products">Produits</NuxtLink></li>
        </ul>
      </nav>
    </header>

    <div class="container mx-auto p-4">
      <slot />
    </div>
  </div>
</template>

<style scoped>
  /* On cible uniquement les liens du menu : le bouton "Nuxt Store" garde son texte blanc */
  nav ul .router-link-exact-active {
    color: #12b488;
  }
</style>
