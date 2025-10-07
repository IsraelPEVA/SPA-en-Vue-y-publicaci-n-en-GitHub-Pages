<template>
  <div>
    <h2>Ejemplo de v-if / v-else-if / v-else</h2>
    <input v-model="nota" type="number" placeholder="Ingresa tu nota" />
    <p v-if="nota >= 90">Excelente</p>
    <p v-else-if="nota >= 70">Aprobado</p>
    <p v-else>Reprobado</p>
  </div>
</template>

<script setup>
import { ref } from 'vue'
const nota = ref(0)
</script>
