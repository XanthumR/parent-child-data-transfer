<script setup lang="ts">

const props = defineProps<{
  message: string;
}>();

const emit = defineEmits<{
  (e: 'childEvent', returnMessage: string): void;
}>();


function sendToParent() {
  emit('childEvent', 'Hello Parent, I am your Child');
}

</script>

<template>
  <div>
    <h1>{{ props.message }}</h1>
  </div>

  <button @click="sendToParent">Hello Parent, I am your Child</button>
</template>




<style scoped>

</style>
