<script setup>
  const props = defineProps({
    message: {
      type: Object,
      default: () => []
    },
    author: {
      type: String,
      default: () => ''
    }
  })
</script>
<template>
  <div class=message :class='{pov: props.author == props.message.author}'>
    <h5>{{props.message.author}}</h5>
    <p>{{props.message.msg}}</p>
  </div>
</template>
