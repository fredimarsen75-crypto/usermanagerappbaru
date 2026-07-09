<template>
  <Layout>
    <h2 class="text-2xl font-bold mb-4">Edit User</h2>

    <div v-if="loading" class="text-center text-gray-500 py-4">
      Memuat data user...
    </div>

    <form v-else @submit.prevent="updateUser" class="space-y-4 max-w-md mx-auto">
      <div>
        <label class="block mb-1 font-medium">Nama:</label>
        <input v-model="form.name" class="w-full border p-2 rounded" required />
      </div>

      <div>
        <label class="block mb-1 font-medium">Email:</label>
        <input v-model="form.email" type="email" class="w-full border p-2 rounded" required />
      </div>

      <div>
        <label class="block mb-1 font-medium">Avatar (URL):</label>
        <input v-model="form.avatar" type="text" class="w-full border p-2 rounded" />
      </div>

      <button type="submit" class="bg-green-600 hover:bg-green-700 text-white px-4 py-2 rounded">
        Update
      </button>
    </form>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import Layout from '../components/Layout.vue'
import { API_URL } from '../config.js'

const route = useRoute()
const router = useRouter()
const form = ref({ name: '', email: '', avatar: '' })
const loading = ref(true)

onMounted(async () => {
  const res = await fetch(`${API_URL}/${route.params.id}`)
  const data = await res.json()
  form.value = { ...data }
  loading.value = false
})

const updateUser = async () => {
  await fetch(`${API_URL}/${route.params.id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(form.value)
  })
  router.push('/')
}
</script>
