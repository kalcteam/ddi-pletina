<template>
  <div class="speaker">
    <div class="dots"></div>
  </div>
</template>

<style scoped>
.speaker{
  aspect-ratio: 1/1;
  border-radius: 50%;
  background: #f2f2f2;
  box-shadow: inset 0 0 0 2px rgba(0,0,0,.12);
  padding: 10%;
}
.dots{
  width: 100%;
  height: 100%;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(0,0,0,.55) 2px, transparent 2.6px) 0 0/12px 12px;
  box-shadow: inset 0 0 0 2px rgba(0,0,0,.12);
}
</style>
