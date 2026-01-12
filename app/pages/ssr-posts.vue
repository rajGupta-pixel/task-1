<script setup>
// SSR is enabled by default - products will be in initial HTML
const { data: products } = await useFetch(
  "https://dummyjson.com/products?limit=12",
  { server: true }
);
</script>

<template>
  <div class="page">
    <div class="header">
      <h1>Server-Side Rendered Posts (SSR)</h1>
      <p class="subtitle">Products are rendered on the server. Check "View Source" - products SHOULD be in the HTML. Check DevTools Network tab to see TTFB vs client hydration.</p>
    </div>

    <div class="grid">
      <div class="card" v-for="p in products.products" :key="p.id">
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
