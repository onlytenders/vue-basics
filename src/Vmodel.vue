<script setup>
  import { ref } from 'vue';

  const message = ref('')
</script>

<template>
  <input type="text" v-model="message">
  <p>{{ message }}</p>
</template>