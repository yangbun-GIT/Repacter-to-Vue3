<template>
  <div>
    <input ref="inputField" type="text" placeholder="Click the button to focus" />
    <button @click="focusInput">Focus Input</button>
  </div>
</template>

<script setup>
import { ref, onMounted, onBeforeMount, onBeforeUpdate, onUpdated, onBeforeUnmount, onUnmounted } from 'vue';

// 템플릿의 'ref' 속성과 동일한 이름으로 DOM 요소에 대한 ref 선언
const inputField = ref(null);

const focusInput = () => {
  inputField.value.focus();
};

// --- 원본 코드의 순서와 내용 반영 ---

// 1. 원본의 첫 번째 onMounted (자동 포커스 및 첫 번째 로그)
onMounted(() => {
  console.log(inputField); // 원본의 첫 번째 로그 (RefImpl { _value: input })
  if (inputField.value) {
    inputField.value.focus();
  }
});

// 2. 원본의 라이프사이클 훅 로그
onBeforeMount(() => console.log(inputField)); // (RefImpl { _value: null })
onMounted(() => console.log(inputField)); // 원본의 두 번째 로그 (RefImpl { _value: input })
onBeforeUpdate(() => console.log(inputField));
onUpdated(() => console.log(inputField));
onBeforeUnmount(() => console.log(inputField));
onUnmounted(() => console.log(inputField));
</script>

<script>
// 컴포넌트 이름 정의
export default {
  name: 'E12RefComponent',
};
</script>
