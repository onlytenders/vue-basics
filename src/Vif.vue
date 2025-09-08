<script setup>
import { ref } from 'vue';


  let val = ref(false);

  function sw() {
    val.value = !val.value;
  }
</script>

<template>
  <button @click="sw">
    <p v-if="val">hi</p>
    <p v-else>bye</p>
  </button>
</template>