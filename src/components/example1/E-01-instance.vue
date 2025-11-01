<template>
  <div>Hello, {{ message }}</div>
</template>

<script setup lang="ts">
// "Yeongjun Yun" 값을 가진 name 상수 선언
const name = "Yeongjun Yun"

// name 상수의 값을 message 상수에 할당
const message = name;
</script>

<script lang="ts">
// 컴포넌트 이름을 "E01Instance"로 명시적으로 정의
export default {
  name: "E01Instance",
}
</script>

<style scoped>
div {
  color: blue;
  font-size: 20px;
  font-weight: bold;
}
</style>
