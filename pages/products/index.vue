<template>
  <div>
    <h1 class="text-3xl font-bold mb-6">Nos produits</h1>

    <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5">
      <!-- NUXT enregistre automatiquement les composants du dossier components/ -->
      <ProductCard
        v-for="product in products"
        :key="product.id"
        :product="product"
      />
    </div>
  </div>
</template>

<script setup>
  // Utilise le layout Product.vue pour toutes les pages du dossier products/
  definePageMeta({
    layout: 'product'
  })

  // Récupération des produits depuis fakestoreapi.com
  const { data: products } = await useFetch('https://fakestoreapi.com/products')
</script>

<style scoped>
  p {
    margin: 20px 0;
  }

  h2 {
    margin-bottom: 20px;
    font-size: 32px;
  }
</style>
