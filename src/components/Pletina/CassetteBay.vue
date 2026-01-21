<template>
  <div class="bay">
    <div class="inner">
      <div class="cassette">
        <div class="label"></div>
        <div class="window">
          <span class="reel"></span>
          <span class="reel"></span>
        </div>
        <div class="holes">
          <span v-for="n in 5" :key="n" class="h"></span>
        </div>
      </div>
    </div>
  </div>
</template>

<style scoped>
.bay{
  border-radius: 18px;
  background: #f7f7f7;
  box-shadow: inset 0 0 0 2px rgba(0,0,0,.15);
  padding: 16px;
}
.inner{
  height: 100%;
  border-radius: 14px;
  background: #ffffff;
  box-shadow: inset 0 0 0 2px rgba(0,0,0,.1);
  display: flex;
  justify-content: center;
  align-items: center;
}
.cassette{
  width: 78%;
  aspect-ratio: 3.2/2.1;
  border-radius: 10px;
  background: #7a63c8;
  box-shadow: 0 12px 18px rgba(0,0,0,.18);
  position: relative;
}
.label{
  position:absolute;
  top: 10%;
  left: 12%;
  right: 12%;
  height: 18%;
  border-radius: 6px;
  background: rgba(255,255,255,.18);
}
.window{
  position:absolute;
  left: 10%;
  right: 10%;
  top: 35%;
  height: 40%;
  border-radius: 8px;
  background: rgba(0,0,0,.22);
  display: flex;
  justify-content: space-around;
  align-items: center;
}
.reel{
  width: 22%;
  aspect-ratio: 1/1;
  border-radius: 50%;
  background: radial-gradient(circle, #111 0 30%, rgba(255,255,255,.35) 31% 33%, #111 34% 100%);
  opacity: .9;
}
.holes{
  position:absolute;
  bottom: 10%;
  left: 12%;
  right: 12%;
  display: flex;
  gap: 10px;
  justify-content: center;
}
.h{
  width: 10px; height: 10px;
  border-radius: 50%;
  background: rgba(0,0,0,.35);
}
</style>
