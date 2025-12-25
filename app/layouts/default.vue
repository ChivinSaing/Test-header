<script setup lang="ts">
import AppHeader from '~/components/AppHeader.vue';


// Default layout wrapper
</script>

<template>
  <div class="layout-default">
    <app-header />
    <slot />  <!-- Page content goes here -->
  </div>
</template>