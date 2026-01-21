<script setup>
import { ref } from "vue";

import Barra from "./components/Barra.vue";
import Boton from "./components/Sonido.vue"; // lo mantengo como lo tenías (aunque no se use)

import Pletina from "./components/Pletina/Pletina.vue";

// IMPORTA tu mp3 desde src/assets
import musicaUrl from "./assets/musica.mp3";

const audioRef = ref(null);

const play = async () => {
  if (!audioRef.value) return;
  try {
    await audioRef.value.play(); // debe ejecutarse tras click
  } catch (e) {
    console.error(e);
  }
};

const pause = () => {
  audioRef.value?.pause();
};

const stop = () => {
  if (!audioRef.value) return;
  audioRef.value.pause();
  audioRef.value.currentTime = 0;
};
</script>

<template>
  <div class="equalizer">
    <Barra msg="32" />
    <Barra msg="64" />
    <Barra msg="125" />
    <Barra msg="250" />
    <Barra msg="500" />
    <Barra msg="1k" />
    <Barra msg="2k" />
    <Barra msg="4k" />
    <Barra msg="8k" />
    <Barra msg="16k" />
  </div>

  <!-- TODO lo nuevo va abajo -->
  <div class="zona-pletina">
    <Pletina />
  </div>

  <!-- Reproductor simple -->
  <div class="player">
    <button @click="play">Play</button>
    <button @click="pause">Pause</button>
    <button @click="stop">Stop</button>

    <audio ref="audioRef" :src="musicaUrl" preload="auto"></audio>
  </div>
</template>

<style scoped>
.equalizer {
  display: flex;
  margin: 0 auto;
  gap: 5%;
  justify-content: center;
  margin-top: 55;
  background-color: grey;
  margin-left: 20%;
  margin-right: 20%;
  padding: 5%;
  border: 1px solid black;
  border-radius: 10px;
}

.zona-pletina {
  display: flex;
  justify-content: center;
  margin-top: 28px;
}

.player {
  display: flex;
  gap: 12px;
  justify-content: center;
  align-items: center;
  margin-top: 16px;
}
</style>
