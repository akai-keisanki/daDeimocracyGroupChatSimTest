<script setup>
  const model = defineModel({
    type: Object,
    default: () => ({messageList: [], author: ''})
  })

  watch(model, (newState) => {
    if (newState.messageList.some(x => x.msg == ''))
      newState.messageList = newState.messageList.filter(x => x.msg.trim() != '')
  }, {deep: true})
</script>
<template>
  <div class=messageList>
    <message v-for="(message, i) in model.messageList" :key=i v-model=model.messageList[i] :author=model.author></message>
  </div>
</template>

