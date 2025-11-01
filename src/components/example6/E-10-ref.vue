<template>
  <div>
    <p>Count: {{ count }}</p>
    <button @click="increment">Increment</button>
  </div>
</template>

<script setup>
import { ref } from 'vue';

// ref로 원시 값 생성
const count = ref(0);

// ref는 .value를 통해 값을 접근
const increment = () => {
  count.value++;
};
</script>

<script>
// 컴포넌트 이름 정의
export default {
  name: 'E10Ref',
};
</script>