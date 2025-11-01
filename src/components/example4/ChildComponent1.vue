<!-- ChildComponent.vue -->
<template>
  <div>
    <h3> Child 1 </h3>
    <div>
      <p>{{ sharedMessage }}</p>
    </div>

    <h3> Child 2 </h3>
    <div>
      <ChildComponent2 />
    </div>
  </div>
</template>

<script setup>
import { inject } from 'vue';
import ChildComponent2 from "@/components/example4/ChildComponent2.vue";

const sharedMessage = inject('sharedMessage');
</script>

<style scoped>
/* 이 스타일이 p 태그에 red 색상을 적용합니다 */
p {
  color: red;
}
</style>
