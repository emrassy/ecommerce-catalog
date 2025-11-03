<template>
  <div id="app">
    <div class="container" :class="getContainerClass()">
      <ProductCard @category-change="updateCategory" />
    </div>
  </div>
</template>

<script>
import ProductCard from './components/ProductCard.vue'

export default {
  name: 'App',
  components: {
    ProductCard
  },
  data() {
    return {
      currentCategory: ''
    }
  },
  methods: {
    updateCategory(category) {
      this.currentCategory = category
    },
    getContainerClass() {
      if (this.currentCategory === "men's clothing") {
        return 'men-background'
      } else if (this.currentCategory === "women's clothing") {
        return 'women-background'
      } else if (this.currentCategory === 'unavailable') {
        return 'unavailable-background'
      }
      return ''
    }
  }
}
</script>

<style>
#app {
  font-family: Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  min-height: 100vh;
}

body {
  margin: 0;
  padding: 0;
}
</style>