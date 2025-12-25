<script setup lang="ts">
import { ref } from 'vue'

const props = defineProps<{
    notifications?: number
    messages?: number
    level?: number
    userName?: string
    avatarUrl?: string
}>()

const userName = ref(props.userName ?? 'Xin chào, Nguyễn Văn Đen')

interface MenuItem {
    iconUrl: string
    title: string
    subtitle?: string
}

const menuItems: MenuItem[] = [
    { iconUrl: 'https://img.icons8.com/ios-filled/50/user-male.png', title: 'TRUNG TÂM TÀI KHOẢN' },
    { iconUrl: 'https://img.icons8.com/ios-filled/100/home.png', title: 'TRANG CÁ NHÂN' },
    { iconUrl: 'https://img.icons8.com/ios-filled/100/target.png', title: 'NHIỆM VỤ' },
    { iconUrl: 'https://img.icons8.com/ios-filled/100/wallet.png', title: 'VÍ CỦA BẠN' },
    { iconUrl: 'https://img.icons8.com/ios-filled/100/combo-chart.png', title: 'LỊCH SỬ GIAO DỊCH' },
    { iconUrl: 'https://img.icons8.com/ios-filled/100/logout-rounded-left.png', title: 'THOÁT TÀI KHOẢN', subtitle: userName.value },
]
</script>

<template>
    <div class="relative inline-block">
        <!-- Dropdown Menu -->
        <div
            class="absolute right-0 top-full w-75 rounded-2xl bg-gradient-to-b from-gray-100 to-gray-300 shadow-xl overflow-hidden z-50">
            <div class="py-2 ">
                <button v-for="item in menuItems" :key="item.title"
                    class="w-full hover:rounded-full flex items-center gap-4 px-3 py-2 hover:bg-gray-300  transition text-left">
                    <img :src="item.iconUrl" alt="Icon" class="w-6 h-6 hover:text-yellow-400" />
                    <div>
                        <div class="text-black font-bold text-md hover:text-yellow-400">{{ item.title }}</div>
                        <div v-if="item.subtitle" class="text-gray-600 text-sm mt-1">{{ item.subtitle }}</div>
                    </div>
                </button>
            </div>
        </div>
    </div>
</template>