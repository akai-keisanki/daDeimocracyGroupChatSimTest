<script setup>
  const model = defineModel({type: Object, default: () => []})
  const props = defineProps({
    members: {
      type: Array,
      default: () => []
    }
  })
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
      <option v-for='(member, i) in props.members' :key=i :value=member>{{member}}</option>
    </select>
  </div>
</template>
