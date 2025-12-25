<script setup lang="ts">
import { ref } from 'vue'

const balance = ref<number>(1000)
const isOpen = ref<boolean>(false)

const toggle = () => {
    isOpen.value = !isOpen.value
}

interface DropdownItem {
    iconUrl: string
    bgColor: string
    amount: string
    hasBorder?: boolean // optional, for the bottom border on the last non-button item
}

const dropdownItems = ref<DropdownItem[]>([
    {
        iconUrl: 'https://www.shutterstock.com/image-vector/game-3d-gold-silver-bronze-260nw-680177866.jpg',
        bgColor: 'bg-gray-400',
        amount: '20.000',
        hasBorder: true
    },
    {
        iconUrl: 'https://static.vecteezy.com/system/resources/thumbnails/032/846/270/small/game-level-up-badge-icon-bonus-rank-reward-emblem-with-golden-raising-arrow-violet-award-ribbon-and-shield-png.png',
        bgColor: 'bg-purple-700',
        amount: '20.000'
    }
])
</script>

<template>
    <div class="relative">
        <!-- Main Balance Row (always visible) -->
        <div class="flex items-center gap-3 rounded-full">
            <!-- Balance -->
            <span class="text-black font-bold text-xl">
                {{ balance.toLocaleString('vi-VN') }}
            </span>
            <!-- Toggle Button (shows × only when open) -->
            <button @click="toggle"
                class="ml-auto w-8 h-8 bg-yellow-300 rounded-full flex items-center justify-center text-black font-bold text-xl shadow">
                {{ isOpen ? 'x' : '-' }}
            </button>
        </div>

        <div v-if="isOpen"
            class="absolute w-auto rounded-xl mt-1 bg-gradient-to-b from-gray-200 to-gray-400 shadow-2xl overflow-hidden z-50">
            <div v-for="(item, index) in dropdownItems" :key="index" class="flex items-center gap-4 px-3 py-2"
                :class="{ 'border-b-2 border-gray-500': item.hasBorder }">
                <div class="w-5 h-5 rounded-full flex items-center justify-center shadow-inner" :class="item.bgColor">
                    <img :src="item.iconUrl" :alt="'Item ' + (index + 1)" class="w-5 h-5 rounded-full object-cover" />
                </div>
                <span class="text-gray-900 font-bold text-md">{{ item.amount }}</span>
            </div>

            <!-- Recharge Button -->
            <button
                class="w-full bg-yellow-400 py-2 text-black font-bold text-md hover:bg-yellow-300 transition shadow-inner flex items-center justify-center gap-2">
                <span class="text-md">+</span> Nạp thêm
            </button>
        </div>

        <!-- Click outside to close -->
        <teleport to="body">
            <div v-if="isOpen" class="fixed inset-0 z-40" @click="isOpen = false" />
        </teleport>
    </div>
</template>