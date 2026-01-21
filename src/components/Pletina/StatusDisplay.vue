<template>
  <div class="wrap">
    <div class="display">
      <span class="txt">WAITING DATA</span>
    </div>
    <div class="row">
      <span class="led" v-for="n in 4" :key="n"></span>
    </div>
  </div>
</template>

<style scoped>
.wrap{ display: grid; gap: 10px; }
.display{
  height: 46px;
  border-radius: 10px;
  background: #fbfbfb;
  box-shadow: inset 0 0 0 2px rgba(0,0,0,.2);
  display:flex;
  align-items:center;
  padding: 0 14px;
}
.txt{
  font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
  letter-spacing: .12em;
  font-size: 14px;
  color: rgba(0,0,0,.65);
}
.row{ display:flex; gap: 10px; align-items: center; padding-left: 8px; }
.led{
  width: 12px; height: 12px;
  border-radius: 50%;
  background: #c44;
  box-shadow: 0 0 0 2px rgba(0,0,0,.08), 0 0 10px rgba(255,80,80,.25);
}
</style>
