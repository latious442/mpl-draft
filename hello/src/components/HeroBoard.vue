<template>
  <div class="container-fluid py-3 shadow" id="board">
    <div class="row g-2 mb-3">
      <div class="col-md-7">
        <input v-model="searchQuery" class="form-control form-control-sm bg-dark text-white border-info" placeholder="Search Hero...">
      </div>
      <div class="col-md-5">
        <select v-model="selectedRole" class="form-select form-select-sm bg-dark text-white border-info">
          <option value="all">All Roles</option>
          <option value="a">Assassin</option>
          <option value="t">Tank</option>
          <option value="m">Mage</option>
          <option value="l">Marksman</option>
          <option value="s">Support</option>
          <option value="f">Fighter</option>
        </select>
      </div>
    </div>
    
    <div class="row g-2 overflow-auto" style="max-height: 480px;">
      <div class="col-3 col-md-2" v-for="hero in filteredHeroes" :key="hero.id">
        <div 
          class="hero-card p-1 text-center" 
          :class="{ 'is-taken': disabledIds.includes(hero.id) }"
          @click="!disabledIds.includes(hero.id) && $emit('select', hero)"
        >
          <div class="hero-img-container">
            <img :src="hero.image" class="img-fluid rounded-circle border border-2 border-info">
          </div>
          <small class="d-block text-white mt-1" style="font-size: 0.65rem;">{{ hero.name }}</small>
        </div>
      </div>
    </div>
    <button class="btn btn-outline-light btn-sm w-100 mt-3" @click="$emit('close')">Cancel</button>
  </div>
</template>

<script>
import data from '../database/Data.json'

export default {
  props: ['disabledIds'],
  data() {
    return { allHeroes: [], searchQuery: "", selectedRole: "all" }
  },
  computed: {
    filteredHeroes() {
      return this.allHeroes.filter(h => {
        const nameMatch = h.name.toLowerCase().includes(this.searchQuery.toLowerCase());
        const roleMatch = this.selectedRole === "all" || (h.role && h.role.includes(this.selectedRole));
        return nameMatch && roleMatch;
      });
    }
  },
  mounted() {
    this.allHeroes = data.heroes;
  }
}
</script>

<style scoped>
#board { background: #044557; border-radius: 15px; border: 1px solid #0dcaf0; }
.is-taken { opacity: 0.1; filter: grayscale(100%); cursor: not-allowed; pointer-events: none; }
.hero-card { cursor: pointer; transition: transform 0.2s; }
.hero-card:hover { transform: scale(1.1); }
.hero-img-container { width: 45px; height: 45px; margin: 0 auto; }
</style>