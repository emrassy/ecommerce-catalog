<template>
  <div class="product-wrapper">
    <!-- Loading State -->
    <div v-if="isLoading" class="loading-container">
      <div class="spinner"></div>
      <p>Loading product...</p>
    </div>

    <!-- Product Card -->
    <div v-else :class="getCardClass()" :key="product.id">
      
      <!-- Men's Clothing Page -->
      <div v-if="product.category === `men's clothing`" class="product-content men-layout">
        <div class="product-image">
          <img :src="product.image" :alt="product.title" />
        </div>
        <div class="product-details">
          <h2 class="product-title">{{ product.title }}</h2>
          <p class="product-category">{{ product.category }}</p>

          <!-- Rating -->
          <div class="rating" v-if="product.rating">
            <span
              v-for="n in 5"
              :key="n"
              class="star"
              :class="{ filled: n <= Math.round(product.rating.rate) }"
            >★</span>
            <span class="rating-count">{{ product.rating.rate }}</span>
          </div>

          <p class="product-description">{{ product.description }}</p>
          <p class="product-price">${{ product.price }}</p>

          <div class="button-group">
            <button class="btn-primary" @click="buyNow">Buy now</button>
            <button class="btn-secondary" @click="nextProduct">Next product</button>
          </div>
        </div>
      </div>

      <!-- Women's Clothing Page -->
      <div v-else-if="product.category === `women's clothing`" class="product-content women-layout">
        <div class="product-image">
          <img :src="product.image" :alt="product.title" />
        </div>
        <div class="product-details">
          <h2 class="product-title">{{ product.title }}</h2>
          <p class="product-category">{{ product.category }}</p>

          <!-- Rating -->
          <div class="rating" v-if="product.rating">
            <span
              v-for="n in 5"
              :key="n"
              class="star"
              :class="{ filled: n <= Math.round(product.rating.rate) }"
            >★</span>
            <span class="rating-count">{{ product.rating.rate }}</span>
          </div>

          <p class="product-description">{{ product.description }}</p>
          <p class="product-price">${{ product.price }}</p>

          <div class="button-group">
            <button class="btn-primary women-btn" @click="buyNow">Buy now</button>
            <button class="btn-secondary" @click="nextProduct">Next product</button>
          </div>
        </div>
      </div>

      <!-- Unavailable Product Page -->
      <div v-else class="unavailable-content">
        <div class="unavailable-icon">
          <div class="sad-face">
            <!-- Eyebrows -->
            <div class="eyebrow eyebrow-left"></div>
            <div class="eyebrow eyebrow-right"></div>

            <!-- Eyes -->
            <div class="eye eye-left"></div>
            <div class="eye eye-right"></div>

            <!-- Mouth -->
            <div class="mouth">
              <svg viewBox="0 0 800 300" xmlns="http://www.w3.org/2000/svg">
                <path
                  d="M 80 220 Q 400 50, 720 220"
                  stroke="#777"
                  stroke-width="50"
                  stroke-linecap="round"
                  fill="none"
                />
              </svg>
            </div>
          </div>
        </div>

        <p class="unavailable-text">This product is unavailable to show</p>
        <button class="btn-next-unavailable" @click="nextProduct">Next product</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProductCard',
  data() {
    return {
      product: {
        category: '',
        title: '',
        image: '',
        description: '',
        price: '',
        rating: { rate: 0, count: 0 },
      },
      currentIndex: 1,
      isLoading: false,
    };
  },
  mounted() {
    this.fetchProduct();
  },
  methods: {
    async fetchProduct() {
      this.isLoading = true;

      try {
        const response = await fetch(`https://fakestoreapi.com/products/${this.currentIndex}`);
        const data = await response.json();

        if (data.category === "men's clothing" || data.category === "women's clothing") {
          this.product = data;
        } else {
          this.product = { category: 'unavailable' };
        }
        
        this.$emit('category-change', this.product.category);
      } catch (error) {
        console.error('Error fetching product:', error);
      } finally {
        this.isLoading = false;
      }
    },

    nextProduct() {
      this.currentIndex = this.currentIndex >= 20 ? 1 : this.currentIndex + 1;
      this.fetchProduct();
    },

    buyNow() {
      alert('Product added to cart!');
    },

    getCardClass() {
      if (this.product.category === "men's clothing") {
        return 'product-card men-section';
      } else if (this.product.category === "women's clothing") {
        return 'product-card women-section';
      } else {
        return 'product-card unavailable-section';
      }
    },
  },
};
</script>

<style src="@/assets/styles/product.css"></style>
