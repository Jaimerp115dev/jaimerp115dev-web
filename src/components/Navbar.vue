

<template>
 <nav class="bg-transparent px-4 py-6 flex items-center md:justify-center justify-end">
    
    <div class="hidden md:flex space-x-6">
      <!--<div class="text-xl font-bold text-gray-800 pr-12">VueNexus</div>-->
      <a href="#" class="text-white hover:text-blue-600">Home</a>
      <a href="#" class="text-white hover:text-blue-600">Blog</a>
      <a href="#" class="text-white hover:text-blue-600">Tools</a>
      <a href="#" class="text-white hover:text-blue-600">About</a>
    </div>
    <button @click="toggleMenu" class="md:hidden text-gray-600 focus:outline-none">
      <svg xmlns="http://www.w3.org/2000/svg" class="w-6 h-6" fill="none" stroke="white">
        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16" />
      </svg>
    </button>
  </nav>

  <!-- Mobile Menu -->
  <div v-if="isOpen" class="md:hidden bg-transparent px-4 pb-4 space-y-2 text-center p-2">
    <a href="#" class="block text-white hover:text-blue-600">Home</a>
    <a href="#" class="block text-white hover:text-blue-600">Blog</a>
    <a href="#" class="block text-white hover:text-blue-600">Tools</a>
    <a href="#" class="block text-white hover:text-blue-600">About</a>
  </div>

</template>

<script setup>
import { ref } from 'vue'

const isOpen = ref(false)
const toggleMenu = () => {
  isOpen.value = !isOpen.value
}
</script>