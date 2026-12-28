<script setup>
  const model = defineModel({type: Object, default: () => []})
  const message = ref("")
  function send() {
    model.value.messageList = [...model.value.messageList, {author: model.value.author, msg: message.value}]
    message.value = ""
  }
</script>

<template>
  <div class=messagebox>
    <input type=text v-model=message />
    <button @click=send()>send</button>
    <select v-model=model.author>
      <option value="Hys">Hys</option>
      <option value="CName">CName</option>
      <option value="Word">Word</option>
      <option value="Round">Round</option>
      <option value="Monad">Monad</option>
    </select>
  </div>
</template>
