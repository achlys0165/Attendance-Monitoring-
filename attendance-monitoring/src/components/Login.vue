<script setup lang="ts">
import { ref } from 'vue';
const emit = defineEmits(['login-success']);
const pin = ref('');
const error = ref(false);

const handleLogin = () => {
  if (pin.value === '1234') {
    emit('login-success');
  } else {
    error.value = true;
    setTimeout(() => error.value = false, 2000);
  }
};
</script>

<template>
  <div class="min-h-screen flex items-center justify-center bg-rose-50 p-4">
    <div class="w-full max-w-md bg-white rounded-[2rem] shadow-xl p-10 text-center space-y-8">
      <div class="flex justify-center">
        <div class="w-20 h-20 bg-rose-100 rounded-3xl flex items-center justify-center rotate-3 text-rose-500 font-black text-2xl">UM</div>
      </div>
      <h1 class="text-2xl font-bold text-slate-800">Admin Login</h1>
      <form @submit.prevent="handleLogin" class="space-y-6">
        <input 
          type="password" v-model="pin" placeholder="Enter PIN (1234)" 
          class="w-full px-6 py-4 bg-slate-50 border-2 rounded-2xl outline-none text-center text-lg tracking-widest border-transparent focus:border-rose-200"
          :class="{ 'border-red-300': error }"
        />
        <button type="submit" class="w-full py-4 bg-rose-400 text-white font-bold rounded-2xl shadow-lg">Access Dashboard</button>
      </form>
    </div>
  </div>
</template>