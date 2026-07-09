<template>
  <Layout>
    <h2 class="text-2xl font-bold mb-4">Tambah User</h2>

    <form @submit.prevent="submit" class="space-y-4 max-w-md mx-auto">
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
        Simpan
      </button>
    </form>
  </Layout>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'
import Layout from '../components/Layout.vue'
import { API_URL } from '../config.js'

const router = useRouter()
const form = ref({ name: '', email: '', avatar: '' })

const submit = async () => {
  // Jika avatar dikosongkan, pakai avatar acak dari pravatar
  if (!form.value.avatar) {
    form.value.avatar = `https://i.pravatar.cc/150?u=${Date.now()}`
  }

  await fetch(API_URL, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(form.value)
  })

  router.push('/')
}
</script>
