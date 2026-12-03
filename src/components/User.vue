<script setup lang="ts">
defineProps(['name',"email"])

</script>

<style scoped>
    div {
        border: 1px solid #ccc;
        padding: 10px;
        margin: 10px;
    }
</style>

<template>
    <div>
        <div>{{ name }}</div>
        <div>{{ email }}</div>
    </div>
</template>
