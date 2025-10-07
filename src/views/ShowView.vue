<template>
  <div>
    <h2>Ejemplo de v-show</h2>
    <button @click="mostrar = !mostrar">Mostrar/Ocultar mensaje</button>
    <p v-show="mostrar">¡Este texto aparece y desaparece con v-show!</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const mostrar = ref(true)
</script>
