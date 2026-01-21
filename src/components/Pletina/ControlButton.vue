<template>
  <button class="btn" :style="{ background: color }"></button>
</template>

<script setup>
defineProps({ color: { type: String, required: true } })
</script>

<style scoped>
.btn{
  width: 46px;
  height: 46px;
  border-radius: 10px;
  border: 0;
  box-shadow: inset 0 -6px 0 rgba(0,0,0,.18), 0 10px 14px rgba(0,0,0,.18);
  cursor: pointer;
}
.btn:active{
  transform: translateY(2px);
  box-shadow: inset 0 -3px 0 rgba(0,0,0,.18), 0 6px 10px rgba(0,0,0,.18);
}
</style>
