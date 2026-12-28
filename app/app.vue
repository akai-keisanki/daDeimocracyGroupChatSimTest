<script setup>
  const state = reactive({messageList: [], author: ""})
</script>
<template>
  <main>
    <div class=heading>
      <div class=back><</div>
      <div class=chat_title>Da Deimocracy 🎸</div>
      <div class=options>•••</div>
    </div>
    <messagelist :state=state></messagelist>
    <messagebox v-model=state></messagebox>
  </main>
</template>
