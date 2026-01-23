<script setup>
import TodoItem from './TodoItem.vue';

defineProps({
  todos: {
    type: Array,
    required: true
  }
});
const emit = defineEmits(['toggle-todo', 'delete-todo']);
</script>

<template>
<div>
  <h2>Todo List</h2>
  <ul>
    <TodoItem
      v-for="todo in todos"
      :key="todo.id"
      :todo="todo"
      @toggle-todo="emit('toggle-todo', todo.id)"
      @delete-todo="emit('delete-todo', todo.id)" />
  </ul>
</div>
</template>

<style scoped>

</style>
