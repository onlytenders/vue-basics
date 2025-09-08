<script setup>
import { reactive } from 'vue';

  const someObj = reactive({
    param1: "Hi",
    param2: 2,
    param3: {
      sub1: 1,
      sub2: 2
    }
  })
</script>

<template>
  <h5>{{ someObj.param1 }}</h5>
  <h5>{{ someObj.param3.sub1 }}</h5>
</template>