<template>
  <div>
    <svg-icon icon-class="github" @click="goto" />
  </div>
</template>

<script setup>
const url = ref('https://github.com/642933588/jiron-cloud');

function goto() {
  window.open(url.value)
}
</script>
