<template>
  <Layout>
    <div>
<div class="bg-emerald-600 text-white rounded-xl p-5 mb-6"><h2 class="text-3xl font-bold">Dashboard</h2><p>Kelola data pengguna.</p></div>
      <div class="flex items-center justify-between mb-6">
        <h2 class="text-2xl font-bold text-gray-800">Data Pengguna</h2>
        <RouterLink to="/add" class="bg-blue-600 hover:bg-blue-700 text-white px-4 py-2 rounded-lg text-sm font-semibold transition-colors">
          + Tambah User
        </RouterLink>
      </div>

      <div v-if="loading" class="text-center py-10 text-gray-400">Memuat data...</div>

      <div v-else-if="error" class="bg-red-50 border border-red-200 text-red-600 rounded-xl p-4">
        ⚠️ {{ error }}
      </div>

      <div v-else>
        <div v-if="users.length === 0" class="text-center py-10 text-gray-400">
          Belum ada user. Tambah user baru!
        </div>

        <div class="overflow-x-auto rounded-xl border border-gray-200 shadow-sm">
          <table class="w-full table-auto border-collapse bg-white">
            <thead class="bg-gray-100">
              <tr>
                <th class="border px-4 py-3 text-left text-sm font-semibold text-gray-600">Avatar</th>
                <th class="border px-4 py-3 text-left text-sm font-semibold text-gray-600">Nama</th>
                <th class="border px-4 py-3 text-left text-sm font-semibold text-gray-600">Email</th>
                <th class="border px-4 py-3 text-center text-sm font-semibold text-gray-600">Aksi</th>
              </tr>
            </thead>
            <tbody>
              <tr v-for="user in users" :key="user.id" class="hover:bg-gray-50 transition-colors">
                <td class="border px-4 py-3">
                  <img :src="user.avatar" alt="avatar" class="w-10 h-10 rounded-full object-cover" @error="handleImgError" />
                </td>
                <td class="border px-4 py-3 text-gray-800">{{ user.name }}</td>
                <td class="border px-4 py-3 text-gray-500">{{ user.email }}</td>
                <td class="border px-4 py-3 text-center">
                  <div class="flex justify-center gap-2">
                    <RouterLink :to="`/edit/${user.id}`" class="bg-yellow-400 hover:bg-yellow-500 text-white px-3 py-1 rounded text-xs font-semibold transition-colors">
                      Edit
                    </RouterLink>
                    <button @click="deleteUser(user.id)" class="bg-red-500 hover:bg-red-600 text-white px-3 py-1 rounded text-xs font-semibold transition-colors">
                      Hapus
                    </button>
                  </div>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </div>
  </Layout>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { RouterLink } from 'vue-router'
import Layout from '../components/Layout.vue'

const API_URL = 'https://6a4f81f2f45d5352b6118748.mockapi.io/api/v1/users'

const users = ref([])
const loading = ref(true)
const error = ref(null)

const fetchUsers = async () => {
  loading.value = true
  error.value = null
  try {
    const res = await fetch(API_URL)
    users.value = await res.json()
  } catch (err) {
    error.value = 'Gagal mengambil data user.'
  } finally {
    loading.value = false
  }
}

const deleteUser = async (id) => {
  if (!confirm('Yakin ingin menghapus user ini?')) return
  try {
    await fetch(`${API_URL}/${id}`, { method: 'DELETE' })
    users.value = users.value.filter(u => u.id !== id)
  } catch (err) {
    alert('Gagal menghapus user.')
  }
}

const handleImgError = (e) => {
  e.target.src = 'https://i.pravatar.cc/40'
}

onMounted(fetchUsers)
</script>
