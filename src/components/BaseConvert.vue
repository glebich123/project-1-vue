<script setup>
import { ref } from 'vue'

const number = ref('')
const fromBase = ref('2')
const toBase = ref('2')
const result = ref('')
const error = ref('')

function convert() {
  result.value = ''
  error.value = ''

  const str = number.value.trim()
  if (str === '') {
    error.value = 'Ошибка: введите число'
    return
  }

  const fb = Number(fromBase.value)
  const tb = Number(toBase.value)

  // Допустимы только цифры 0–9 и латинские A–F (системы до 16)
  if (!/^-?[0-9A-Fa-f]+$/.test(str)) {
    error.value = 'Ошибка: введите число (допустимы цифры 0–9 и A–F)'
    return
  }

  const negative = str.startsWith('-')
  const digits = negative ? str.slice(1) : str
    // Если основание ≤ 10, буквы вообще недопустимы
  if (fb <= 10 && /[A-Fa-f]/.test(digits)) {
    error.value = `Ошибка: в системе с основанием ${fb} буквы недопустимы`
    return
  }

  // Проверка, что каждая цифра допустима для исходной системы
  const validDigits = '0123456789ABCDEF'
  for (let i = 0; i < digits.length; i++) {
    const ch = digits[i].toUpperCase()
    const idx = validDigits.indexOf(ch)
    if (idx === -1 || idx >= fb) {
      error.value = `Ошибка: цифра "${ch}" недопустима для системы с основанием ${fb}`
      return
    }
  }

  // Перевод в десятичную
  let dec = 0
  for (let i = 0; i < digits.length; i++) {
    const ch = digits[i].toUpperCase()
    const digit = validDigits.indexOf(ch)
    dec = dec * fb + digit
  }

  // Перевод из десятичной в целевую
  let out = ''
  if (dec === 0) {
    out = '0'
  } else {
    let n = dec
    while (n > 0) {
      const digit = n % tb
      out = validDigits[digit] + out
      n = Math.floor(n / tb)
    }
  }

  if (negative && dec !== 0) out = '-' + out
  result.value = `${str} (основание ${fb}) = ${out} (основание ${tb})`
}
</script>

<template>
  <div class="block">
    <h2>Перевод из одной системы исчисления в другую</h2>

    <label>
      Число:
      <input type="text" v-model="number" />
    </label>

    <label>
      Из системы:
      <select v-model="fromBase">
        <option value="2">2</option>
        <option value="3">3</option>
        <option value="8">8</option>
        <option value="10">10</option>
        <option value="16">16</option>
      </select>
    </label>

    <label>
      В систему:
      <select v-model="toBase">
        <option value="2">2</option>
        <option value="3">3</option>
        <option value="8">8</option>
        <option value="10">10</option>
        <option value="16">16</option>
      </select>
    </label>

    <button @click="convert">Перевести</button>

    <div class="error" v-if="error">{{ error }}</div>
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
input,
select {
  padding: 6px 10px;
  border: 1px solid #ccc;
  border-radius: 6px;
}
input {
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
  font-weight: bold;
}
.error {
  color: #d33;
  font-weight: bold;
}
</style>