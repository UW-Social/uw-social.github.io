<template>
  <div class="events-page">
    <div class="overlapping-page">

      <div class="events-layout">

        <!-- LEFT SIDEBAR -->
        <EventSidebar
          :search="searchQuery"
          :sort="sortType"
          :category="categoryFilter"
          @update:search="handleSearchUpdate"
          @update:sort="sortType = $event"
          @update:category="categoryFilter = $event"
        />

        <!-- RIGHT CONTENT -->
        <div class="events-content">
          <div v-if="userStore.isAdmin" class="review-toolbar">
            <router-link :to="{ name: 'ImportReview' }" class="review-link">
              Review activities
            </router-link>
          </div>
          <EventList
            :category="categoryFilter"
            :search="searchQuery"
            :sort="sortType"
            @open-card="handleEventClick"
          />
        </div>

      </div>

    </div>

    <BackToTop />
  </div>
</template>

<style scoped>
.events-page {
  min-height: 100vh;
  background: var(--color-white);
}

.overlapping-page {
  padding-top: calc(var(--navbar-height) - var(--spacing-2xl));
}

/* 🔥 FIXED LAYOUT CORE */
.events-layout {
  display: flex;
  align-items: flex-start; /* prevents vertical weird centering */
  min-height: calc(100vh - var(--navbar-height));
}

/* RIGHT SIDE (EVENTS) */
.events-content {
  flex: 1;
  padding: 0 var(--spacing-3xl);
  min-width: 0; /* IMPORTANT: prevents overflow pushing sidebar */
}

.review-toolbar {
  display: flex;
  justify-content: flex-end;
  margin-bottom: 12px;
}

.review-link {
  display: inline-flex;
  align-items: center;
  min-height: 44px;
  padding: 0 16px;
  border: 1px solid var(--color-primary);
  border-radius: 999px;
  color: var(--color-primary);
  font-size: 0.9rem;
  font-weight: 700;
  text-decoration: none;
}

.review-link:hover,
.review-link:focus-visible {
  background: var(--color-primary);
  color: var(--color-white);
}

/* MOBILE FIX */
@media (max-width: 768px) {
  .events-layout {
    flex-direction: column;
  }

  .events-content {
    width: 100%;
    box-sizing: border-box;
    padding: var(--spacing-md);
  }
}
</style>

<script setup lang="ts">
import { ref, watch } from 'vue';
import { useRoute, useRouter } from 'vue-router';

import EventList from '../components/EventList.vue';
import EventSidebar from '../components/EventSidebar.vue';
import BackToTop from '../components/BackToTop.vue';
import { useUserStore } from '../stores/user';

import type { Event } from '../types/event';

const route = useRoute();
const router = useRouter();
const userStore = useUserStore();

const categoryFilter = ref<string | null>(null);
const searchQuery = ref(normalizeQueryParam(route.query.q));
const sortType = ref<'soonest' | 'newly-added' | 'online'>('soonest');

function normalizeQueryParam(value: unknown): string {
  if (Array.isArray(value)) return String(value[0] ?? '').trim();
  return String(value ?? '').trim();
}

const handleSearchUpdate = (value: string) => {
  searchQuery.value = value;

  const nextQuery = { ...route.query };
  const trimmed = value.trim();

  if (trimmed) {
    nextQuery.q = trimmed;
  } else {
    delete nextQuery.q;
  }

  router.replace({
    path: route.path,
    query: nextQuery,
  });
};

const handleEventClick = (event: Event) => {
  router.push({
    path: `/events/${event.id}`,
    query: { returnTo: route.fullPath },
  });
};

watch(
  () => route.query.q,
  (query) => {
    searchQuery.value = normalizeQueryParam(query);
  }
);
</script>
