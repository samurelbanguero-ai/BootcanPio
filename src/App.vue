<script setup lang="ts">
import { computed } from 'vue'
import { useCounterStore } from './stores/counter'
import ChildDisplay from './components/ChildDisplay.vue'
import CounterControls from './components/CounterControls.vue'

// usar la store definida en src/stores/counter.ts
const counter = useCounterStore()

const count = computed(() => counter.count)
const doubleCount = computed(() => counter.doubleCount)

function increment() {
  counter.increment()
}

function reset() {
  counter.count = 0
}

function decrement() {
  // modificar directamente la ref expuesta por la store
  counter.count = Math.max(0, counter.count - 1)
}
</script>

<template>
  <div class="app">
    <h1>Ejemplo: Contador usando Pinia</h1>

    <div class="info">
      <p>Count (store): <strong>{{ count }}</strong></p>
      <p>Double (computed): <strong>{{ doubleCount }}</strong></p>
      <button @click="increment">Incrementar</button>
      <button @click="reset" style="margin-left:8px">Reset</button>
    </div>

    <hr />

    <section>
      <h2>Controles del contador (componente)</h2>
      <!-- usar el componente que emite eventos -->
      <CounterControls @increment="increment" @decrement="decrement" @reset="reset" />

      <h3 style="margin-top:12px">Componente hijo (prop + emit)</h3>
      <ChildDisplay :value="count" @reset="reset" />
    </section>

    <p style="margin-top:16px;color:#666;font-size:0.9rem">
      Abre <a href="http://localhost:5173/">http://localhost:5173/</a> para ver la app en el navegador.
    </p>
  </div>
</template>

<style scoped>
.app {
  font-family: system-ui, -apple-system, 'Segoe UI', Roboto, 'Helvetica Neue', Arial;
  padding: 20px;
}
.info p {
  margin: 6px 0;
}
button {
  padding: 6px 10px;
  border-radius: 6px;
  border: 1px solid #ddd;
  background: #f5f5f5;
  cursor: pointer;
}
</style>
