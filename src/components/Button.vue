<script setup>
import {ref} from 'vue';
const id = ref('color');
</script>

<template>
    <button :id><slot></slot></button>
</template>

<style scoped>
    #color{
    background:var(--btn-bg);
    padding: 16px 10px;
    border-radius: 100px;
    color:#fff;
    font-family: system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Open Sans', 'Helvetica Neue', sans-serif;
    font-weight: 400;
    font-size: 24px;
    min-width: 335px;
    min-height: 68px;
    border:none;
    cursor: pointer;
}

    #color:hover{
        background:var(--btn-hover);
        transition: all 0.2s ease-in-out;
    }
</style>