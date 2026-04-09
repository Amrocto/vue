<script setup>
const dateNow = new Date().toLocaleDateString();
const id = 'ui'
</script>

<template>
  <div :id>{{ dateNow }}</div>
</template>
