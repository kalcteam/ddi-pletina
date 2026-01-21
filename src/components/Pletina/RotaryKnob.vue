<template>
  <div class="knob">
    <span class="cap"></span>
    <span class="marker"></span>
  </div>
</template>

<style scoped>
.knob{
  width: 86px;
  aspect-ratio: 1/1;
  border-radius: 50%;
  background: conic-gradient(from 210deg, #111 0 35%, #f4f4f4 35% 42%, #111 42% 100%);
  box-shadow: inset 0 0 0 2px rgba(255,255,255,.2), 0 14px 18px rgba(0,0,0,.2);
  position: relative;
}
.cap{
  position:absolute;
  inset: 16%;
  border-radius: 50%;
  background: radial-gradient(circle at 30% 30%, #3a3a3a, #0f0f0f 65%);
  box-shadow: inset 0 0 0 2px rgba(255,255,255,.12);
}
.marker{
  position:absolute;
  width: 8px;
  height: 22px;
  border-radius: 6px;
  background: rgba(255,255,255,.85);
  top: 10px;
  left: 50%;
  transform: translateX(-50%);
}
</style>
