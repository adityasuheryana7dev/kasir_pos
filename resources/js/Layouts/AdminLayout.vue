<script setup>
import { usePage } from '@inertiajs/vue3'

const page = usePage()

const isActive = (url) => {
  return page.url.startsWith(url)
}
</script>

<template>
  <div class="flex min-h-screen bg-gray-100">
    <!-- SIDEBAR -->
    <aside class="w-64 bg-gradient-to-b from-gray-900 to-gray-800 text-white">
      
      <!-- LOGO -->
      <div class="flex items-center gap-3 px-6 py-5 border-b border-gray-700">
        <img
          src="dist/images/LogoAdiJaya.png"
          alt="Logo"
          class="w-10 h-10 rounded-full object-cover border border-white"
        />
        <span class="font-semibold text-lg">
          Administrator
        </span>
      </div>

      <!-- MENU -->
      <nav class="px-4 py-4 space-y-1 text-sm">
        <a
          href="/dashboard"
          :class="[
            'flex items-center gap-3 px-4 py-2 rounded transition',
            isActive('/dashboard')
              ? 'bg-blue-600 text-white'
              : 'text-gray-300 hover:bg-gray-700'
          ]"
        >
          <span>📊</span>
          <span>Dashboard</span>
        </a>

        <a
          href="/produk"
          :class="[
            'flex items-center gap-3 px-4 py-2 rounded transition',
            isActive('/produk')
              ? 'bg-blue-600 text-white'
              : 'text-gray-300 hover:bg-gray-700'
          ]"
        >
          <span>📦</span>
          <span>Produk</span>
        </a>
      </nav>
    </aside>

    <!-- CONTENT -->
    <main class="flex-1 p-6">
      <slot />
    </main>
  </div>
</template>