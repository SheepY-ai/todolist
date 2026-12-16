<script setup>
defineProps({
    text: {
        type: String,
        required: true
    },
    index: {
        type: Number,
        default: 1
    }
})

const emit = defineEmits(['delete'])
</script>

<template>
    <div class="todo-item">
        <span class="index">{{ index }}</span>
        <span class="text">{{ text }}</span>
        <button class="delete-btn" @click="emit('delete')" title="删除">✕</button>
    </div>
</template>