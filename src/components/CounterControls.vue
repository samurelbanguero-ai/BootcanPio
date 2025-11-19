<template>
	<div class="controls">
		<button @click="$emit('decrement')">Decrementar</button>
		<button @click="$emit('increment')">Incrementar</button>
		<button @click="$emit('reset')" class="reset">Reset</button>
	</div>
</template>

<script setup lang="ts">
defineEmits<{
	(e: 'increment'): void
	(e: 'decrement'): void
	(e: 'reset'): void
}>()
</script>

<style scoped>
.controls {
	display: flex;
	gap: 8px;
	margin-top: 10px;
}
button {
	padding: 6px 10px;
	border-radius: 6px;
	border: 1px solid #ddd;
	background: #f5f5f5;
	cursor: pointer;
}
.reset {
	margin-left: 8px;
	background: #fff0f0;
}
</style>
