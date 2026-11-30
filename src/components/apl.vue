<script setup>
import { onMounted, ref } from 'vue'

const post = ref([])
const loading = ref(true)

onMounted(async () => {
  try {
    const res = await fetch('https://jsonplaceholder.typicode.com/posts')
    post.value = await res.json()
  } catch (err) {
    console.error(err)
  } finally {
    loading.value = false
  }
})
</script>

<template>
  <v-container class="py-8" style="max-width: 600px;">
    <div class="mb-6">
      <h2 class="text-h5 font-weight-bold text-grey-darken-4">List Posts</h2>
      <p class="text-body-2 text-grey-darken-1 mt-1">
        รายการโพสต์ทั้งหมดจาก API
      </p>
    </div>

    <div v-if="loading" class="text-center py-10">
      <v-progress-circular indeterminate color="primary" />
      <p class="text-body-2 text-grey mt-3">กำลังโหลดข้อมูล...</p>
    </div>

    <v-card
      v-else
      v-for="list in post"
      :key="list.id"
      variant="outlined"
      rounded="lg"
      class="mb-3 pa-4 bg-white"
    >
      <div class="d-flex align-center ga-2 mb-2">
        <v-chip size="small" color="primary" variant="tonal">
          #{{ list.id }}
        </v-chip>
        <span class="text-subtitle-1 font-weight-semibold text-grey-darken-4">
          {{ list.title }}
        </span>
      </div>

      <p class="text-body-2 text-grey-darken-2 mb-0" style="line-height: 1.6;">
        {{ list.body }}
      </p>
    </v-card>
  </v-container>
</template>