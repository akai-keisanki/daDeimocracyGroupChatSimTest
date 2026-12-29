<script setup>
  const model = defineModel({
    type: Object,
    default: () => []
  })
  const props = defineProps({
    author: {
      type: String,
      default: () => ''
    }
  })

  function eraseMessage() {
    model.value.msg = '';
  }
</script>
<template>
  <div class=message :class='{pov: props.author == model.author}'>
      <h5>
        {{model.author}}
        <button @click=eraseMessage()>•••</button>
      </h5>
      <p>{{model.msg}}</p>
  </div>
</template>
