<template>
  <div class="min-h-screen flex items-center justify-center bg-gray-50 p-4">
    <div class="card text-center p-10 max-w-md">
      <h1 class="text-5xl font-bold mb-4">{{ error.statusCode }}</h1>
      <p class="text-gray-600 mb-8">
        {{ error.statusMessage || 'Une erreur est survenue' }}
      </p>
      <button class="btn" @click="handleError">Retour à l'accueil</button>
    </div>
  </div>
</template>

<script setup>
  defineProps({
    error: Object
  })

  const handleError = () => clearError({ redirect: '/' })
</script>
