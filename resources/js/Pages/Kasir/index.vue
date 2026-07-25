<script setup>
import { ref } from 'vue'
import KasirLayout from '@/Layouts/KasirLayout.vue'
import DisplayHarga from './DisplayHarga.vue'
import Transaksi from './Transaksi.vue'

const mode = ref('display') // display | transaksi
</script>

<template>
  <KasirLayout>
    <DisplayHarga v-if="mode === 'display'" />
    <Transaksi v-if="mode === 'transaksi'" />

    <!-- tombol kecil untuk switch mode -->
    <button
      class="fixed bottom-4 right-4 text-xs text-gray-400"
      @click="mode = mode === 'display' ? 'transaksi' : 'display'"
    >
      mode
    </button>
  </KasirLayout>
</template>