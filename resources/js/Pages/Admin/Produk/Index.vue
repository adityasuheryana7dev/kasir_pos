<script setup>
import { ref } from 'vue'
import AdminLayout from '@/Layouts/AdminLayout.vue'
import Modal from '@/Components/Modal.vue'

const showModal = ref(false)
</script>

<template>
    <AdminLayout>

        <div class="flex items-center justify-between mb-4">
            <h2 class="text-xl font-bold">Produk</h2>

            <button
                @click="showModal = true"
                class="rounded bg-blue-600 px-4 py-2 text-white hover:bg-blue-700"
            >
                Tambah
            </button>
        </div>

        <table class="w-full rounded bg-white shadow">
            <thead class="bg-gray-100">
                <tr>
                    <th class="p-3 text-left">Nama</th>
                    <th class="p-3 text-left">Harga</th>
                    <th class="p-3 text-left">Satuan</th>
                    <th class="p-3 text-center">Aksi</th>
                </tr>
            </thead>

            <tbody>
                <tr class="border-t">
                    <td class="p-3">Semen</td>
                    <td class="p-3">65000</td>
                    <td class="p-3">Sak</td>
                    <td class="p-3 text-center">
                        Edit
                    </td>
                </tr>
            </tbody>
        </table>

        <!-- Modal -->
        <Modal
            :show="showModal"
            @close="showModal = false"
            max-width="lg"
        >
            <div class="p-6">

                <h2 class="mb-6 text-xl font-bold">
                    Tambah Produk
                </h2>

                <div class="space-y-4">

                    <div>
                        <label class="mb-1 block text-sm font-medium">
                            Nama Produk
                        </label>

                        <input
                            type="text"
                            class="w-full rounded-lg border-gray-300"
                            placeholder="Masukkan nama produk"
                        />
                    </div>

                    <div>
                        <label class="mb-1 block text-sm font-medium">
                            Harga
                        </label>

                        <input
                            type="number"
                            class="w-full rounded-lg border-gray-300"
                            placeholder="Masukkan harga"
                        />
                    </div>

                    <div>
                        <label class="mb-1 block text-sm font-medium">
                            Satuan
                        </label>

                        <select
                            class="w-full rounded-lg border-gray-300"
                        >
                            <option value="">Pilih Satuan</option>
                            <option>Sak</option>
                            <option>Pcs</option>
                            <option>Kg</option>
                        </select>
                    </div>

                </div>

                <div class="mt-6 flex justify-end gap-2">

                    <button
                        @click="showModal = false"
                        class="rounded border px-4 py-2"
                    >
                        Batal
                    </button>

                    <button
                        class="rounded bg-blue-600 px-4 py-2 text-white hover:bg-blue-700"
                    >
                        Simpan
                    </button>

                </div>

            </div>
        </Modal>

    </AdminLayout>
</template>