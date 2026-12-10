<template>
  <div class="card text-center flex flex-col">
    <img :src="product.image" :alt="product.title" class="thumb" />
    <p class="font-bold text-gray-500 m-4 truncate">{{ product.title }}</p>
    <NuxtLink :to="`/products/${product.id}`" class="mt-auto">
      <p class="btn my-4">View details</p>
    </NuxtLink>
  </div>
</template>

<script setup>
  // DEFINEPROPS IS A FUNCTION IN NUXT WHICH TAKE AS AN ARGUMENT AN ARRAY OF DIFFERENT
  // PROPS THAT WE WANT TO ACCEPT
  const { product } = defineProps(['product'])
</script>

<style scoped>
  .thumb {
    max-height: 120px;
    max-width: 70px;
    margin: 0 auto;
  }
</style>
