<script setup lang="ts">
import { ref } from 'vue'

const notifications = ref<number>(10)
const messages = ref<number>(2)
const events = ref<number>(1) 
const profileName = ref<string>('John Doe')
const profileImageUrl = ref<string>('https://example.com/avatar.jpg') 

const isOpen = ref(false)

const toggle = () => {
    isOpen.value = !isOpen.value
}
</script>

<template>
    <div class="relative w-full bg-gradient-to-r from-black to-gray-900 rounded-full flex items-center justify-between ">
        <!-- Left icons with badges -->
        <div class="flex items-center gap-3">
            <!-- Bell Notification -->
            <div class="relative">
                <button class="text-yellow-400 text-md hover:scale-110 transition">
                    🔔
                </button>
                <span v-if="notifications > 0"
                    class="absolute -top-3 -right-2 bg-red-500 text-white text-xs font-bold rounded-full px-1.5 py-0.5 min-w-[20px] text-center">
                    {{ notifications }}
                </span>
            </div>

            <!-- Envelope Message -->
            <div class="relative">
                <button class="text-yellow-400 text-md hover:scale-110 transition">
                    ✉️
                </button>
                <span v-if="messages > 0"
                    class="absolute -top-3 -right-2 bg-red-500 text-white text-xs font-bold rounded-full px-1.5 py-0.5 min-w-[18px] text-center">
                    {{ messages }}
                </span>
            </div>

            <!-- Calendar with Check -->
            <div class="relative">
                <button class="text-yellow-400 text-md hover:scale-110 transition">
                    📅
                </button>
                <span v-if="events > 0"
                    class="absolute bottom-1 -right-1 bg-red-500 text-white rounded-full w-2 h-2 flex items-center justify-center text-sm font-bold">
                    ✓
                </span>
            </div>
        </div>

        <!-- Right Profile Avatar with Dropdown Trigger -->
        <div class="relative">
            <button @click="toggle" class="focus:outline-none">
                <div class="w-9 h-9 rounded-full border-4 ml-2 border-yellow-500 shadow-lg overflow-hidden">
                    <img :src="profileImageUrl" :alt="profileName" class="w-full h-full object-cover" />
                </div>
            </button>

            <!-- Dropdown: ProfileShow -->
            <div v-if="isOpen" class="absolute  z-50">
                <ProfileShow />
            </div>
        </div>
    </div>

    <!-- Click outside to close -->
    <teleport to="body">
        <div v-if="isOpen" class="fixed inset-0 z-40" @click="isOpen = false" />
    </teleport>
</template>

<style scoped>
    button:hover {
        transform: scale(1.1);
        transition: transform 0.2s;
    }
</style>