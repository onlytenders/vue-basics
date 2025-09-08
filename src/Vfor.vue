<script setup>
  const list = [
    1, 2, 3
  ]
</script>

<template>
  <ul>
    <li v-for="num in list">{{ num }}</li>
  </ul>
</template>