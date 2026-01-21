<template>
  <div class="frame">
    <div class="panel">
      <span class="screw tl"></span>
      <span class="screw tr"></span>
      <span class="screw bl"></span>
      <span class="screw br"></span>

      <div class="layout">
        <section class="left">
          <WaveScreen />
          <div class="speakers">
            <SpeakerGrille />
            <SpeakerGrille />
          </div>
        </section>

        <section class="right">
          <CassetteBay />
          <div class="controls">
            <StatusDisplay />

            <div class="buttons">
              <ControlButton color="#e6d34b" />
              <ControlButton color="#d6453b" />
              <ControlButton color="#3f78d6" />
              <ControlButton color="#2f8c58" />
            </div>

            <div class="knob">
              <RotaryKnob />
            </div>
          </div>
        </section>
      </div>
    </div>
  </div>
</template>

<script setup>
import WaveScreen from "./WaveScreen.vue";
import CassetteBay from "./CassetteBay.vue";
import SpeakerGrille from "./SpeakerGrille.vue";
import StatusDisplay from "./StatusDisplay.vue";
import ControlButton from "./ControlButton.vue";
import RotaryKnob from "./RotaryKnob.vue";
</script>

<style scoped>
.frame{
  width: min(920px, 96vw);
  aspect-ratio: 1192 / 676;
  background: linear-gradient(180deg, #caa06d, #b68454);
  border-radius: 10px;
  padding: 26px;
  box-shadow: 0 18px 40px rgba(0,0,0,.25);
}
.panel{
  position: relative;
  height: 100%;
  background: #f5f5f5;
  border-radius: 10px;
  box-shadow: inset 0 0 0 2px rgba(0,0,0,.2);
  padding: 26px;
}
.screw{
  position:absolute;
  width: 10px; height: 10px;
  border-radius: 50%;
  background: radial-gradient(circle at 30% 30%, #fff, #9a9a9a);
  box-shadow: inset 0 0 0 1px rgba(0,0,0,.25);
}
.tl{top:10px; left:10px}
.tr{top:10px; right:10px}
.bl{bottom:10px; left:10px}
.br{bottom:10px; right:10px}

.layout{
  height: 100%;
  display: grid;
  grid-template-columns: 1fr 1.25fr;
  gap: 22px;
  align-items: stretch;
}
.left{
  display: grid;
  grid-template-rows: 1fr auto;
  gap: 18px;
}
.speakers{
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 18px;
}
.right{
  display: grid;
  grid-template-rows: 1fr auto;
  gap: 18px;
}
.controls{
  display: grid;
  grid-template-columns: 1fr auto;
  grid-template-rows: auto auto;
  gap: 14px 18px;
  align-items: center;
}
.buttons{
  display: flex;
  gap: 12px;
  align-items: center;
}
.knob{
  grid-column: 2 / 3;
  grid-row: 1 / 3;
  display: flex;
  justify-content: center;
  align-items: flex-end;
}
</style>
