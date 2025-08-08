<script setup>
import {ref} from 'vue'
const result = ref(0)

const increment = () => {
  result.value++
}
const decrement = () => {
  result.value++
}

const handleClick = () => {
  result.value = 0
}
</script>

<template>

  <header>
    <h1>Counter</h1>
    <hr/>
  </header>
  <main>
    <div class="counterContenair">
      <div class="elem" @click="decrement()">-</div>
      <div class="result">{{ result }}</div>
      <div class="elem" @click="increment()">+</div>
      <button @click="handleClick" class="reset">Reset counter</button>

    </div>

  </main>
</template>

<style scoped>

hr {
  border: 1px solid #007c85;
}

.counterContenair{
  /* border: 1px solid #007c85; */
  width: 100%;
  height: 100vh;
  display: flex;
  /* flex-direction: column; */
  align-items: center;     
  justify-content: center;
  font-size: 60px;
  gap: 20px;
}

.result{
  margin: 0 30px;
}
.reset {
  all: unset;
  font-size: 20px;
  border-radius: 10px;
  color: #007c85;
  border: 1px solid #007c85;
  padding: 8px 16px;
  cursor: pointer;
  /* margin-left: 20px; */
}
.elem{
  color: #007c85;
  cursor: pointer;

}
</style>
