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
</script>

<template>
    <div class="todo-item">
        <span class="index">{{ index }}</span>
        <span class="text">{{ text }}</span>
    </div>
</template>