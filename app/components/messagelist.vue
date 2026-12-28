<script setup>
  const props = defineProps({
    state: {
      type: Object,
      default: () => ({messageList: [], author: ''})
    }
  })
</script>
<template>
  <div class=messageList>
    <message v-for="(message, i) in props.state.messageList" :key=i :message=message :author=props.state.author></message>
  </div>
</template>

