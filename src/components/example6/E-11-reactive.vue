<template>
  <div>
    <p>Name: {{ person.name }}</p>
    <p>Age: {{ person.age }}</p>
    <button @click="incrementAge">Increment Age</button>
  </div>
</template>

<script setup>
import { reactive } from 'vue';

const person = reactive({
  name: 'John Doe',
  age: 30
});

// reactive는 바로 속성에 접근
const incrementAge = () => {
  person.age++;
};
</script>

<script>
// 컴포넌트 이름 정의
export default {
  name: 'E11Reactive',
};
</script>
