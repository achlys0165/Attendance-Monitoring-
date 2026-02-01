<script setup lang="ts">
import { ref, onMounted, onUnmounted } from 'vue';
import { FeedbackType, type FeedbackState } from '../types';

const props = defineProps<{ feedback: FeedbackState }>();
const emit = defineEmits(['scan', 'register-request']);

const inputVal = ref('');
const inputRef = ref<HTMLInputElement | null>(null);

const handleSubmit = () => {
  if (inputVal.value.trim()) {
    emit('scan', inputVal.value.trim());
    inputVal.value = '';
  }
};

const handleGlobalFocus = () => {
  inputRef.value?.focus();
};

onMounted(() => {
  window.addEventListener('focus-scanner', handleGlobalFocus);
  inputRef.value?.focus();
});

onUnmounted(() => {
  window.removeEventListener('focus-scanner', handleGlobalFocus);
});
</script>

<template>
  <div class="w-full max-w-2xl">
    <div :class="[
      'relative overflow-hidden bg-white rounded-[2.5rem] shadow-xl p-12 text-center transition-all duration-500 transform border-2 border-transparent',
      { 'scale-105 border-green-200': feedback.type === FeedbackType.SUCCESS },
      { 'shake border-red-100': feedback.type === FeedbackType.ERROR || feedback.type === FeedbackType.UNKNOWN_CARD }
    ]">
      <form @submit.prevent="handleSubmit" class="absolute opacity-0 -z-10">
        <input ref="inputRef" type="text" v-model="inputVal" autocomplete="off" />
      </form>

      <div class="space-y-8">
        <div v-if="feedback.type === FeedbackType.IDLE">
          <div class="flex justify-center mb-6">
            <div class="w-24 h-24 bg-rose-100 rounded-full flex items-center justify-center animate-pulse">
              <svg xmlns="http://www.w3.org/2000/svg" class="h-12 w-12 text-rose-400" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 11c0 3.517-1.009 6.799-2.753 9.571m-3.44-2.04l.054-.09A10.003 10.003 0 0012 20c4.083 0 7.774-2.147 10-5.561" />
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 10a5 5 0 015 5v3.672a4 4 0 01-3.656 3.983 4.002 4.002 0 01-4.344-3.983V15a5 5 0 015-5z" />
              </svg>
            </div>
          </div>
          <h2 class="text-5xl font-extrabold text-slate-800 tracking-tight">READY TO TAP</h2>
          <p class="mt-4 text-xl text-slate-500">Tap your NFC ID to log attendance</p>
        </div>

        <div v-else class="space-y-6 animate-in fade-in zoom-in duration-300">
          <div class="flex justify-center">
            <div :class="[
              'w-24 h-24 rounded-full flex items-center justify-center',
              feedback.type === FeedbackType.SUCCESS ? 'bg-green-100' : (feedback.type === FeedbackType.UNKNOWN_CARD ? 'bg-amber-100' : 'bg-red-100')
            ]">
              <svg v-if="feedback.type === FeedbackType.SUCCESS" class="h-12 w-12 text-green-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M5 13l4 4L19 7" />
              </svg>
              <svg v-else class="h-12 w-12 text-red-500" fill="none" viewBox="0 0 24 24" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="3" d="M6 18L18 6M6 6l12 12" />
              </svg>
            </div>
          </div>
          <h2 :class="[
            'text-4xl font-bold tracking-tight',
            feedback.type === FeedbackType.SUCCESS ? 'text-green-600' : 'text-red-600'
          ]">{{ feedback.message }}</h2>
          <p class="text-xl text-slate-600 font-medium">{{ feedback.subMessage }}</p>
          
          <button v-if="feedback.type === FeedbackType.UNKNOWN_CARD"
            @click="emit('register-request', feedback.data)"
            class="mt-4 px-8 py-3 bg-amber-500 text-white font-bold rounded-full shadow-lg"
          >Register this Usher</button>
        </div>
      </div>
    </div>
  </div>

  <style scoped>
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-8px); }
      75% { transform: translateX(8px); }
    }
    .shake { animation: shake 0.4s ease-in-out 0s 2; }
  </style>
</template>
