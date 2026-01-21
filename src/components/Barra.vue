<script setup>
import { ref } from 'vue'

defineProps({
  msg: {
    type: String,
    required: true,
  },
})

const posicion = ref(0)

const arriba = () => {
  if (posicion.value==0) {

  }else {
    posicion.value -= 7
  }
}

const abajo = () => {
  if (posicion.value==98) {

  }else {
    posicion.value += 7
  }
}
</script>

<template>
  <div>
    <div><button class="botonA" @click="arriba"></button></div>
    <div class="barra">
      <div 
        class="centro" 
        :style="{ top: posicion+'%'}"
      ></div>
    </div>
    <div><button class="botonB" @click="abajo"></button></div>
    <p>{{ msg }}</p>
  </div>
</template>

<style scoped>
  .barra {
    width: 10px;
    height: 500px;
    border-radius: 10px;
    background-color: rgb(40, 40, 40);
    position: relative;
    border: 1px black solid;
    margin-left: 10%;
  }

  .botonA {
    margin-top: 5px;
    margin-bottom: 5px;
    width: 10px;
    height: 15px;
    border-radius: 100%;
    background-color: rgb(56, 56, 56);
    cursor: pointer;
  }
  
  .botonB {
    margin-top: 5px;
    margin-bottom: 5px;
    width: 10px;
    height: 15px;
    border-radius: 100%;
    background-color: rgb(233, 232, 232);
    cursor: pointer;
  }
  
  .centro {
    background-color: rgb(218, 218, 218);
    width: 10px;
    height: 10px;
    border-radius: 100%;
    border: solid black 1px;
    position: relative;
  }
</style>
