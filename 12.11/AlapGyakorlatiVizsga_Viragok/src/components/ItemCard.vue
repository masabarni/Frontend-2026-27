<script setup lang="ts">
import { computed } from 'vue'
import type { BookItem } from '../stores/itemStore'

const props = defineProps<{
  item: BookItem
}>()

const emit = defineEmits<{
  (e: 'details', id: string | number): void
}>()

// Közvetlen, tiszta hivatkozások a JSON struktúrára
const id = computed(() => props.item.id)
const type = computed(() => props.item.type)
const name = computed(() => props.item.name)
const photo = computed(() => props.item.photo)
</script>

<template>
  <div class="card h-100 shadow-sm">
    <!-- Könyv borítóképe a JSON-ből -->
    <img v-if="photo" :src="photo" :alt="name" class="card-img-top object-fit-cover" style="height: 250px;" />
    <div v-else class="bg-secondary-subtle text-center p-5 text-muted">Nincs borítókép</div>

    <div class="card-body d-flex flex-column">
      <!-- Cím és Szerző -->
      <h5 class="card-title mb-1">{{ name }}</h5>
      <p class="text-muted small mb-3">Tipusa:{{ type }}</p>

      <!-- Navigáció a külön részletek lapra; kattintáskor a szülő is értesül -->
      <RouterLink :to="'/items/' + id" class="btn btn-primary mt-auto w-100" @click="emit('details', id)">
        Részletek
      </RouterLink>
    </div>
  </div>
</template>
