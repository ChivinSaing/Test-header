<script setup lang="ts">
import type { HeaderDropdown } from "~/models/HeaderDropdown";

const balance = ref(1000)
const isMenuOpen = ref(false)
const linkNoDropDowns = [
  { label: 'RESULTS', to: '#' },
  { label: 'NEWS', to: '#' }
]

const linkHasDropDown: HeaderDropdown[] = [
  {
    mainLabel: 'LIVE STREAM',
    data: [
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      },
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      },
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      },
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      },
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      }
    ]
  },
  {
    mainLabel: 'SCHEDULE / ODDS',
    data: [
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      },
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      },
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      },
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      },
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      }
    ]
  },
  {
    mainLabel: 'CHAT ROOM',
    data: [
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      },
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      },
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      },
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      },
      {
        label: "Football",
        to: "#",
        logo: "https://pngimg.com/uploads/football/football_PNG1085.png"
      }
    ]
  },
]

</script>
<template>
  <header class="w-full bg-yellow-400 ">
    <div class="grid grid-cols-12 ">

      <!-- LOGO -->
      <div class="col-span-8 sm:col-span-3 flex items-center
               bg-black text-white font-black
               text-2xl sm:text-3xl md:text-6xl
               h-16 px-4 sm:h-full
               md:justify-end rounded-tr-none md:rounded-tr-[3rem]">
        LOGO
      </div>

      <!-- MOBILE HAMBURGER -->
      <div class="col-span-4 flex justify-end items-center px-4 md:hidden">
        <button @click="isMenuOpen = !isMenuOpen" class="border-2 border-black text-black px-3 py-1 rounded-md text-2xl">
          ☰
        </button>
      </div>

      <!-- RIGHT SIDE -->
      <div class="hidden md:block sm:col-span-9">
        <!-- TOP BAR -->
        <div class="flex px-4 py-2 gap-2 bg-yellow-400 text-sm">
          <div class="flex items-center gap-6 font-medium ">
            <BaseNavLink v-for="link in linkHasDropDown" :dropdown="true" :dropdownItems="link" />

            <BaseNavLink v-for="link in linkNoDropDowns" :key="link.to" :label="link.label" :to="link.to" />
          </div>

          <div class="flex bg-black rounded-full px-1.5 py-1">
            <div class="bg-white text-black px-3 py-1 rounded-full
                     flex items-center gap-2 font-bold">
              <BalanceDropdown />
            </div>
            <div>
              <ProfileDropdown />
            </div>
          </div>
        </div>
        
        <!-- NAVIGATION -->
        <div class="bg-black px-6 py-3 flex gap-11 items-center">
          <nav class="flex gap-8 text-yellow-300 text-sm font-semibold">
            <a v-for="item in ['Football News', 'Highlights', 'Betting Tips', 'Analysis', 'Live Commentary']" :key="item"
              href="#" class="hover:text-white transition">
              {{ item }}
            </a>
          </nav>
          <div class="w-62">
            <div class="flex items-center justify-between gap-4">
              <button class="bg-white text-black px-4 py-1 rounded-full font-bold text-sm">
                ENGLISH
              </button>
              <div class="w-12 h-6 bg-gray-500 rounded-full relative">
                <div class="absolute left-1 top-1 w-4 h-4 bg-yellow-400 rounded-full"></div>
              </div>
            </div>
          </div>
          
        </div>

      </div>
    </div>

    <!-- MOBILE MENU -->
    <div v-show="isMenuOpen" class="md:hidden bg-black text-yellow-300 flex flex-col gap-4 px-6 py-4 text-sm">
      <a href="#">Football News</a>
      <a href="#">Highlights</a>
      <a href="#">Betting Tips</a>
      <a href="#">Analysis</a>
      <a href="#">Live Commentary</a>
    </div>
  </header>
</template>


