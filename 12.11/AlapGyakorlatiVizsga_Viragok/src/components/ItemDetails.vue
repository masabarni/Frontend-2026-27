<script setup lang="ts">
import type { BookItem } from '../stores/itemStore'

defineProps<{
  item: BookItem
}>()
</script>

<template>
  <section class="card card-body mt-4">
    <h2>{{ item.name }}</h2>
    <p class="text-muted mb-2">Tipusa: {{ item.type }}</p>
    <p v-if="item.description">{{ item.description }}</p>
  </section>
</template>
