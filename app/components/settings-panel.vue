<script setup>
  const model = defineModel({type: Object, default: () => []})

  function addMember() {
    model.value.members = [...model.value.members, '?']
  }

  watch(model, (newSettings) => {
    if (newSettings.members.includes(''))
      newSettings.members = newSettings.members.filter(x => x != '')
  }, {deep: true})
</script>

<template>
  <div class=settings_panel>
    <div class=inputgroup>
      <label for=chat_title>Chat Title</label>
      <input type=text v-model=model.chatTitle name=chat_title />
    </div>
    <div class=inputgroup>
      <label>Members</label>
      <button @click=addMember>+</button>
      <input v-for='(member, i) in (model.members)' :key=i type=text v-model=model.members[i] />
    </div>
  </div>
</template>
