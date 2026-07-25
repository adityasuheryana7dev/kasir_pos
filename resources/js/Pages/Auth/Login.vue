<template>
  <div class="min-h-screen flex items-center justify-center bg-gradient-to-br from-blue-800 to-blue-300">
    <div class="w-full max-w-4xl bg-white rounded-xl shadow-xl grid grid-cols-1 md:grid-cols-2 overflow-hidden">

      <!-- LEFT PANEL -->
    <div class="hidden md:flex flex-col justify-center p-10 text-white relative" style="background-image: url('dist/images/toko.PNG');background-size: cover;background-position: center;">
        <div class="absolute inset-0 bg-blue-900/75"></div>
        <div class="relative z-10 text-center">
        <img
            src="dist/images/LogoAdiJaya.png"
            class="w-20 h-20 mx-auto rounded-full object-cover border border-white shadow"
        />

        <div class="mb-6 mt-3">
            <span class="font-semibold text-lg">Adi Jaya Kasir</span>
        </div>

        <h1 class="text-3xl font-bold mb-3">Hello, welcome!</h1>

        <p class="text-blue-100 mb-6">
            Toko Bahan Bangunan Adi Jaya
        </p>
        </div>
    </div>  

      <!-- RIGHT PANEL (LOGIN) -->
      <div class="p-10 flex flex-col justify-center">
        <h2 class="text-2xl font-bold text-gray-800 mb-6">Login</h2>

        <form @submit.prevent="submit">
          <!-- EMAIL -->
          <div class="mb-4">
            <label class="block text-sm text-gray-600 mb-1">Username</label>
            <input
              v-model="form.username"
              type="text"
              placeholder="Username"
              class="w-full px-4 py-2 border rounded-lg"
            />
          </div>

          <!-- PASSWORD -->
          <div class="mb-4">
            <label class="block text-sm text-gray-600 mb-1">Password</label>
            <input
              v-model="form.password"
              type="password"
              class="w-full px-4 py-2 border rounded-lg focus:ring focus:ring-blue-300"
              placeholder="••••••••"
              required
            />
          </div>
          <!-- LOGIN BUTTON -->
          <button
            type="submit"
            class="w-full bg-gradient-to-r from-blue-600 to-blue-800 text-white py-2 rounded-lg font-semibold hover:opacity-90"
          >
            Login
          </button>
        </form>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue'
import { router } from '@inertiajs/vue3'

const form = reactive({
  email: '',
  password: '',
  remember: false,
})

const submit = () => {
  router.post('/login', form)
}
</script>
