<script setup lang="ts">
import { RouterLink } from 'vue-router'
</script>

<template>
  <header class="header container">
    <RouterLink to="/" class="header__brand">cueva.dev</RouterLink>
    <nav aria-label="Main">
      <ul class="header__links">
        <li><RouterLink to="/">Home</RouterLink></li>
        <li><RouterLink to="/francisco">Francisco</RouterLink></li>
      </ul>
    </nav>
  </header>
</template>

<style scoped>
.header {
  display: flex;
  flex-wrap: wrap;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  padding-block: 20px;
}

.header__brand {
  font-weight: 700;
  text-decoration: none;
}

.header__links {
  display: flex;
  gap: 24px;
}

.header__links .router-link-exact-active {
  font-weight: 600;
}
</style>
