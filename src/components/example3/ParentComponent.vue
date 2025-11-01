<template>
  <div>
    <ChildComponent
        :message="parentMessage"
        :id="1"
        :password="1234"
        @custom-event="handleEvent"
    />
  </div>
</template>

<script setup>
import { ref } from 'vue';
import ChildComponent from './ChildComponent.vue';

// 반응형 상태
const parentMessage = ref('Hello from parent');

// 이벤트 핸들러
const handleEvent = (payload) => {
  console.log(payload);
};
</script>

<script>
// 컴포넌트 이름 정의
export default {
  name: "E05ParentComponent",
};
</script>
