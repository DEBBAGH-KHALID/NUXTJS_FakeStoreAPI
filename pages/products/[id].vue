<template>
  <div>
    <ProductDetails :product="product" />
  </div>
</template>

<script setup>
  // Récupération de l'id depuis l'URL (/products/:id)
  const route = useRoute()

  // Utilise le layout Product.vue pour toutes les pages du dossier products/
  definePageMeta({
    layout: 'product'
  })

  // La clé (key) change avec l'id : Nuxt refait un fetch à chaque nouveau produit
  const { data: product } = await useFetch(
    `https://fakestoreapi.com/products/${route.params.id}`,
    { key: `product-${route.params.id}` }
  )

  // On affiche l'error.vue si le produit n'existe pas
  if (!product.value || !product.value.id) {
    throw createError({
      statusCode: 404,
      statusMessage: 'Product does not exist',
      fatal: true
    })
  }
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
