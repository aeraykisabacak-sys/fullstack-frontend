<script setup>
import { ref, onMounted } from 'vue';

const message = ref('Loading...');

onMounted(async () => {
  try {
    const res = await fetch('/api/hello');
    const data = await res.json();
    message.value = data.message;
  } catch {
    message.value = 'Backend unreachable';
  }
});
</script>

<template>
  <main>
    <h1>Vue + Express</h1>
    <p>{{ message }}</p>
  </main>
</template>
