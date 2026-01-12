
<script setup>
import { ref } from 'vue';

const path = ref([
  { id: 1, name: 'CSR Posts', path: '/csr-posts' },
  { id: 2, name: 'SSR Posts', path:  '/ssr-posts' },
  { id: 3, name: 'Mixed Posts', path: '/mixed-posts' }
]);
</script>

<template>
  <div class="home">
    <h1>Rendering Types Demo</h1>

    <ul class="nav">

      <li v-for="item in path" :key="item.id">

        <NuxtLink :to="item.path">
          {{ item.name }}
        </NuxtLink>
        
      </li>

    </ul>
  </div>
</template>

<style scoped>
.home {
  padding: 20px;
  text-align: center;
}

.nav {
  list-style: none;
  display: flex;
  justify-content: center;
  gap: 20px;
  margin-top: 20px;
}

.nav li {
  padding: 8px 14px;
  background: #fff;
  border-radius: 6px;
  box-shadow: 0 2px 6px rgba(0,0,0,0.1);
}
</style>
