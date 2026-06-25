<script setup>
import { ref } from 'vue'

const count = ref(0)
</script>

<template>
  <div style="text-align:center; padding:50px;">
    <h1>My Vue App 🚀</h1>
    <p>Simple counter example</p>

    <button @click="count++">
      Clicked {{ count }} times
    </button>
  </div>
</template>

<style>
button {
  padding: 10px 20px;
  font-size: 16px;
  cursor: pointer;
}
</style>