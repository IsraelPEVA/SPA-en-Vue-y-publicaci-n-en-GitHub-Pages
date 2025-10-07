<template>
  <div>
    <h2>Ejemplo de v-for</h2>
    <ul>
      <li v-for="color in colores" :key="color">{{ color }}</li>
    </ul>
  </div>
</template>

<script setup>
const colores = ['Rojo', 'Verde', 'Azul', 'Amarillo']
</script>
