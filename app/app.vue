<script setup>
  const state = reactive({messageList: [], author: ""})

  const settings = reactive({
    chatTitle: 'Da Deimocracy 🎸',
    members: ['Hys', 'CName', 'Word', 'Round', 'Monad']
  })

  const settingsOn = ref(false)

  function toggleSettings() {
    settingsOn.value = !settingsOn.value
  }
</script>
<template>
  <main>
    <div class=heading :class='{settings: settingsOn}'>
      <div class=head>
        <button class=back>↩</button>
        <div class=chat_title>{{settings.chatTitle}}</div>
        <button class=options @click=toggleSettings()>···</button>
      </div>
      <settings-panel v-model=settings v-show=settingsOn></settings-panel>
    </div>
    <messagelist v-model=state></messagelist>
    <messagebox v-model=state :members=settings.members></messagebox>
  </main>
</template>
