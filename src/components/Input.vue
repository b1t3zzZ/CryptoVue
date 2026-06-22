<script setup>

const props = defineProps({
    changeAmount: {
        type: Function,
        required: true
    },
    convertVal: {
        type: Function,
        required: true
    },
    favorite: {
        type: Function,
        required: true
    }
})

</script>


<template>


    <input type="number" min="0" @input="changeAmount($event.target.value)"><br>
    <button @click="convertVal()">Конвертировать</button>
    <button @click="favorite()">В избранное</button>

</template>


<style scoped>
input {
    background-color: whitesmoke;
    padding: 10px;
    outline: none;
    color: black;
    border: 0;
}
</style>
