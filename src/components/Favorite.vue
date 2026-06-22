<script setup>
import { ref } from 'vue'

const props = defineProps({
    favs: {
        type: Array,
        required: true
    },
    getFromFavs: {
        type: Function,
        required: true
    }
})


</script>

<template>

    <h2>Варианты в избранном</h2>
    <div @click="getFromFavs(index)" v-for="(el, index) in favs" :key="index">
        <span>{{ el.from }} to </span>
        <span> {{ el.to }}</span>
    </div>

</template>

<style scoped>
div {
    border: 1px solid black;
    padding: 5px;
    width: 95px;
    cursor: pointer;
}

span {
    color: red;
}
</style>
