<template>
  <div>
    <input v-model="id" />
    <input v-model="password" />
    <p>{{ message }}</p>
    <button @click="showMessage">whoami</button>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

// 반응형 변수 선언
const message = ref("Hello Vue");
const id = ref('');
const password = ref('');

// 버튼 클릭 시 실행될 함수 선언
const showMessage = () => {
  // .value 속성으로 반응형 변수의 값에 접근
  message.value = id.value + ' ' + password.value;
};
</script>

<script lang="ts">
// 컴포넌트 이름 명시적 정의
export default {
  name: "E03Binding",
}
</script>
