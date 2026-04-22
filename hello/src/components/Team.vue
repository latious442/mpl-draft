<template>
  <div class="team-container p-2 p-sm-3" id="team-container">
    <h5 class="text-center mb-3 text-uppercase fw-bold fs-6 fs-sm-5">{{ teamName }}</h5>

    <!-- BAN SECTION -->
    <div class="ban-row row g-1 g-sm-2 justify-content-center mb-4">
      <div
        class="ban-col col-2 col-sm-2"
        v-for="(bHero, i) in Bans"
        :key="'b' + i"
      >
        <HeroBan
          :hero="bHero"
          @click="$emit('request-hero', { side, type: 'ban', index: i })"
          class="ban-img"
        />
      </div>
    </div>

    <!-- PICK SECTION -->
    <div class="pick-row row g-2 justify-content-center">
      <div
        class="pick-col col-6 col-sm-4 col-md-2"
        v-for="(pHero, i) in Heroes"
        :key="'p' + i"
      >
        <HeroSelect
          :heroData="pHero"
          @click="$emit('request-hero', { side, type: 'select', index: i })"
          class="pick-img"
        />
      </div>
    </div>

    <!-- STAT BARS -->
    <div class="stats-panel mt-4 p-2 p-sm-3 bg-white rounded shadow-sm border border-secondary">
      <h6 class="stats-title small fw-bold text-center mb-3 text-muted">
        TEAM COMPOSITION ANALYTICS
      </h6>

      <StatBar
        v-for="stat in statKeys"
        :key="stat.key"
        :caption="stat.label"
        :val="teamAverages[stat.key]"
        :color="stat.color"
        class="stat-bar"
      />
    </div>
  </div>
</template>

<script>
import HeroBan from './HeroBan.vue'
import HeroSelect from './HeroSelect.vue'
import StatBar from './StatBar.vue'

export default {
  name: 'TeamPanel',
  props: {
    teamName: String,
    side: String,
    latestHero: Object
  },
  components: { HeroBan, HeroSelect, StatBar },
  data() {
    return {
      Heroes: Array(5).fill(null),
      Bans: Array(5).fill(null),
      statKeys: [
        { key: 'early-impact', label: 'Early Impact', color: '#e63946', max: 10 },
        { key: 'lategame-potential', label: 'Late Potential', color: '#457b9d', max: 10 },
        { key: 'crowd-control', label: 'Crowd Control', color: '#a8dadc', max: 8 },
        { key: 'push-ability', label: 'Push Ability', color: '#f1faee', max: 10 },
        { key: 'team-coordination', label: 'Coordination', color: '#1d3557', max: 10 }
      ]
    }
  },
  computed: {
    teamAverages() {
      const activeHeroes = this.Heroes.filter(h => h !== null)
      if (activeHeroes.length === 0) {
        const zeros = {}
        this.statKeys.forEach(s => zeros[s.key] = 0)
        return zeros
      }

      const totals = {}
      this.statKeys.forEach(s => totals[s.key] = 0)

      activeHeroes.forEach(hero => {
        const stats = hero.stats || hero
        this.statKeys.forEach(stat => {
          let val = stats[stat.key]
          if (val === undefined) {
            const camelKey = stat.key.replace(/-([a-z])/g, g => g[1].toUpperCase())
            val = stats[camelKey]
          }
          totals[stat.key] += val || 0
        })
      })

      const averages = {}
      this.statKeys.forEach(stat => {
        let avg = totals[stat.key] / activeHeroes.length
        avg = (avg / stat.max) * 100
        averages[stat.key] = Math.min(100, Math.max(0, avg))
      })

      return averages
    }
  },
  watch: {
    latestHero: {
      handler(val) {
        if (!val || !val.target) return
        if (val.target.side !== this.side) return

        let heroWithStats = { ...val }
        if (!heroWithStats.stats) {
          const flatStats = {}
          this.statKeys.forEach(stat => {
            const camelKey = stat.key.replace(/-([a-z])/g, g => g[1].toUpperCase())
            if (val[camelKey] !== undefined) flatStats[stat.key] = val[camelKey]
            else if (val[stat.key] !== undefined) flatStats[stat.key] = val[stat.key]
          })
          heroWithStats.stats = Object.keys(flatStats).length ? flatStats : this.getDefaultStats()
        }

        if (val.target.type === 'ban') {
          this.Bans[val.target.index] = heroWithStats
        } else {
          this.Heroes = [
            ...this.Heroes.slice(0, val.target.index),
            heroWithStats,
            ...this.Heroes.slice(val.target.index + 1)
          ]
        }
      },
      deep: true
    }
  },
  methods: {
    getDefaultStats() {
      const def = {}
      this.statKeys.forEach(s => def[s.key] = 0)
      return def
    }
  }
}
</script>

<style scoped>
/* Base improvements for small screens */
.team-container {
  max-width: 100%;
  overflow-x: hidden;
}

/* Ensure ban images scale down on very small devices */
.ban-img :deep(img),
.pick-img :deep(img) {
  max-width: 100%;
  height: auto;
  display: block;
}

/* Ban row: keep 5 items in one row, but allow slight scaling */
.ban-col {
  padding: 0 2px;
}

/* Pick row: on mobile (xs) we use col-6 → 2 per row */
/* On tablet (sm) col-4 → 3 per row */
/* On desktop (md) col-2 → 5 per row (with some empty space) */
.pick-col {
  padding: 0 4px;
}

/* Stats panel adjustments */
.stats-title {
  font-size: 0.75rem; /* 12px */
  letter-spacing: 0.5px;
}

/* Reduce bar component spacing on mobile */
.stat-bar {
  margin-bottom: 0.5rem;
}

/* Small screen media query (iPhone 12/13 width ≤ 390px) */
@media (max-width: 576px) {
  .team-container {
    padding: 0.5rem !important;
  }

  .ban-row {
    margin-bottom: 1rem !important;
  }

  .stats-panel {
    margin-top: 1rem !important;
    padding: 0.75rem !important;
  }

  .stats-title {
    font-size: 0.65rem;
    margin-bottom: 0.5rem !important;
  }

  /* Force bar component labels to be smaller */
  .stat-bar :deep(.bar-label) {
    font-size: 0.7rem;
  }

  .stat-bar :deep(.bar-value) {
    font-size: 0.7rem;
  }

  /* Reduce heading size */
  h5 {
    font-size: 1rem;
  }
}

/* Tablet and up: increase ban size a bit */
@media (min-width: 768px) {
  .ban-col {
    padding: 0 4px;
  }
}
</style>
