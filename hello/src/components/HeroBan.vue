<template>
  <div class="ban-slot" @click="$emit('click')">
    <div class="ban-card border border-danger bg-dark position-relative overflow-hidden">
      <!-- If hero exists, show image. If not, show placeholder -->
      <img 
        :src="hero ? hero.image : '/photos/nobody.png'" 
        class="img-fluid ban-img"
        :class="{ 'grayscale': hero }"
      >
      <!-- Red X Overlay for banned heroes -->
      <div v-if="hero" class="ban-overlay d-flex align-items-center justify-content-center">
        <span class="text-danger fw-bold">✖</span>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  props: ['hero'] // This 'hero' comes from the Bans array in Team.vue
}
</script>

<style scoped>
.ban-card {
  width: 100%;
  aspect-ratio: 1/1;
  cursor: pointer;
  border-radius: 4px;
}
.ban-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
.grayscale {
  filter: grayscale(100%) brightness(0.4);
}
.ban-overlay {
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  background: rgba(255, 0, 0, 0.1);
  font-size: 1.2rem;
}
</style>