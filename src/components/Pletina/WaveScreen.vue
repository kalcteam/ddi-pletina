<template>
  <div class="crt">
    <svg class="wave" viewBox="0 0 300 160" preserveAspectRatio="none">
      <polyline
        points="10,90 40,80 70,100 100,70 130,95 160,85 190,105 220,75 250,90 290,80"
        fill="none"
        stroke="#8dffb1"
        stroke-width="4"
        stroke-linecap="round"
        stroke-linejoin="round"
      />
    </svg>
    <div class="glow"></div>
  </div>
</template>

<style scoped>
.crt{
  position: relative;
  border-radius: 18px;
  background: #141414;
  box-shadow:
    inset 0 0 0 8px #efefef,
    inset 0 0 0 11px rgba(0,0,0,.15),
    0 10px 18px rgba(0,0,0,.18);
  overflow: hidden;
}
.wave{
  position: absolute;
  inset: 14% 10%;
  filter: drop-shadow(0 0 10px rgba(141,255,177,.35));
  animation: drift 2.6s ease-in-out infinite;
}
.glow{
  position: absolute;
  inset: 0;
  background: radial-gradient(circle at 50% 45%, rgba(90,255,160,.12), transparent 55%);
}
@keyframes drift{
  0%,100%{ transform: translateX(0) }
  50%{ transform: translateX(10px) }
}
</style>
