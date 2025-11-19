<template>
  <div class="child">
    <p>Prop recibido: <strong>{{ value }}</strong></p>
    <button @click="$emit('reset')">Reset desde hijo</button>
  </div>
</template>

<script setup lang="ts">
defineProps<{ value: number }>()
defineEmits<{
  (e: 'reset'): void
}>()
</script>

<style scoped>
.child {
  margin-top: 8px;
  padding: 8px;
  border: 1px dashed #bbb;
  border-radius: 6px;
}
button {
  margin-top: 6px;
}
</style>
