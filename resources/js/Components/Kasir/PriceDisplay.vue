<script setup>
defineProps({
  produk: Object
})
</script>

<template>
  <div class="bg-white p-10 rounded shadow">
    <h1 class="text-3xl font-bold">
      {{ produk.nama }}
    </h1>

    <div class="my-6">
      <span class="text-6xl font-extrabold text-blue-600">
        Rp {{ produk.harga }}
      </span>
    </div>

    <p class="text-xl text-gray-500">
      / {{ produk.satuan }}
    </p>
  </div>
</template>