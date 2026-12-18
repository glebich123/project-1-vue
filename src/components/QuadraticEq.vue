<script setup>
import { ref } from 'vue'

const a = ref('')
const b = ref('')
const c = ref('')
const result = ref('')

function solve() {
  result.value = ''

  if (a.value === '' || b.value === '' || c.value === '') {
    result.value = 'Ошибка: введите все коэффициенты'
    return
  }

  const A = Number(a.value)
  const B = Number(b.value)
  const C = Number(c.value)

  if (isNaN(A) || isNaN(B) || isNaN(C)) {
    result.value = 'Ошибка: коэффициенты должны быть числами'
    return
  }

  if (A === 0) {
    if (B === 0) {
      if (C === 0) {
        result.value = 'Бесконечно много решений'
        return
      }
      result.value = 'Нет решений'
      return
    }
    const x = -C / B
    result.value = `x = ${x}`
    return
  }

  const D = B * B - 4 * A * C

  if (D < 0) {
    result.value = 'Ошибка: действительных корней нет (D < 0)'
    return
  }

  if (D === 0) {
    const x = -B / (2 * A)
    result.value = `D = 0, единственный корень: x = ${x}`
    return
  }

  const x1 = (-B + D ** 0.5) / (2 * A)
  const x2 = (-B - D ** 0.5) / (2 * A)
  result.value = `D = ${D}\nx1 = ${x1}\nx2 = ${x2}`
}
</script>

<template>
  <div class="block">
    <h2>Решение квадратного уравнения ax² + bx + c = 0</h2>
    <label>
      a:
      <input type="text" v-model="a" />
    </label>
    <label>
      b:
      <input type="text" v-model="b" />
    </label>
    <label>
      c:
      <input type="text" v-model="c" />
    </label>
    <button @click="solve">Решить</button>
    <div class="result" v-if="result">{{ result }}</div>
  </div>
</template>

<style scoped>
.block {
  display: flex;
  flex-direction: column;
  gap: 10px;
}

label {
  display: flex;
  gap: 10px;
  align-items: center;
}

input {
  padding: 6px 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
  width: 120px;
}

button {
  width: fit-content;
  padding: 8px 16px;
  border: none;
  border-radius: 8px;
  background: #4a7bf7;
  color: #fff;
  cursor: pointer;
}

button:hover {
  background: #365fcc;
}

.result {
  margin-top: 10px;
  padding: 10px;
  background: #eef3ff;
  border-radius: 8px;
  font-weight: bold;
  white-space: pre-line;
}
</style>