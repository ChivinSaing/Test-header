<script setup lang="ts">
import type {HeaderDropdown} from "~/models/HeaderDropdown";

defineProps<{
  label?: string
  to?: string
  dropdown?: boolean
  dropdownItems?: HeaderDropdown
}>()
</script>
<template>
  <NuxtLink
      v-if="!dropdown"
      :to="to"
      class="hover:bg-black hover:text-yellow-400 p-2 hover:rounded-full"
  >
    {{ label }}
  </NuxtLink>
  <a v-if="dropdown" href="#" class="relative block group rounded-full hover:bg-black hover:text-yellow-400 p-2 hover:rounded-full">
    {{ dropdownItems?.mainLabel }}
    <div class="absolute rounded-xl p-2 bg-gray-300 w-full text-center text-black left-0 top-full opacity-0 group-hover:opacity-100 transition-opacity pointer-events-none group-hover:pointer-events-auto">
      <p v-for="data in dropdownItems?.data" class="flex gap-2">
        <img :src="data.logo" alt="" width="20px">
        {{data.label}}
      </p>
    </div>
  </a>
</template>