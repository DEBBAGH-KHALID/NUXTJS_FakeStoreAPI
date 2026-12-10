<template>
  <div>
    <header class="bg-[#12b488] text-white shadow-sm">
      <nav class="container mx-auto p-4 flex justify-between items-center">
        <NuxtLink to="/" class="font-bold">Nuxt Store</NuxtLink>
        <ul class="flex gap-6">
          <li><NuxtLink to="/">Accueil</NuxtLink></li>
          <li><NuxtLink to="/products">Tous les produits</NuxtLink></li>
        </ul>
      </nav>
    </header>

    <div class="container mx-auto p-4">
      <slot />
    </div>
  </div>
</template>

<style scoped>
  .router-link-exact-active {
    font-weight: 700;
    text-decoration: underline;
  }
</style>
