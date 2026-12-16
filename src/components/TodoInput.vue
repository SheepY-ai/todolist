<script setup>
import { ref } from 'vue'

const emit = defineEmits(['add'])
const inputValue = ref('')

function handleAdd() {
    if (!inputValue.value.trim()) return
    emit('add', inputValue.value)
    inputValue.value = ''
}

function handleKeydown(e) {
    if (e.key === 'Enter') {
        handleAdd()
    }
}
</script>

<template>
    <div class="todo-input">
        <input v-model="inputValue" type="text" placeholder="输入新任务，按回车或点击添加" @keydown="handleKeydown" />
        <button @click="handleAdd">添加</button>
    </div>
</template>