<script setup>
import { ref } from 'vue';

const newTodo = ref('');
const emit = defineEmits(['add-todo']);

const submitTodo = () => {
  if (newTodo.value.trim() === '') return;

  emit('add-todo', newTodo.value.trim());
  newTodo.value = '';
}

</script>

<template>
<h2>Add a new todo</h2>
<input type="text" placeholder="Enter todo item " v-model="newTodo" />
<button @click="submitTodo">
Add Todo
</button>
</template>

<style scoped>
input {
  margin-right: 10px;
}
</style>
