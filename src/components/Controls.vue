<script setup lang="ts">
    defineEmits(['start','pause','reset'])
</script>

<template>
<div class="controls">
    <button @click="$emit('start')"> Start </button>
    <button @click="$emit('pause')"> Pause </button>
    <button @click="$emit('reset')"> Reset </button>
</div>    
</template>

<style scoped>
    .controls{
        font-size:  1rem;
        text-align: center;
        display: flex;
        margin-top: 1rem;
        justify-content: center;
        gap: 12px;
    }
</style>
