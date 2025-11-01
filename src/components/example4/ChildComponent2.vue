<!-- ChildComponent.vue -->
<template>
  <div>
    <p>{{ sharedMessage }}</p>
  </div>
</template>

<script setup>
import { inject } from 'vue';

const sharedMessage = inject('sharedMessage');
</script>

<style scoped>
/* 이 스타일이 p 태그에 font-size를 적용합니다 */
p {
  font-size: 1.5rem;
}
</style>
