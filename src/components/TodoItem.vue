<script setup>

  defineProps({
    todo: {
      type: Object,
      required: true
    }
  });

const emit = defineEmits(['toggle-todo', 'delete-todo']);

</script>

<template>
  <li>
    <span>
      {{ todo.text }}
      <small v-if="todo.completed">(done)</small>
    </span>

    <button @click="emit('toggle-todo', todo.id)">
      Toggle
    </button>
    <button @click="emit('delete-todo', todo.id)">
      Delete
    </button>
  </li>
</template>

<style scoped>
  li {
    margin-bottom: 10px;
  }
  button {
    margin-left: 10px;
  }
</style>
