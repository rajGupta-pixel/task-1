<script setup>
// This component is client-only - it will not be rendered on the server
// Reviews will only appear after client-side hydration
import { ref, onMounted } from "vue";

const props = defineProps({
  productId: Number
});

const reviews = ref([]);
const loading = ref(true);

onMounted(async () => {
  // Simulate API call to fetch reviews
  // This runs only on the client, so reviews won't be in initial HTML
  try {
    await new Promise(resolve => setTimeout(resolve, 800)); // Simulate network delay
    
    // Generate some sample reviews based on productId
    const sampleReviews = [
      { text: "Excellent quality, highly recommend!", rating: 5, author: "John D." },
      { text: "Great value for money. Very satisfied!", rating: 4, author: "Sarah M." },
      { text: "Good product, meets expectations.", rating: 4, author: "Mike T." },
      { text: "Amazing! Exceeded my expectations.", rating: 5, author: "Emily R." },
      { text: "Decent product, could be better.", rating: 3, author: "David L." }
    ];
    
    // Use productId to get consistent reviews per product
    const reviewCount = 2 + (props.productId % 3); // 2-4 reviews
    reviews.value = sampleReviews.slice(0, reviewCount);
  } catch (error) {
    console.error("Error loading reviews:", error);
  } finally {
    loading.value = false;
  }
});
</script>

<template>
  <div class="reviews">
    <p v-if="loading" class="loading">Loading reviews...</p>
    <div v-else-if="reviews.length === 0" class="no-reviews">
      No reviews yet
    </div>
    <ul v-else class="reviews-list">
      <li v-for="(review, i) in reviews" :key="i" class="review-item">
        <div class="review-header">
          <span class="review-author">{{ review.author }}</span>
          <span class="review-rating">
            <span v-for="n in 5" :key="n" class="star" :class="{ filled: n <= review.rating }">⭐</span>
          </span>
        </div>
        <p class="review-text">{{ review.text }}</p>
      </li>
    </ul>
  </div>
</template>

<style scoped>
.reviews {
  margin-top: 8px;
}

.loading {
  margin: 0;
  font-size: 0.85rem;
  color: #888;
  font-style: italic;
}

.no-reviews {
  margin: 0;
  font-size: 0.85rem;
  color: #999;
  font-style: italic;
}

.reviews-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.review-item {
  margin-bottom: 12px;
  padding-bottom: 12px;
  border-bottom: 1px solid #f0f0f0;
}

.review-item:last-child {
  margin-bottom: 0;
  padding-bottom: 0;
  border-bottom: none;
}

.review-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 6px;
}

.review-author {
  font-size: 0.85rem;
  font-weight: 600;
  color: #555;
}

.review-rating {
  display: flex;
  gap: 2px;
}

.star {
  font-size: 0.75rem;
  opacity: 0.3;
}

.star.filled {
  opacity: 1;
}

.review-text {
  margin: 0;
  font-size: 0.85rem;
  color: #666;
  line-height: 1.4;
}
</style>
