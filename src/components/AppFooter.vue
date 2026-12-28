<script setup lang="ts">
const year = new Date().getFullYear()
</script>

<template>
  <footer class="footer">
    <div class="container">
      <p>© {{ year }} cueva.dev · Guayaquil, Ecuador</p>
    </div>
  </footer>
</template>

<style scoped>
.footer {
  padding-block: 32px;
  border-top: 1px solid var(--color-border);
  color: var(--color-text-muted);
  font-size: 0.875rem;
}
</style>
