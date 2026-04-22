<template>
  <div style="background-image:linear-gradient(to right, #1a1a1a, #0a1a3a); min-height:100vh; padding: 20px 0;">
    <div class="container-fluid">
      
      <div class="row g-3 flex-nowrap flex-lg-wrap">
        <div class="col-6 col-lg-3">
          <Team teamName="Blue Team" side="left" :latestHero="globalHeroSignal" @request-hero="openBoard" />
        </div>

        
        <div class="col-lg-6" :class="{ 'd-none': !showBoard, 'd-lg-block': !showBoard }">
          <div v-if="showBoard" class="board-wrapper">
            <HeroBoard 
              :disabledIds="takenIds" 
              @select="handleHeroPick" 
              @close="showBoard = false" 
            />
          </div>
          <div v-else class="text-center text-white mt-5 pt-5">
            <h2 class="display-6">PHASE: {{ activeRequest?.type === 'ban' ? 'BANNING' : 'PICKING' }}</h2>
            <p class="text-info">Select a slot on either team to continue</p>
          </div>
        </div>

        <div class="col-6 col-lg-3">
          <Team teamName="Red Team" side="right" :latestHero="globalHeroSignal" @request-hero="openBoard" />
        </div>
      </div>
    </div>
  </div>
</template>

<script>
import HeroBoard from './components/HeroBoard.vue'
import Team from './components/Team.vue'

export default {
  name: 'App',
  components: { 
    HeroBoard, 
    Team 
  },
  data() {
    return {
      showBoard: false,
      takenIds: [], 
      globalHeroSignal: null,
      activeRequest: null // { side, type, index }
    }
  },
  methods: {
    openBoard(requestData) {
      this.activeRequest = requestData;
      this.showBoard = true;
    },
    handleHeroPick(hero) {
      this.takenIds.push(hero.id);
      // Signal contains hero data + target destination
      this.globalHeroSignal = { ...hero, target: this.activeRequest };
      this.showBoard = false;
    }
  }
}
</script>

<style scoped>
/* Ensure teams stay side-by-side on mobile */
@media (max-width: 991px) {
  .row {
    flex-wrap: nowrap !important;
  }
  
  .col-6 {
    min-width: 160px;
  }
}

/* Make board full width on mobile when shown */
@media (max-width: 991px) {
  .board-wrapper {
    position: fixed;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
    width: 95vw;
    max-width: 500px;
    z-index: 1000;
    background: #044557;
    border-radius: 15px;
    box-shadow: 0 0 30px rgba(0,0,0,0.8);
  }
}

/* Add horizontal scroll if needed on very small screens */
.container-fluid {
  overflow-x: auto;
  -webkit-overflow-scrolling: touch;
}
</style>
