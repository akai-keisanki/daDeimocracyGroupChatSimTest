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

  function addMember() {
    settings.members = [...settings.members, '?']
  }

  watch(settings, (newSettings) => {
    if (newSettings.members.includes(''))
      newSettings.members = newSettings.members.filter(x => x != '')
  }, {deep: true})

</script>
<template>
  <main>
    <div class=heading :class='{settings: settingsOn}'>
      <div class=head>
        <button class=back>←</button>
        <div class=chat_title>{{settings.chatTitle}}</div>
        <button class=options @click=toggleSettings()>•••</button>
      </div>
      <div class=settings_panel v-show=settingsOn>
        <div class=inputgroup>
          <label for=chat_title>Chat Title</label>
          <input type=text v-model=settings.chatTitle name=chat_title />
        </div>
        <div class=inputgroup>
          <label>Members</label>
          <button @click=addMember>+</button>
          <input v-for='(member, i) in (settings.members)' :key=i type=text v-model=settings.members[i] />
        </div>
      </div>
    </div>
    <messagelist :state=state></messagelist>
    <messagebox v-model=state :members=settings.members></messagebox>
  </main>
</template>
