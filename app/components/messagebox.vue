<script setup>
  const messageList = defineModel({type: Array, default: () => []})
  const message = ref("")
  const author = ref("")
  function send() {
    messageList.value = [...messageList.value, {author: author, msg: message.value}]
    message.value = ""
  }
</script>

<template>
  <div class=messagebox>
    <input type=text v-model=message />
    <button @click=send()>send</button>
    <select v-model=author>
      <option value="Hys">Hys</option>
      <option value="CName">CName</option>
      <option value="Word">Word</option>
      <option value="Round">Round</option>
      <option value="Monad">Monad</option>
    </select>
  </div>
</template>
