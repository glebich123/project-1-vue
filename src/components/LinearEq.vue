<script setup>
import { ref } from 'vue'

const a = ref('')
const b = ref('')
const result = ref('')

function solve() {
  result.value = ''

  if (a.value === '' || b.value === '') {
    result.value = 'Ошибка: введите оба коэффициента'
    return
  }

  const A = Number(a.value)
  const B = Number(b.value)

  if (isNaN(A) || isNaN(B)) {
    result.value = 'Ошибка: коэффициенты должны быть числами'
    return
  }

  if (A === 0) {
    if (B === 0) {
      result.value = 'Ошибка: уравнение 0·x + 0 = 0 имеет бесконечно много решений'
    } else {
      result.value = 'Ошибка: уравнение 0·x + b = 0 не имеет решений'
    }
    return
  }

  const x = -B / A
  result.value = `x = ${x}`
}
</script>

<template>
  <div class="block">
    <h2>Решение линейного уравнения ax + b = 0</h2>
    <label>
      a:
      <input type="text" v-model="a" />
    </label>
    <label>
      b:
      <input type="text" v-model="b" />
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
}
</style>