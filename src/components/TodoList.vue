<script setup>
import TodoItem from './TodoItem.vue'

defineProps({
    todos: {
        type: Array,
        required: true
    },
    total: {
        type: Number,
        required: true
    }
})

const emit = defineEmits(['delete'])
</script>

<template>
    <div class="todo-list">
        <div class="todo-stats">
            <span>共 <span class="count">{{ total }}</span> 个任务</span>
            <span>{{ total === 0 ? '开始添加吧 🎯' : '加油完成 💪' }}</span>
        </div>
        <TodoItem v-for="(todo, idx) in todos" :key="todo.id" :text="todo.text" :index="idx + 1"
            @delete="emit('delete', todo.id)" />
        <div v-if="todos.length === 0" class="empty">
            <span class="empty-icon">🗒️</span>
            <div class="empty-text">还没有任务，添加一个开启高效一天吧</div>
        </div>
    </div>
</template>