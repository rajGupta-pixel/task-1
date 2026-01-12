<script setup>
// Disable SSR for this page - ensures no pre-rendering
definePageMeta({
  ssr: false
});

import { ref, onMounted } from "vue";

const products = ref([]);
const loading = ref(true);

onMounted(async () => {
  try {
    const res = await fetch("https://dummyjson.com/products?limit=12");
    const data = await res.json();
    products.value = data.products;
  } catch (error) {
    console.error("Error fetching products:", error);
  } finally {
    loading.value = false;
  }
});
</script>

<template>

  <div class="page">
  
    <div class="header">
      <h1>Client-Side Rendered Posts (CSR)</h1>
      <p class="subtitle">Products are fetched only on the client. Check "View Source" - products should NOT be in the HTML.</p>
    </div>

    <div v-if="loading" class="loading-container">

      <div class="spinner"></div>
      <p class="loading-text">Loading products on client...</p>

    </div>

    <div v-else class="grid">

      <div class="card" v-for="p in products" :key="p.id">

        <div class="card-image">
          <img :src="p.thumbnail" :alt="p.title" />
        </div>

        <div class="card-content">

          <h3 class="card-title">{{ p.title }}</h3>

          <p class="card-brand">{{ p.brand }}</p>

          <div class="card-footer">

            <span class="card-price">${{ p.price }}</span>
            <span class="card-rating">⭐ {{ p.rating }}</span>

          </div>

          <p class="card-stock" :class="{ 'in-stock': p.stock > 0, 'out-of-stock': p.stock === 0 }">
            {{ p.stock > 0 ? `${p.stock} in stock` : 'Out of stock' }}
          </p>

        </div>

      </div>

    </div>
  </div>
</template>

<style scoped>
.page {
  padding: 20px;
  max-width: 1400px;
  margin: 0 auto;
}

.header {
  margin-bottom: 30px;
}

.header h1 {
  margin: 0 0 10px 0;
  color: #333;
}

.subtitle {
  color: #666;
  font-size: 0.95rem;
  margin: 0;
}

.loading-container {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 60px 20px;
}

.spinner {
  width: 40px;
  height: 40px;
  border: 4px solid #f3f3f3;
  border-top: 4px solid #3498db;
  border-radius: 50%;
  animation: spin 1s linear infinite;
  margin-bottom: 20px;
}

@keyframes spin {
  0% { transform: rotate(0deg); }
  100% { transform: rotate(360deg); }
}

.loading-text {
  color: #888;
  font-style: italic;
}

.grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 24px;
}

.card {
  background: #fff;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.1);
  overflow: hidden;
  transition: transform 0.2s, box-shadow 0.2s;
}

.card:hover {
  transform: translateY(-4px);
  box-shadow: 0 4px 16px rgba(0,0,0,0.15);
}

.card-image {
  width: 100%;
  height: 200px;
  overflow: hidden;
  background: #f5f5f5;
}

.card-image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.card-content {
  padding: 16px;
}

.card-title {
  margin: 0 0 8px 0;
  font-size: 1.1rem;
  font-weight: 600;
  color: #333;
  line-height: 1.4;
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
}

.card-brand {
  margin: 0 0 12px 0;
  color: #666;
  font-size: 0.9rem;
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.card-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 12px;
}

.card-price {
  font-size: 1.3rem;
  font-weight: 700;
  color: #2c3e50;
}

.card-rating {
  font-size: 0.9rem;
  color: #666;
}

.card-stock {
  margin: 0;
  font-size: 0.85rem;
  padding: 4px 8px;
  border-radius: 4px;
  display: inline-block;
}

.card-stock.in-stock {
  background: #d4edda;
  color: #155724;
}

.card-stock.out-of-stock {
  background: #f8d7da;
  color: #721c24;
}
</style>
