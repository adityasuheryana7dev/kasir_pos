<script setup>
import { ref } from 'vue'
import SearchBox from '@/Components/Kasir/SearchBox.vue'
import PriceDisplay from '@/Components/Kasir/PriceDisplay.vue'

const produk = ref(null)
</script>

<template>
  <div class="w-full max-w-xl text-center">
    <SearchBox @select="produk = $event" />

    <PriceDisplay v-if="produk" :produk="produk" />

    <p v-else class="text-gray-400 mt-10">
      Ketik nama barang untuk melihat harga
    </p>
  </div>
</template>