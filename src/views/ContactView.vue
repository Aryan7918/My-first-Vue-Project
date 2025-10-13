<script setup>
import { useFlash } from '@/composables/useFlase'

let { flash } = useFlash()
</script>
<template>
  <div class="contact">
    <p>
      <button @click="flash('Success!', 'It\'s done.', 'success')">Click me</button>
    </p>
  </div>
</template>

<style>
@media (min-width: 1024px) {
  .contact {
    min-height: 100vh;
    display: flex;
    align-items: center;
  }
}
</style>
