<script setup>
import { ref } from 'vue'

const props = defineProps({
    setCrypto:{
        type: Function,
        required: true
    },
    cryptoNow: {
        type: String,
        required: true
    }
})

</script>

<template>

<ul>
    <li @click="setCrypto('BTC')" :class="cryptoNow == 'BTC' ? 'active' : ''">BTC</li>
    <li @click="setCrypto('ETH')" :class="cryptoNow == 'ETH' ? 'active' : ''">ETH</li>
    <li @click="setCrypto('USDT')" :class="cryptoNow == 'USDT' ? 'active' : ''">USDT</li>
</ul>

</template>

<style scoped>

li{
    background-color: rgb(207, 207, 207)smoke;
}
li:hover, li.active{

    background: purple;
    cursor: pointer;
    color: white;
}
</style>
