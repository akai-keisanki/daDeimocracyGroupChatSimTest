<script setup>
  const state = reactive({messageList: [], author: ""})
</script>
<template>
  <main>
    <messagelist :state=state></messagelist>
    <messagebox v-model=state></messagebox>
  </main>
</template>
