<script setup>
  const model = defineModel({type: Object, default: () => []})

  function addMember() {
    model.value.members = [...model.value.members, '?']
  }

  watch(model, (newSettings) => {
    if (newSettings.members.includes(''))
      newSettings.members = newSettings.members.filter(x => x.trim() != '')
  }, {deep: true})

  const colors = reactive({
    accentBg: '#edf',
    accentFg: '#84c',
    bg: '#ccc',
    mainBg: '#fff',
    fg: '#000',
    box: '#eee'
  })

  watch(colors, (newColors) => {
    if (import.meta.client) {
      document.documentElement.style.setProperty('--accent-message-color', colors.accentBg)
      document.documentElement.style.setProperty('--accent-title-color', colors.accentFg)
      document.documentElement.style.setProperty('--background-color', colors.bg)
      document.documentElement.style.setProperty('--main-bg-color', colors.mainBg)
      document.documentElement.style.setProperty('--foreground-color', colors.fg)
      document.documentElement.style.setProperty('--box-color', colors.box)
    }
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
    <div class=inputgroup>
      <label>Colours</label>
      <div class=color_inputs>
        <div class=color_input v-for='(colorValue, colorName, i) in colors' :key=i>
          <label>{{colorName}}</label>
          <input type=color v-model=colors[colorName] />
        </div>
      </div>
    </div>
  </div>
</template>
