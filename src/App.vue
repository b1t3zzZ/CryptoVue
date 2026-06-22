<script setup>
import { ref } from 'vue'
import CryptoConvert from 'crypto-convert'
import Input from "./components/Input.vue"
import Selector from "./components/Selector.vue"
import Favorite from './components/Favorite.vue'

let amount = ref(0)
let cryptoFirst = ref(0)
let cryptoSecond = ref(0)
let error = ref('')
const convert = new CryptoConvert()
let result = ref(0)
let favs = ref([])

function changeAmount(val) {
  amount.value = val
}

function setCryptoFirst(val) {
  cryptoFirst.value = val
}

function setCryptoSecond(val) {
  cryptoSecond.value = val
}

async function convertVal() {
  if (amount.value <= 0) {
    error.value = "Введите положительное число";
    return;
  } else if (cryptoFirst.value == 0 || cryptoSecond.value == 0) {
    error.value = "Выберите валюту";
    return;
  } else if (cryptoFirst.value == cryptoSecond.value) {
    error.value = "Выберите разные валюты";
    return;
  }

  error.value = ""

  await convert.ready()

  if (cryptoFirst.value == 'BTC' && cryptoSecond.value == 'ETH') {
    result.value = convert.BTC.ETH(amount.value)
  } else if (cryptoFirst.value == 'BTC' && cryptoSecond.value == 'USDT') {
    result.value = convert.BTC.USDT(amount.value)
  } else if (cryptoFirst.value == 'ETH' && cryptoSecond.value == 'BTC') {
    result.value = convert.ETH.BTC(amount.value)
  } else if (cryptoFirst.value == 'ETH' && cryptoSecond.value == 'USDT') {
    result.value = convert.ETH.USDT(amount.value)
  } else if (cryptoFirst.value == 'USDT' && cryptoSecond.value == 'BTC') {
    result.value = convert.USDT.BTC(amount.value)
  } else if (cryptoFirst.value == 'USDT' && cryptoSecond.value == 'ETH') {
    result.value = convert.USDT.ETH(amount.value)
  }
}

function favorite(){
favs.value.push({
  from: cryptoFirst.value,
  to: cryptoSecond.value
})
}

function getFromFavs(index){
  cryptoFirst.value = favs.value[index].from 
  cryptoSecond.value = favs.value[index].to
}

</script>

<template>

  <h1>CRYPTO</h1>

  <Input :changeAmount="changeAmount" :favorite="favorite" :convertVal="convertVal" />
  <p v-if="error != ''">{{ error }}</p>
  <p v-if="result != 0">{{ result }}</p>
  <Favorite :favs="favs" v-if="favs.length > 0" :getFromFavs="getFromFavs" />
  <div>
    <Selector :setCrypto="setCryptoFirst" :cryptoNow="cryptoFirst"/>
    <Selector :setCrypto="setCryptoSecond" :cryptoNow="cryptoSecond" />
  </div>

</template>

<style scoped>
body {
  display: flex;
  align-items: center;
}
</style>
