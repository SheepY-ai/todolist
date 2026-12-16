<script setup>
import { ref, computed } from 'vue'
import TodoHeader from './components/TodoHeader.vue'
import TodoInput from './components/TodoInput.vue'
import TodoList from './components/TodoList.vue'

const todos = ref([
  { id: 1, text: '学习 Vue 3 组合式 API' },
  { id: 2, text: '完成 todolist 作业' },
  { id: 3, text: '睡前阅读 30 分钟' }
])

const total = computed(() => todos.value.length)

let nextId = 4

function addTodo(text) {
  if (!text.trim()) return
  todos.value.push({ id: nextId++, text: text.trim() })
}

function deleteTodo(id) {
  const index = todos.value.findIndex(t => t.id === id)
  if (index !== -1) {
    todos.value.splice(index, 1)
  }
}
</script>

<template>
  <div class="app">
    <TodoHeader />
    <TodoInput @add="addTodo" />
    <TodoList :todos="todos" :total="total" @delete="deleteTodo" />
  </div>
</template>