<template>
  <svg class="mark" viewBox="0 0 64 64" aria-hidden="true">
    <polygon points="6,6 58,6 58,34 50,34 50,14 14,14 14,50 34,50 34,58 6,58" fill="currentColor" />
    <polygon class="mark-gem" points="49,39 59,49 49,59 39,49" fill="var(--accent)" />
  </svg>
</template>

<style scoped>
.mark { display: block; width: 100%; height: 100%; color: #f4f2fa; overflow: visible; }
.mark-gem { transform-box: fill-box; transform-origin: center; }
</style>
