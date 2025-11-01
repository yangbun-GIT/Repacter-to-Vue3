<template>
  <div>
    <p>{{ message }}</p>
    <p>{{ id }}</p>
    <p>{{ password }}</p>
    <button @click="emit('custom-event', 'Hello from child')">Send Event</button>
  </div>
</template>

<script setup>
// 'vue'에서 defineProps와 defineEmits를 명시적으로 import하여 ESLint 오류를 우회
import { defineProps, defineEmits } from 'vue';

// Props 정의
defineProps({
  message: String,
  id: Number,
  password: Number
});

// Emits 정의
const emit = defineEmits(['custom-event']);
</script>