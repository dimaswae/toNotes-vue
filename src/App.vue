<script setup>
  import TodoInput from './components/TodoInput.vue';
  import TodoList from './components/TodoList.vue';
  import { ref } from 'vue';

  const todos = ref([
    {
      id: 1,
      text: 'Learn Vue.js',
      completed: false
    },
    {
      id: 2,
      text: 'Build a todo app',
      completed: false
    },
    {
      id: 3,
      text: 'Master Vue Router',
      completed: false
    }
  ]);

  const addTodo = (todoText) => {
    const newTodo = {
      id: todos.value.length+1,
      text: todoText,
      completed: false
    }
    todos.value.push(newTodo);
  }

  const toggleTodo = (todoId) => {
    const todo = todos.value.find(t => t.id === todoId);
    if (todo) {
      todo.completed = !todo.completed;
  }
}

  const deleteTodo = (todoId) => {
    todos.value = todos.value.filter(todo => todo.id !== todoId);
  }
</script>

<template>
  <TodoInput @add-todo="addTodo" />
  <TodoList :todos="todos" @toggle-todo="toggleTodo" @delete-todo="deleteTodo" />
</template>

<style scoped></style>
