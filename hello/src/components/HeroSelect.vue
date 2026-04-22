<template>
  <div class="card bg-dark text-white text-center border-0" style="cursor:pointer">
    <img :src="heroData ? heroData.image : '/photos/nobody.png'" class="card-img-top aspect-square">
    <div class="p-1">
      <small style="font-size: 0.7rem;">{{ heroData ? heroData.name : 'EMPTY' }}</small>
    </div>
  </div>
</template>
<script> export default { props: ['heroData'] } </script>
<style scoped> .aspect-square { aspect-ratio: 1/1; object-fit: cover; } </style>