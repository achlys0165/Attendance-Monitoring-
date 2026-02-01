<script setup lang="ts">
defineEmits(['view-logs', 'logout']);
</script>
<template>
  <header class="bg-white/80 backdrop-blur-md sticky top-0 z-10 border-b border-rose-100 shadow-sm h-16 flex items-center px-4 justify-between">
    <div class="flex items-center space-x-2">
      <div class="w-8 h-8 bg-rose-400 rounded-full flex items-center justify-center text-white font-bold text-xs">UM</div>
      <h1 class="font-semibold text-slate-700 hidden sm:block">Usher’s Ministry Dashboard</h1>
    </div>
    <div class="flex space-x-3">
      <button @click="$emit('view-logs')" class="px-4 py-2 text-sm text-slate-600 hover:bg-rose-50 rounded-full">Logs</button>
      <button @click="$emit('logout')" class="px-4 py-2 text-sm bg-slate-600 text-white rounded-full">Logout</button>
    </div>
  </header>
</template>
