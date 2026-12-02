<script setup lang="ts">

function showNativeSideButtons() {
  console.log("Show")
  window.CallBridge.invoke("ShowNativeButtons")
}

function hideNativeSideButtons() {
  console.log("Hide")
  window.CallBridge.invoke("HideNativeButtons")
}
</script>

<template>
  <div class="bg-red-500 mb-1">Hello World!</div>
  <div class="flex gap-3 m-1">
    <button class="bg-gray-500 rounded-md cursor-pointer" @click="showNativeSideButtons()">Show native buttons</button>
    <button class="bg-gray-500 rounded-md cursor-pointer" @click="hideNativeSideButtons()">Hide native buttons</button>
  </div>
</template>