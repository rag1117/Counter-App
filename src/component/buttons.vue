<script setup>
defineProps(['increment','decrement','reset'])
</script>

<template>
    <div class="btn">
       <button @click="increment">+</button>
       <button @click="decrement">-</button>
       <button @click="reset">Reset</button>
    </div>
</template>