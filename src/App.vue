<script setup>
import { ref } from 'vue'
import LinearEq from './components/LinearEq.vue'
import QuadraticEq from './components/QuadraticEq.vue'
import Factorization from './components/Factorization.vue'
import BaseConvert from './components/BaseConvert.vue'

const current = ref(0) // 0 — ничего не выбрано
</script>

<template>
  <div class="app">
    <h1>Практическая работа №1</h1>

    <div class="menu">
      <button @click="current = 1">1. Линейное уравнение</button>
      <button @click="current = 2">2. Квадратное уравнение</button>
      <button @click="current = 3">3. Разложение на множители</button>
      <button @click="current = 4">4. Перевод систем исчисления</button>
    </div>

    <div class="content">
      <LinearEq v-if="current === 1" />
      <QuadraticEq v-if="current === 2" />
      <Factorization v-if="current === 3" />
      <BaseConvert v-if="current === 4" />
    </div>
  </div>
</template>

<style scoped>
.app {
  max-width: 700px;
  margin: 30px auto;
  padding: 20px;
  font-family: Arial, sans-serif;
  background: #f7f9fc;
  border-radius: 12px;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.08);
}
h1 {
  text-align: center;
  font-size: 22px;
}
.menu {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  justify-content: center;
  margin-bottom: 20px;
}
.menu button {
  padding: 8px 14px;
  border: none;
  border-radius: 8px;
  background: #4a7bf7;
  color: #fff;
  cursor: pointer;
  font-size: 14px;
  transition: background 0.2s;
}
.menu button:hover {
  background: #365fcc;
}
.content {
  background: #fff;
  padding: 20px;
  border-radius: 10px;
}
</style>