<script setup>
import { ref } from 'vue'
const title = "我的第一个 Vue 项目"
const count = ref(0)
</script>

<template>
  <h1>{{ title }}</h1>
  <p>计数器：{{ count }}</p>
  <button @click="count++">increase</button>
</template>