<script setup>
import { ref } from 'vue'

const num = ref('')
const factors = ref([])
const error = ref('')
const lastNum = ref('')

function factorize() {
  factors.value = []
  error.value = ''

  if (num.value === '') {
    error.value = 'Ошибка: введите число'
    return
  }

  if (!/^\d+$/.test(num.value.trim())) {
    error.value = 'Ошибка: введите целое положительное число'
    return
  }

  let n = Number(num.value)
  if (n <= 0) {
    error.value = 'Ошибка: число должно быть больше нуля'
    return
  }

  const result = []

  if (n === 1) {
    result.push(1)
  } else {
    let d = 2
    while (d * d <= n) {
      while (n % d === 0) {
        result.push(d)
        n = n / d
      }
      d++
    }
    if (n > 1) {
      result.push(n)
    }
  }

  lastNum.value = num.value
  factors.value = result
}
</script>

<template>
  <div class="block">
    <h2>Разложение на множители (через цикл)</h2>
    <label>
      Число:
      <input type="text" v-model="num" />
    </label>
    <button @click="factorize">Найти множители</button>

    <div class="error" v-if="error">{{ error }}</div>

    <div class="result" v-if="factors.length">
      Простые множители числа {{ lastNum }}:
      <span v-for="f in factors" :key="f" class="factor">{{ f }}</span>
    </div>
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
  width: 160px;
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
}

.factor {
  display: inline-block;
  margin: 4px 6px 0 0;
  padding: 4px 8px;
  background: #4a7bf7;
  color: #fff;
  border-radius: 6px;
  font-weight: bold;
}

.error {
  color: #d33;
  font-weight: bold;
}
</style>