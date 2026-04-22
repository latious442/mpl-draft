<template>
  <div>
    <StatBar v-for="(value, key) in stats" :key="key" :caption="key.replace('-', ' ')" :val="value" />
  </div>
</template>

<script>
import StatBar from './StatBar.vue'
export default {
  components: { StatBar },
  props: ['stats']
}
</script>
