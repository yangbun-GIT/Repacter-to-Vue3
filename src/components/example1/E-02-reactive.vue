<template>
  <div>{{ fullName }}</div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue';

// 반응형 변수 선언
const firstName = ref("Yeongjun");
const lastName = ref("Yun");

// 컴포넌트 마운트 시 실행
onMounted(() => {
  console.log('mounted');
  let a = 10;

  setTimeout(() => {
    console.log('setTimeout');
    a = 20;
    console.log(a);
  }, 500);

  // 1초 뒤 lastName 값 변경
  setTimeout(() => {
    lastName.value = "123";
  }, 1000);

  // 2초 뒤 firstName 값 변경
  setTimeout(() => {
    firstName.value = "YJY";
  }, 2000);
});

// 계산된 속성 선언
const fullName = computed(() => {
  return firstName.value + " " + lastName.value;
});
</script>

<script lang="ts">
// 컴포넌트 이름 명시적 정의
export default {
  name: "E02Reactive",
}
</script>