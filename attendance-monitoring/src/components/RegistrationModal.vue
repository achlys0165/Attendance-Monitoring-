<script setup lang="ts">
import { ref } from 'vue';
const props = defineProps<{ nfcId: string }>();
const emit = defineEmits(['close', 'register']);
const name = ref('');
const submit = () => { if (name.value.trim()) emit('register', name.value.trim(), props.nfcId); };
</script>
<template>
  <div class="fixed inset-0 z-50 flex items-center justify-center p-4">
    <div class="absolute inset-0 bg-slate-900/40 backdrop-blur-sm" @click="$emit('close')"></div>
    <div class="relative bg-white w-full max-w-md rounded-3xl shadow-2xl p-8 text-center space-y-6">
      <h3 class="text-2xl font-bold">Register Usher</h3>
      <form @submit.prevent="submit" class="space-y-4 text-left">
        <div>
          <label class="text-xs font-bold text-slate-400 uppercase">Card ID</label>
          <div class="p-3 bg-slate-50 border rounded-xl font-mono text-slate-400">{{ nfcId }}</div>
        </div>
        <div>
          <label class="text-xs font-bold text-slate-400 uppercase">Full Name</label>
          <input v-model="name" class="w-full p-3 border-rose-100 border-2 rounded-xl" placeholder="Brother Michael Smith" required autoFocus />
        </div>
        <div class="flex space-x-2">
          <button type="button" @click="$emit('close')" class="flex-1 py-3 text-slate-400">Cancel</button>
          <button type="submit" class="flex-1 bg-rose-400 text-white font-bold rounded-xl">Save</button>
        </div>
      </form>
    </div>
  </div>
</template>
