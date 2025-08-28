<script setup lang="ts">
import Child from './Child.vue';

function handleResponse(returnMessage: string) {
  console.log( returnMessage)
}
</script>

<template>
  <Child :message="'Hello My Child'"  @childEvent="handleResponse"/>
</template>

<style scoped>

</style>
