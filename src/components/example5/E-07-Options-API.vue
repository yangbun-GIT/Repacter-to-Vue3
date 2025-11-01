<template>
  <div>
    <h2>{{ title }}</h2>
    <p>Full Name: {{ fullName }}</p>
    <input v-model="firstName" placeholder="First Name" />
    <input v-model="lastName" placeholder="Last Name" />
    <button @click="greet">Greet</button>
    <p>Greeting Count: {{ greetCount }}</p>
    <p>{{ message }}</p>
  </div>
</template>

<script setup>
import { ref, computed, watch, onBeforeMount, onMounted, onBeforeUpdate, onUpdated, onBeforeUnmount, onUnmounted } from 'vue';

// 1. Props
const props = defineProps({
  title: {
    type: String,
    default: 'User Information',
    required: true
  }
});

// 2. Data
const firstName = ref('John');
const lastName = ref('Doe');
const greetCount = ref(0);
const message = ref('');

// 3. Computed
const fullName = computed(() => {
  return `${firstName.value} ${lastName.value}`;
});

// 4. Methods
const greet = () => {
  greetCount.value++;
  message.value = `Hello, ${fullName.value}!`;
};

const resetGreetCount = () => {
  greetCount.value = 0;
};

// 5. Watch
watch(greetCount, (newValue, oldValue) => {
  console.log(`Greet count changed from ${oldValue} to ${newValue}`);
  if (newValue >= 3) {
    message.value = "That's enough greetings for now!";
  }
});

// 6. Lifecycle Hooks
console.log('setup hook');

onBeforeMount(() => {
  console.log('onBeforeMount hook');
});

onMounted(() => {
  console.log('onMounted hook');
});

onBeforeUpdate(() => {
  console.log('onBeforeUpdate hook');
});

onUpdated(() => {
  console.log('onUpdated hook');
});

onBeforeUnmount(() => {
  console.log('onBeforeUnmount hook');
});

onUnmounted(() => {
  console.log('onUnmounted hook');
});
</script>

<script>
// 컴포넌트 이름 정의
export default {
  name: 'E07CompositionApi',
};
</script>