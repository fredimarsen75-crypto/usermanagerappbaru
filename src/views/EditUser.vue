<template>
  <Layout>
    <div class="max-w-md mx-auto">
      <h2 class="text-2xl font-bold text-gray-800 mb-6">Edit User</h2>

      <div v-if="loading" class="text-center py-10 text-gray-400">Memuat data...</div>

      <div v-else class="bg-white rounded-2xl border border-gray-200 shadow-sm p-6 space-y-4">
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">Nama</label>
          <input v-model="form.name" type="text" class="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-400" />
        </div>

        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">Email</label>
          <input v-model="form.email" type="email" class="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-400" />
        </div>

        <div>
          <label class="block text-sm font-medium text-gray-700 mb-1">Avatar (URL)</label>
          <input v-model="form.avatar" type="text" class="w-full border border-gray-300 rounded-lg px-3 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-400" />
        </div>

        <div class="flex gap-3 pt-2">
          <button @click="updateUser" :disabled="isLoading" class="flex-1 bg-blue-600 hover:bg-blue-700 disabled:bg-blue-300 text-white font-semibold py-2 rounded-lg transition-colors">
            {{ isLoading ? 'Menyimpan...' : 'Update' }}
          </button>
          <RouterLink to="/" class="flex-1 text-center bg-gray-100 hover:bg-gray-200 text-gray-700 font-semibold py-2 rounded-lg transition-colors">
            Batal
          </RouterLink>
        </div>

        <div v-if="successMsg" class="bg-green-50 border border-green-200 text-green-700 rounded-xl p-3 text-sm">
          ✅ {{ successMsg }}
        </div>
        <div v-if="errorMsg" class="bg-red-50 border border-red-200 text-red-600 rounded-xl p-3 text-sm">
          ⚠️ {{ errorMsg }}
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { RouterLink, useRouter, useRoute } from 'vue-router'
import Layout from '../components/Layout.vue'

const API_URL = 'https://6a4f81f2f45d5352b6118748.mockapi.io/api/v1/users'
const router = useRouter()
const route = useRoute()

const form = ref({ name: '', email: '', avatar: '' })
const loading = ref(true)
const isLoading = ref(false)
const successMsg = ref('')
const errorMsg = ref('')

onMounted(async () => {
  try {
    const res = await fetch(`${API_URL}/${route.params.id}`)
    const data = await res.json()
    form.value = { name: data.name, email: data.email, avatar: data.avatar }
  } catch {
    errorMsg.value = 'Gagal mengambil data user.'
  } finally {
    loading.value = false
  }
})

const updateUser = async () => {
  isLoading.value = true
  errorMsg.value = ''
  try {
    await fetch(`${API_URL}/${route.params.id}`, {
      method: 'PUT',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify(form.value)
    })
    successMsg.value = 'User berhasil diupdate!'
    setTimeout(() => router.push('/'), 1000)
  } catch {
    errorMsg.value = 'Gagal mengupdate user.'
  } finally {
    isLoading.value = false
  }
}
</script>