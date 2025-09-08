<script setup>
import { ref } from 'vue';

  let id = 1;

  const todos = ref([
    { id: id++, name: "Hi" }
  ])

  const todoName = ref('')

  function addTodo() {
    todos.value.push({ id: id++, name: todoName.value });
    todoName.value = '';
  }

  function removeTodo(todo) {
    todos.value = todos.value.filter((t) => t != todo)
  }
</script>

<template>
  <input v-model="todoName">
  <button @click="addTodo">Add</button>
  <ul>
    <li v-for="todo in todos" :key="todo.id">
      {{ todo.name }}
      <button @click="removeTodo(todo)">X</button>
    </li>
  </ul>
</template>