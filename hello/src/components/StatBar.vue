<template>
  <div class="mb-2">
    <div class="d-flex justify-content-between align-items-center mb-1">
      <span class="fw-bold" style="font-size: 0.7rem; color: #333;">{{ caption }}</span>
      <span class="badge bg-dark" style="font-size: 0.6rem;">{{ Math.round(val) }}%</span>
    </div>
    <div class="progress-container">
      <div 
        class="progress-fill" 
        :style="{ width: val + '%', backgroundColor: color }"
      ></div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'StatBar',
  props: {
    caption: String,
    val: Number,
    color: String
  }
}
</script>

<style scoped>
.progress-container {
  width: 100%;
  height: 8px;
  background-color: #e9ecef;
  border-radius: 4px;
  overflow: hidden;
  border: 1px solid #dee2e6;
}
.progress-fill {
  height: 100%;
  transition: width 0.4s ease-in-out;
}
</style>