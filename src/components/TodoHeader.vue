<script setup>
const now = new Date()
const weekdays = ['星期日', '星期一', '星期二', '星期三', '星期四', '星期五', '星期六']
const dateStr = `${now.getFullYear()}年${now.getMonth() + 1}月${now.getDate()}日 · ${weekdays[now.getDay()]}`
</script>

<template>
    <div class="todo-header">
        <h1>✨ TodoList</h1>
        <div class="date">{{ dateStr }}</div>
    </div>
</template>